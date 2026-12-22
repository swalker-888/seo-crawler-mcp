# SEO Crawler MCP

**A hosted SEO crawler MCP server for Claude, ChatGPT, Cursor, VS Code, Codex and any other MCP client.** Ask your AI assistant to crawl a website and it runs a real technical SEO audit: indexability, redirects, canonicals, broken links, sitemaps, hreflang, JavaScript rendering and AI crawler access.

- **Endpoint:** `https://seocrawlermcp.com/api/mcp` (remote, Streamable HTTP)
- **Sign-in:** OAuth. No API key
- **Install:** nothing. The crawler runs in the cloud
- **Price:** crawls of up to 200 pages are free, with no limit on how many
- **Website:** [seocrawlermcp.com](https://seocrawlermcp.com) · **MCP Registry:** `com.seocrawlermcp/seo-crawler` · **Glama:** [listing](https://glama.ai/mcp/connectors/com.seocrawlermcp/seo-crawler)

This repository holds the setup instructions, five SEO audit skills and a Claude Code plugin. The crawler itself is a hosted service and isn't open source.

## Quick start

**Claude** (web and desktop): Settings → Connectors → Add custom connector, and paste `https://seocrawlermcp.com/api/mcp`.

**Claude Code**, server and skills together:

```
/plugin marketplace add swalker-888/seo-crawler-mcp
/plugin install seo-crawler@seocrawlermcp
```

Or the server on its own, then `/mcp` to sign in:

```bash
claude mcp add --transport http seocrawlermcp https://seocrawlermcp.com/api/mcp
```

**ChatGPT:** turn on developer mode in the connector settings, create a connector with the same URL and choose OAuth.

**Cursor:** `.cursor/mcp.json`

```json
{ "mcpServers": { "seocrawlermcp": { "url": "https://seocrawlermcp.com/api/mcp" } } }
```

**VS Code** (GitHub Copilot): `.vscode/mcp.json`

```json
{ "servers": { "seocrawlermcp": { "type": "http", "url": "https://seocrawlermcp.com/api/mcp" } } }
```

**Codex:** `~/.codex/config.toml`, then `codex mcp login seocrawlermcp`

```toml
[mcp_servers.seocrawlermcp]
url = "https://seocrawlermcp.com/api/mcp"
```

Step-by-step instructions for each app: [connect SEO Crawler MCP](https://seocrawlermcp.com/guides/connect-seo-crawler-mcp).

## Try it

```
Crawl example.com, up to 200 pages, and tell me the five SEO problems that affect the most pages.
```

```
Which pages aren't indexable, and why? Show the best-linked ones first.
```

```
Crawl example.com every week and tell me what changed since the last crawl.
```

## What the SEO crawler checks

| Area | Examples |
|---|---|
| Indexability | noindex, X-Robots-Tag, robots.txt blocks, canonicalised pages, with the reason for each URL |
| Redirects and links | chains, loops, redirects to broken pages, internal links to 404s |
| Canonicals | missing, chained, looping, or pointing at redirects and noindexed pages |
| Content | duplicate titles and descriptions, missing H1s, thin pages |
| Sitemaps | orphan pages, non-indexable URLs in the sitemap, indexable pages missing from it |
| International | invalid hreflang, missing return links |
| JavaScript SEO | noindex or canonicals added by scripts, content and links that only exist after rendering, soft 404s |
| AI search | which AI crawlers robots.txt blocks (GPTBot, ClaudeBot, PerplexityBot and others), llms.txt |

Every check is explained in the [technical SEO checks glossary](https://seocrawlermcp.com/guides/technical-seo-checks-glossary).

## MCP tools

| Tool | What it does |
|---|---|
| `start_crawl` | Starts a background crawl over HTTP or with JavaScript rendering |
| `get_crawl` | Progress, then counts by status, indexability and issue |
| `query_pages` | Filters pages by issue, status, indexability or URL |
| `export_pages` | A CSV download link |
| `compare_crawls` | What changed between two crawls |
| `schedule_crawl`, `list_schedules`, `delete_schedule` | Daily, weekly or monthly crawls |
| `cancel_crawl` | Stops a crawl and keeps what it found |

## SEO audit skills

Skills tell the assistant how to run an audit well: what to check first, how to prioritise and how to report.

| Skill | Use it to |
|---|---|
| [`technical-seo-audit`](skills/technical-seo-audit/SKILL.md) | Run a full technical SEO audit with prioritised findings |
| [`javascript-seo-audit`](skills/javascript-seo-audit/SKILL.md) | See what JavaScript changes compared with the raw HTML |
| [`ai-crawler-access`](skills/ai-crawler-access/SKILL.md) | Check which AI crawlers can reach and read a site |
| [`seo-crawl-monitoring`](skills/seo-crawl-monitoring/SKILL.md) | Schedule crawls and report what changed |
| [`fix-seo-issues`](skills/fix-seo-issues/SKILL.md) | Trace each issue to the code that causes it, fix it and re-crawl |

To install only the skills, in any agent that supports them:

```
npx skills add swalker-888/seo-crawler-mcp
```

## Questions

**What is an SEO crawler MCP server?** A website crawler that an AI assistant can operate through the Model Context Protocol. The assistant starts the crawl, filters the results and explains them, using real status codes and tags rather than guesses from browsing. [More on SEO MCP servers](https://seocrawlermcp.com/guides/what-is-an-seo-mcp-server).

**How is it different from Screaming Frog's MCP server?** Screaming Frog's runs inside its desktop app on your computer. This one is hosted, so it also works in Claude and ChatGPT on the web, and crawls carry on with your laptop closed. Screaming Frog has custom extraction and Search Console integration, which this doesn't. [Full comparison](https://seocrawlermcp.com/guides/screaming-frog-mcp-alternative).

**What does it cost?** HTTP crawls of up to 200 pages are free. Bigger crawls cost 1 credit per page and JavaScript rendering costs 5; 1,000 credits cost $1, and new accounts get 1,000.

**Can it crawl localhost or a staging site behind a login?** No. It only reaches public websites.

**Does it respect robots.txt?** Yes. It identifies itself as [SEOCrawlerMCP](https://seocrawlermcp.com/bot).

## Free tool

[AI crawler checker](https://seocrawlermcp.com/tools/ai-crawler-checker): see which of 16 crawlers a site's robots.txt allows, and the line that decides. No sign-up.

## Help and licence

Email hello@seocrawlermcp.com or open an issue. The skills and plugin in this repository are MIT licensed.
