# ROC SEO MCP server

<img src="logo.png" alt="ROC SEO logo" width="96" height="96">

SEO checks for AI assistants. ROC SEO is a remote MCP server with 13 read-only tools that check public web pages for technical SEO and AI search readiness. No sign-in is needed.

- Server address: `https://app.getrocseo.com/mcp`
- Transport: Streamable HTTP
- Website: https://getrocseo.com/
- Setup guide: https://getrocseo.com/features/mcp-server/

This repository holds the setup notes. The server itself is hosted, so there is nothing to install or run.

## Connect

**Claude Code**

```
claude mcp add --transport http roc-seo https://app.getrocseo.com/mcp
```

**Clients that read an `mcp.json` file**

```json
{
  "mcpServers": {
    "roc-seo": {
      "url": "https://app.getrocseo.com/mcp"
    }
  }
}
```

Steps for Claude, ChatGPT and VS Code are in the [setup guide](https://getrocseo.com/features/mcp-server/).

## Tools

| Tool | What it checks |
|---|---|
| `audit_page` | Status, title, meta description, H1 and heading order, canonical, noindex, language, viewport, Open Graph, structured data and links of one page |
| `check_ai_bots` | Whether Googlebot, Bingbot, GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended and other bots may crawl a site |
| `test_robots_txt` | Whether one user agent may crawl one URL, with the rule that decides, the crawl delay and the sitemaps |
| `check_llms_txt` | The site's llms.txt file and its format |
| `trace_redirects` | Every redirect hop to the final page, with status codes and timing |
| `check_status_codes` | The status of up to 20 URLs at once |
| `check_sitemap` | A sitemap's status, type and the addresses it lists |
| `check_structured_data` | The JSON-LD on a page, with the required and recommended fields Google expects |
| `check_article_dates` | When a page was published and last updated |
| `check_rank` | Where a site ranks in Google's top 50 for a keyword, with the top 10 results |
| `check_website_down` | Whether a site is up, with its status and answer time |
| `speed_test` | Google PageSpeed on mobile and desktop, with Core Web Vitals from real users |
| `mobile_test` | Viewport, sideways scrolling, small text and small tap targets on a phone screen |

`check_rank`, `speed_test` and `mobile_test` have a small daily limit.

## Example questions

- "Audit https://example.com/ and list what to fix first."
- "Can GPTBot and ClaudeBot crawl example.com?"
- "Trace the redirects of http://example.com/."

## Privacy and help

The tools read public pages only, and results are not stored. Privacy policy: https://getrocseo.com/privacy/

Questions: support@getrocseo.com
