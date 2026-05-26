# Search Posts — Design Spec

Status: draft
Date: 2026-05-26
Issue: [#318 — Search Posts](https://github.com/stickerdaniel/linkedin-mcp-server/issues/318)
Branch (planned): `feature/318-search-posts`

## Goal

Add a new MCP tool `search_posts` that searches LinkedIn posts by keywords with
the same filter surface LinkedIn exposes natively on
`/search/results/content/`: sort, date posted, author (person and company),
content type, network degree, and "posted by" facet. Output follows the
established tool return shape (`url`, `sections`, `references`,
`section_errors`) plus a top-level `post_urls` list of absolute permalinks
analogous to `job_ids` in `search_jobs`.

## Non-Goals

- Fetching the body of a single post. There is no `get_post` tool today; the
  LLM can follow the permalinks returned in `post_urls` / `references`.
- Searching comments, reactions, or hashtags. LinkedIn surfaces these via
  different endpoints not covered here.
- Caching vanity → URN resolutions across calls.

## Architecture

### Layers

- **Tool layer (`linkedin_mcp_server/tools/post.py`)** — new file; exposes
  `search_posts`. Only responsible for FastMCP registration, error mapping,
  and `ctx.report_progress`. Mirrors the structure of `tools/job.py`.
- **Extractor layer (`linkedin_mcp_server/scraping/extractor.py`)** — new
  methods on `LinkedInExtractor`:
  - `search_posts(...)` — orchestrates resolution, navigation, pagination,
    aggregation. Mirrors `search_jobs` (lines 2647–2790).
  - `_build_post_search_url(...)` — pure URL builder + validation.
  - `_resolve_person_urn(author_person)` — vanity → URN resolver (only
    invoked when `author_person` is provided and is not already a URN).
- **Server wiring (`linkedin_mcp_server/server.py`)** — calls
  `register_post_tools(mcp, tool_timeout=...)` inside `create_mcp_server()`,
  next to the other `register_*_tools` calls.

### Project rules respected

(per `CLAUDE.md` and `CONTRIBUTING.md`)

- **One section = one navigation.** The `search_results` section corresponds
  to a sequence of navigations to the same URL with `&start=N`, the same
  pattern `search_jobs` already uses. No multi-URL bundling.
- **Minimize DOM dependence.** Permalink capture uses the SDUI response body
  regex (`_POST_SLUG_URL_RE`, already used by `get_feed`) as the primary
  source. A DOM fallback with generic selectors (`a[href*="/posts/"]`,
  `a[href*="/feed/update/"]`) only fires when SDUI yields fewer than 5
  permalinks on a page. No class names.
- **Locale-independent detection.** All filters map to URL params; no UI
  text comparison. URN format checks rely on attribute *presence* and regex
  shape, not on locale-dependent labels.
- **Return shape.** `{url, sections: {search_results}, post_urls,
  references, section_errors?}`. `post_urls` is the top-level convenience
  list, analogous to `job_ids`.

## Tool surface

```python
@mcp.tool(
    timeout=tool_timeout,
    title="Search Posts",
    annotations={"readOnlyHint": True, "openWorldHint": True},
    tags={"post", "search"},
    exclude_args=["extractor"],
)
async def search_posts(
    keywords: str,
    ctx: Context,
    sort_by: str | None = None,
    date_posted: str | None = None,
    author_person: str | None = None,
    author_company: str | None = None,
    content_type: str | None = None,
    from_network: list[str] | None = None,
    posted_by: str | None = None,
    max_pages: Annotated[int, Field(ge=1, le=10)] = 3,
    extractor: Any | None = None,
) -> dict[str, Any]:
    ...
```

### Parameter mapping

| Tool param | LinkedIn URL param | Accepted values | Notes |
| --- | --- | --- | --- |
| `keywords` | `keywords` | non-empty free text | required; URL-encoded with `quote_plus` |
| `sort_by` | `sortBy` | `relevance` / `date` | maps internally to `relevance` / `date_posted` token |
| `date_posted` | `datePosted` | `past_24_hours` / `past_week` / `past_month` | maps to `past-24h` / `past-week` / `past-month` |
| `author_company` | `fromOrganizations` | numeric URN id (e.g. `"1115"`) | regex `^[0-9]+$`; coherent with `search_people.current_company` |
| `author_person` | `fromMember` | URN profile (`urn:li:fsd_profile:...`) or vanity (e.g. `"williamhgates"`) | vanity is resolved to URN via one extra navigation |
| `content_type` | `contentType` | `videos` / `images` / `live_videos` / `documents` / `collaborative_articles` / `job_posts` | maps to LinkedIn token (e.g. `liveVideos`) |
| `from_network` | `fromMember` (degree facet) | list subset of `["F", "S", "O"]` | coherent with `search_people.network` |
| `posted_by` | `postedBy` | `me` / `people_i_follow` / `first_connections` | maps to LinkedIn token |
| `max_pages` | `&start=N*10` | int 1–10 | Pydantic-constrained |

LinkedIn token values inside `_POST_*` dicts are best-guess and **must be
validated live during implementation** against
`https://www.linkedin.com/search/results/content/?...`. Any mismatch is
fixed by updating the dict; the public tool API does not change.

### Conflict: `author_person` and `from_network` share `fromMember`

Both filters target the same URL facet. LinkedIn distinguishes them by
*value shape* (URN profile vs `F/S/O` tokens). v1 attempts a combined
encoding (`fromMember=List(URN, F)`); if live verification shows LinkedIn
ignores the combination, the implementation falls back to: when
`author_person` is set, `from_network` is dropped and surfaced in a
`unknown_filters` key in the return + warning logged. The public API is
unchanged. **Resolved during implementation, not blocking spec approval.**

## Vanity → URN resolution

Triggered only when `author_person` is provided and does not match
`^urn:li:fsd_profile:[A-Za-z0-9_-]+$`.

1. Validate vanity against `^[A-Za-z0-9\-_.%]+$` (rejects slashes, query
   strings, URL schemes — prevents injection into the URL path).
2. Navigate to `https://www.linkedin.com/in/<vanity>/` via
   `_navigate_to_page`.
3. Capture response bodies through `page.on("response", ...)` (same pattern
   as `_extract_feed_once`). Run regex
   `re.compile(r"urn:li:fsd_profile:[A-Za-z0-9_-]+")` over each body.
4. Return the first match. If no match → raise
   `FilterValidationError("Could not resolve vanity name '<vanity>' to a profile URN")`.

The resolver lives in `_resolve_person_urn(author_person: str) -> str`,
isolated and unit-testable by mocking `_page` and response handlers.

The tool docstring documents the trade-off: *"Accepts a LinkedIn vanity
name (e.g. 'williamhgates') or a profile URN. Vanity names cost one extra
navigation to resolve."*

## Pagination + permalink capture

Pattern from `search_jobs` (`extractor.py:2647`):

1. Build `base_url` via `_build_post_search_url(...)`.
2. For `page_num in range(max_pages)`:
   - If `page_num > 0`: `await asyncio.sleep(_NAV_DELAY)`.
   - `url = base_url` (page 0) else `f"{base_url}&start={page_num * _PAGE_SIZE}"`.
   - Register the SDUI response listener (capture `postSlugUrl` matches into
     a shared `seen_urls: set[str]` + `captured_urls: list[str]`).
   - Call `_extract_search_page(url, section_name="search_results")`.
   - Drain pending listener tasks; remove listener.
   - If `extracted.text in ("", _RATE_LIMITED_MSG)` or `extracted.error`:
     save `section_errors["search_results"]` and `break`.
   - Compute `new_urls = [u for u in captured_urls if u not in seen_global]`
     (where `seen_global` tracks across all pages).
   - DOM fallback: if `len(new_urls) < 5` on this page, scan
     `a[href*="/posts/"]` and `a[href*="/feed/update/"]` in the page DOM
     and add absolute permalinks not yet seen.
   - If still `len(new_urls) == 0` → `break` (early stop, mirrors
     `search_jobs`).
   - Append `extracted.text` to `page_texts`, `extracted.references` to
     `page_references`; record new URLs into `post_urls`.
3. Build return dict:
   - `sections["search_results"] = "\n---\n".join(page_texts)` if non-empty.
   - `post_urls = list of absolute URLs (https://www.linkedin.com/posts/<slug>)`.
   - `references["search_results"] = dedupe_references(page_references, cap=50)`.
   - `section_errors` if any.

`_PAGE_SIZE` is reused from the jobs path (10). Live verification will
confirm content-search uses the same page size; if not, a dedicated
constant is introduced.

## Output

```python
{
  "url": "https://www.linkedin.com/search/results/content/?keywords=...",
  "sections": {"search_results": "page1 text\n---\npage2 text"},
  "post_urls": [
    "https://www.linkedin.com/posts/<slug-1>",
    "https://www.linkedin.com/posts/<slug-2>",
    ...
  ],
  "references": {
    "search_results": [
      {"kind": "feed_post", "url": "/posts/<slug-1>", "text": "...", "context": "..."},
      ...
    ]
  },
  "section_errors": {  # optional
    "search_results": {"error_type": "rate_limit", "error_message": "..."}
  }
}
```

`post_urls` carries absolute permalinks, matching `references["feed"]` from
`get_feed` (the other place in the codebase that emits `kind: "feed_post"`).
The cap on `references["search_results"]` is 50, matching `get_feed`.

## Validation

Performed in `_build_post_search_url`, fail-fast before any navigation:

1. `keywords` non-empty.
2. `sort_by` ∈ `{"relevance", "date"}`.
3. `date_posted` ∈ `{"past_24_hours", "past_week", "past_month"}`.
4. `content_type` ∈ `{"videos", "images", "live_videos", "documents", "collaborative_articles", "job_posts"}`.
5. `posted_by` ∈ `{"me", "people_i_follow", "first_connections"}`.
6. `from_network`: each token ∈ `{"F", "S", "O"}` (`_NETWORK_TOKENS`,
   reused from `search_people`).
7. `author_company` matches `^[0-9]+$`. Error message mirrors
   `search_people.current_company` and points to `get_company_profile ->
   references["about"]`.
8. `author_person` is either a valid URN or a vanity matching
   `^[A-Za-z0-9\-_.%]+$`.

All violations raise `FilterValidationError` (same class as `search_people`
uses).

`max_pages` is constrained by Pydantic at the tool layer (`Field(ge=1,
le=10)`), so it is not revalidated in the extractor.

## Error handling

Mirrors `search_jobs`:

- `AuthenticationError` → `handle_auth_error(e, ctx)`; if relogin fails,
  `raise_tool_error(relogin_exc, "search_posts")`.
- `FilterValidationError` → propagated, surfaced by `raise_tool_error` as a
  user-readable `ToolError`.
- `LinkedInScraperException` → propagated.
- Any other `Exception` → `raise_tool_error(e, "search_posts")` with
  `build_issue_diagnostics` context.
- Per-page failures during pagination → captured into
  `section_errors["search_results"]`; navigation stops but already-fetched
  pages remain in the response.

## Progress reporting

- 0% at start.
- When `author_person` requires vanity → URN resolution: report 30% after
  the resolution completes, then linearly map page progress to the
  remaining 30%–100% range.
- When no resolution is needed: linear progress across pages,
  `(page_num + 1) / max_pages * 100`.
- 100% at end.

## Tests

### `tests/test_scraping.py` (extractor-level, no browser)

1. `test_search_posts_url_builder_minimal` — only `keywords`.
2. `test_search_posts_url_builder_all_filters` — every facet encoded.
3. `test_search_posts_url_builder_network_encoding` —
   `_encode_list_facet(["F","S"])` on `fromMember`.
4. `test_search_posts_validation_*` — one test per invalid input
   (`keywords` empty, each enum, `from_network` token, `author_company`
   non-numeric, `author_person` malformed). Asserts `FilterValidationError`
   is raised *before* `_navigate_to_page` is called (mock not invoked).
5. `test_search_posts_resolve_urn_passthrough` —
   `author_person="urn:li:fsd_profile:ACoAA..."` does no extra navigation.
6. `test_search_posts_resolve_urn_from_vanity` — mocked response body
   contains URN → vanity resolved.
7. `test_search_posts_resolve_urn_not_found` — no URN in body →
   `FilterValidationError`.
8. `test_search_posts_pagination_url_pattern` — page N URL =
   `base_url&start=(N-1)*10`.
9. `test_search_posts_pagination_early_stop` — page returning 0 new URLs
   ends pagination.
10. `test_search_posts_rate_limit_handling` —
    `extracted.text == _RATE_LIMITED_MSG` → `section_errors["search_results"]
    ["error_type"] == "rate_limit"`, empty `post_urls`.
11. `test_search_posts_dedup_across_pages` — same permalink across pages
    appears once.

### `tests/test_tools.py` (tool-level, mocked extractor)

1. Add `mock_extractor.search_posts = AsyncMock(...)` to
   `_make_mock_extractor`.
2. `TestSearchPosts::test_basic_call`.
3. `TestSearchPosts::test_propagates_all_filters`.
4. `TestSearchPosts::test_progress_reporting`.
5. `TestSearchPosts::test_authentication_error_handling`.
6. `TestSearchPosts::test_filter_validation_error_surfaces`.

### Live verification (manual, per `CLAUDE.md §"Verifying Bug Reports"`)

```bash
uv run -m linkedin_mcp_server --transport streamable-http --log-level DEBUG
# init MCP session, then curl tools/call name=search_posts with various
# filter combinations; confirm post_urls are valid permalinks,
# pagination advances, vanity resolves, rate-limit handling works.
```

## Docs

- `README.md` — add row to the tool table.
- `docs/docker-hub.md` — add to the features list.
- `manifest.json` — add entry to the `tools` array (mirror `search_companies`).

## Verify checklist (CONTRIBUTING)

- [ ] `uv run pytest --cov`
- [ ] `uv run ruff check . --fix && uv run ruff format .`
- [ ] `uv run ty check`
- [ ] `uv run pre-commit run --all-files`

## Items to resolve during implementation

These items are intentionally not pinned at spec time because they require
live LinkedIn verification:

- Exact LinkedIn URL token values for `sortBy`, `datePosted`, `contentType`,
  `postedBy`.
- Whether `fromMember` accepts a combined `(URN, F/S/O)` value or whether
  one filter must be dropped when both `author_person` and `from_network`
  are set.
- Whether `_PAGE_SIZE = 10` applies to content search (assumed yes).
- Whether a `_get_total_search_pages()` equivalent works on content search
  results (used as best-effort cap; missing it is non-blocking — early-stop
  on "no new URLs" suffices).
- The exact location of the profile URN inside the `/in/<vanity>/` response
  payload.
