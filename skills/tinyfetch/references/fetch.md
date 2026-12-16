# TinyFetch endpoint reference

`POST https://api.fetch.tinyfish.ai` reads up to 10 URLs and returns each page's content as markdown, HTML or a JSON document tree, with per-URL errors.

## Canonical docs

- Fetch reference: https://docs.tinyfish.ai/tinyfetch/api/fetch.md
- Docs index for agents: https://docs.tinyfish.ai/llms.txt

## Contents

- Recommended request
- Parameters
- Response
- Per-URL error codes
- SDKs
- Critical pitfalls

## Recommended request

```bash
curl -s https://api.fetch.tinyfish.ai \
  -H "X-API-Key: $TINYFISH_API_KEY" \
  -H "X-TF-Client-Name: your-app" \
  -H "Content-Type: application/json" \
  --max-time 150 \
  -d '{"urls": ["https://example.com/a", "https://example.com/b"], "format": "markdown"}'
```

## Parameters

| Parameter | Type | Notes |
| --- | --- | --- |
| `urls` | string[] | Required, 1 to 10, `http` or `https`. A string that is not a URL fails the whole request with 400 |
| `format` | string | `markdown` (default), `html`, `json` |
| `purpose` | string | Why you are fetching; recorded only, up to 2000 characters, not blank |
| `links` | boolean | Add every `<a href>` URL as `links` |
| `image_links` | boolean | Add every `<img src>` URL as `image_links` |
| `iframe_links` | boolean | Add `<iframe src>` URLs; fetch them to read framed content |
| `page_metadata` | boolean | Add `<head>` metadata: canonical, Open Graph, Twitter card, article tags |
| `ttl` | integer | Seconds of cache you accept. Omit for any cached copy, `0` to prefer a live fetch |
| `per_url_timeout_ms` | integer | 1 to 110000. A slow URL fails alone with `timeout` |
| `include_selectors` | string[] | 1 to 20 CSS selectors; keep only matching elements |
| `exclude_selectors` | string[] | 1 to 20 CSS selectors; remove these first |
| `if_none_match`, `if_modified_since` | string | Conditional fetch, single URL only |
| `include_etag_and_last_modified` | boolean | Return `etag` and `last_modified` to replay later |

## Response

```json
{
  "results": [
    {"url": "https://example.com/a", "final_url": "https://example.com/a", "title": "...", "text": "# ...", "format": "markdown"}
  ],
  "errors": [
    {"url": "https://example.com/b", "error": "page_not_found", "status": 404}
  ],
  "request_id": "..."
}
```

Each result can also carry `description`, `language`, `author`, `published_date`, `latency_ms`, and the lists you asked for. Fields a page doesn't have are `null`. `request_id` appears only when `errors` is not empty.

## Per-URL error codes

| Code | Meaning |
| --- | --- |
| `target_http_error` | The site answered non-2xx other than 404/410; `status` holds the code |
| `page_not_found` | 404 or 410 |
| `target_unreachable` | Connection refused, TLS failure or other network error |
| `timeout` | The page didn't finish in time |
| `bot_blocked` | A bot-protection challenge |
| `empty_content` | HTML came back with no readable text |
| `login_required` | Redirected to a login or account wall |
| `content_too_large` | Over 20 MB for a web document, 50 MB for PDF and CSV |
| `invalid_url` | Refused before fetching: private IP, bad scheme, disallowed host or a domain that doesn't resolve |
| `invalid_redirect_url` | The redirect target was refused for the same reasons |
| `proxy_error` | The proxy tunnel failed; the site may still be reachable |
| `conditional_unsupported` | A conditional fetch on a browser-only page or a direct PDF/CSV |
| `selector_not_matched` | No `include_selectors` entry matched; see `candidate_selectors` |
| `selector_unsupported` | Selectors on a direct PDF or CSV |

## SDKs

```python
from tinyfish import TinyFish
client = TinyFish()
res = client.fetch.get_contents(urls=["https://example.com", "https://example.org"])
pages = {r.url: r.text for r in res.results if r.text}
failed = [(e.url, e.error) for e in res.errors]
```

```typescript
import { TinyFish } from "@tiny-fish/sdk";
const client = new TinyFish();
const res = await client.fetch.getContents({ urls: ["https://example.com"] });
```

## Critical pitfalls

- Reading only `results[]`. The call returns 200 when some URLs failed; they are in `errors[]`.
- Trusting a result with null `text`. Treat it as failed.
- Short client timeouts. Allow at least 150 seconds for a batch, or set `per_url_timeout_ms`.
- Invalid CSS in selectors returns 422 for the whole request.
- Retrying `login_required` or `bot_blocked` unchanged. Reading won't get past them; the page needs a browser agent or a signed-in session.
