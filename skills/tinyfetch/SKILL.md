---
name: tinyfetch
description: "Read web pages with TinyFish Fetch (TinyFetch): up to 10 URLs per call, JavaScript rendered, returned as clean markdown. Use whenever you have URLs and need their content: to summarize a page, quote or verify it, read docs, or follow search results."
---

# TinyFetch

TinyFetch takes up to 10 URLs and returns each page's main content as markdown (or HTML or a JSON document tree), with `title`, `final_url`, `author` and `published_date` where the page has them. Pages that need JavaScript are rendered first.

## Pick the way in

Use the first one that works. Don't check for each first.

1. **MCP tool.** If your tool list has `fetch_content` from the TinyFish MCP server (often prefixed), call it.
2. **CLI.** `tinyfish fetch content get --format markdown "<url>" "<url>"`.
3. **REST** with `TINYFISH_API_KEY` set:

```bash
curl -s https://api.fetch.tinyfish.ai \
  -H "X-API-Key: $TINYFISH_API_KEY" \
  -H "X-TF-Client-Name: agent-skills" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://example.com/a", "https://example.com/b"], "format": "markdown"}'
```

## Read the response correctly

- **The call returns HTTP 200 even when some URLs failed.** Successful pages are in `results[]`; failed ones are in `errors[]` with a code. Always read both.
- **Treat a result with empty or null `text` as failed.**
- **Use `final_url`** when you cite a page that redirected.
- **Give it time.** A batch can take a while; use a client timeout of at least 150 seconds, or set `per_url_timeout_ms` (up to 110000) so slow pages fail alone.

| `errors[].error` | Do |
| --- | --- |
| `page_not_found` | The URL is wrong or gone; search for the current one |
| `timeout`, `target_unreachable` | Retry once, alone |
| `bot_blocked`, `login_required` | Reading isn't enough; the page needs a browser agent or a signed-in session |
| `empty_content` | The page has no readable text (often an app shell); try `format=html` or another source |
| `invalid_url` | Fix the URL; private and local addresses are refused |

## Narrow what you read

- `include_selectors` (CSS, such as `["main", "article"]`) keeps only matching elements; `exclude_selectors` removes elements first. If no selector matches, that URL fails with `selector_not_matched` and suggests `candidate_selectors`.
- `links: true` adds every link on the page, for crawling one level down.
- `ttl: 0` asks for a live copy instead of a cached one.

## Errors on the whole call

| Status | Do |
| --- | --- |
| 400 / 422 | A field is wrong (too many URLs, a bad selector); fix it |
| 401 | Check `TINYFISH_API_KEY` and the `X-API-Key` header |
| 402 | Tell the user to check their TinyFish account; don't retry |
| 429 | Wait for `Retry-After` if present, then retry |

Find pages first with the `tinysearch` skill. Key and MCP setup: see that skill's Setup section.

Every parameter and error code: [references/fetch.md](references/fetch.md). Docs: https://docs.tinyfish.ai/tinyfetch/api/fetch.md
