# TinySearch endpoint reference

`GET https://api.search.tinyfish.ai` returns ranked web, news or research-paper results for a query.

## Canonical docs

- Search reference: https://docs.tinyfish.ai/tinysearch/api/search.md
- How-to guides (country, site, date, pagination): https://docs.tinyfish.ai/tinysearch/how-to
- Docs index for agents: https://docs.tinyfish.ai/llms.txt

## Contents

- Recommended request
- Parameters
- Filter rules
- Response
- SDKs
- Critical pitfalls

## Recommended request

A plain query with a one-line `purpose` is the best default. Add filters only when the task asks for them.

```bash
curl -sG https://api.search.tinyfish.ai \
  -H "X-API-Key: $TINYFISH_API_KEY" \
  -H "X-TF-Client-Name: your-app" \
  --data-urlencode "query=open-source PDF invoice parser python" \
  --data-urlencode "purpose=Pick a library to parse supplier invoices"
```

## Parameters

| Parameter | Type | Notes |
| --- | --- | --- |
| `query` | string | Required, up to 2000 characters |
| `purpose` | string | Why you are searching, in one sentence, up to 2000 characters. Gives ranking more signal |
| `domain_type` | string | `web` (default), `news` (adds publisher and date), `research_paper` (adds authors, venue, year, citations) |
| `location` | string | Country code such as `US`, `GB`, `DE` |
| `language` | string | Language code such as `en`, `fr`, `de` |
| `include_domains` | string | Comma-separated: `github.com,arxiv.org` |
| `exclude_domains` | string | Comma-separated: `pinterest.com,quora.com` |
| `recency_minutes` | integer | 1 to 5256000 (10 years). `60` is the last hour, `1440` the last day |
| `after_date` | string | `YYYY-MM-DD` lower bound |
| `before_date` | string | `YYYY-MM-DD` upper bound |
| `pub_year_min` | integer | 0 to 9999, `research_paper` only |
| `pub_year_max` | integer | 0 to 9999, `research_paper` only |
| `page` | integer | Starts at 0, up to 10 |

## Filter rules

- `recency_minutes` can't be combined with `after_date` or `before_date`.
- With both dates, `after_date` must be on or before `before_date`.
- `research_paper` takes no date or recency filter; use `pub_year_min` / `pub_year_max`.
- `include_domains` and `exclude_domains` together can be at most 1000 characters.
- Set only `location` or only `language` and the other is inferred (`location=BR` gives `language=pt`). With neither, they are `US` and `en`.
- `site:` and `-site:` in the query still work but are deprecated; use the domain parameters.

## Response

```json
{
  "query": "web automation tools",
  "results": [
    {"position": 1, "site_name": "example.com", "title": "...", "snippet": "...", "url": "https://example.com/..."}
  ],
  "total_results": 10,
  "page": 0
}
```

| Field | Present |
| --- | --- |
| `position`, `site_name`, `title`, `snippet`, `url` | Always |
| `date` | News, and some web results |
| `publisher` | News |
| `authors`, `venue`, `year`, `cited_by_count` | Research papers |
| `pdf_url` | Research papers with a PDF |

`total_results` is the count on this page, not across all pages.

## SDKs

```python
from tinyfish import TinyFish
client = TinyFish()  # reads TINYFISH_API_KEY
res = client.search.query(query="EU AI Act", domain_type="news", recency_minutes=1440)
for r in res.results:
    print(r.title, r.url)
```

```typescript
import { TinyFish } from "@tiny-fish/sdk";
const client = new TinyFish();
const res = await client.search.query({ query: "EU AI Act", location: "US" });
```

## Critical pitfalls

- Domain filters as a list or array. Send one comma-separated string.
- Starting pages at 1. The first page is `page=0`.
- Date filters with `research_paper`, or `recency_minutes` with a date. Both return 400.
- `Authorization: Bearer`. REST takes the key in `X-API-Key`.
- Treating a snippet as the page. Read the page with TinyFetch before quoting it.
