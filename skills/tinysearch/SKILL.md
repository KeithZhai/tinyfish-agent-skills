---
name: tinysearch
description: "Search the web with TinyFish Search (TinySearch) for current facts, news, docs, sources and research papers. Use whenever a task needs information past your training data, a source to cite, recent news, or candidate URLs to read next."
---

# TinySearch

TinySearch returns ranked results for a query: `title`, `url`, `snippet` and `site_name`, plus `date` and `publisher` for news and `authors`, `venue`, `year` and `cited_by_count` for research papers. It does not return page text; read the pages you need with the `tinyfetch` skill.

## Pick the way in

Use the first one that works. Don't check for each first.

1. **MCP tool.** If your tool list has `search` from the TinyFish MCP server (often prefixed, such as `mcp__tinyfish__search`), call it.
2. **CLI.** `tinyfish search query "<query>"` (install with `npm install -g @tiny-fish/cli`, sign in with `tinyfish auth login`).
3. **REST** with `TINYFISH_API_KEY` set:

```bash
curl -sG https://api.search.tinyfish.ai \
  -H "X-API-Key: $TINYFISH_API_KEY" \
  -H "X-TF-Client-Name: agent-skills" \
  --data-urlencode "query=EU AI Act enforcement" \
  --data-urlencode "domain_type=news" \
  --data-urlencode "recency_minutes=1440"
```

If none works, see [Setup](#setup).

## Write good searches

- **Write the query for a search engine.** Use the words you expect on the page, not the user's whole request. Split a question with several parts into one search per part.
- **Say why in `purpose`.** One sentence on the goal behind a terse query improves ranking: `purpose=Find an open-source library for parsing PDF invoices in Python`.
- **Pick the index.** `domain_type=news` for news with publisher and date, `research_paper` for papers, `web` (default) for everything else.
- **Bound time only when the task needs it.** `recency_minutes` (1440 is a day) or `after_date` / `before_date` (`YYYY-MM-DD`). Never both. For papers use `pub_year_min` / `pub_year_max` instead.
- **Filter sites with parameters, not `site:`.** `include_domains=sec.gov,reuters.com` and `exclude_domains=pinterest.com` take one comma-separated string.
- **Localize when it matters.** `location=DE` or `language=de`; set one and the other is inferred.
- **More results:** `page` starts at 0 and goes up to 10. Each page holds about 10 results.

## Then read

Snippets are short. Before you state a fact, a number or a quote, read the page: pass the best URLs to the `tinyfetch` skill (up to 10 per call). Cite the URL you read, not the search result.

## Errors

| Status | Meaning | Do |
| --- | --- | --- |
| 400 | A parameter is wrong; the body says which | Fix it and retry |
| 401 | Missing or wrong key | Check `TINYFISH_API_KEY`; REST needs `X-API-Key`, not `Authorization: Bearer` |
| 402 | The account can't cover the call | Tell the user to check their TinyFish account; don't retry |
| 429 | Too many requests | Wait for `Retry-After` if present, then retry |

## Setup

Create a key at https://agent.tinyfish.ai/api-keys and set `TINYFISH_API_KEY` in the agent's environment. In an MCP host (Claude Code, Cursor, Codex), the hosted server `https://agent.tinyfish.ai/mcp` gives the same tools with OAuth sign-in instead of a key.

Every parameter, the filter rules and the response fields: [references/search.md](references/search.md). Docs: https://docs.tinyfish.ai/tinysearch/api/search.md
