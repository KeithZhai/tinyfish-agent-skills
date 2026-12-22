# TinyFish Agent Skills

Skills that teach AI coding agents to search the web and read pages with TinyFish: TinySearch for ranked web, news and research-paper results, and TinyFetch for clean markdown from up to 10 URLs per call.

Get an API key at https://agent.tinyfish.ai/api-keys and expose it as `TINYFISH_API_KEY` to the agent, or connect the hosted MCP server `https://agent.tinyfish.ai/mcp` (OAuth sign-in, no key needed).

## Choose by task

| I want to… | Use |
| --- | --- |
| Find current facts, news, sources or papers | `tinysearch` |
| Read pages I already have the URLs for | `tinyfetch` |
| Add TinySearch, TinyFetch or the TinyFish web agent to my own code | `build-with-tinyfish` |

## Skills

| Skill | Boundary |
| --- | --- |
| [`tinysearch`](skills/tinysearch/SKILL.md) | Web, news and research-paper search through the MCP tool, the CLI or REST: query writing, `purpose`, time and domain filters, errors. |
| [`tinyfetch`](skills/tinyfetch/SKILL.md) | Read up to 10 URLs per call as markdown, with JavaScript rendered: per-URL errors, selectors, links, timeouts. |
| [`build-with-tinyfish`](skills/build-with-tinyfish/SKILL.md) | Write code against the TinyFish API: SDK and REST calls for Search, Fetch and the web agent, request and response fields, errors and common mistakes. |

## Installation

```bash
npx skills add KeithZhai/tinyfish-agent-skills
```

Or copy a folder from `skills/` into your agent's skills directory (for Claude Code, `~/.claude/skills/` or `.claude/skills/` in a project).

## For agents

- Docs index: https://docs.tinyfish.ai/llms.txt (append `.md` to any docs URL for markdown)
- TinySearch reference: https://docs.tinyfish.ai/tinysearch/api/search.md
- TinyFetch reference: https://docs.tinyfish.ai/tinyfetch/api/fetch.md
- MCP server: https://github.com/tinyfish-io/tinyfish-mcp-server
- Framework packages (LangChain, LlamaIndex, Pydantic AI, Google ADK, Vercel AI SDK, Mastra, n8n, Dify): https://github.com/tinyfish-io/tinyfish-web-agent-integrations

## Client identification header

Code examples send `X-TF-Client-Name`, a fixed string that names the integration. Replace `agent-skills` with your app's name. It holds no user data (no query, URL or key) and is optional: a request without it is served normally. TinyFish uses it to tell one integration's traffic from another's, for example when you ask for help.

## License

MIT
