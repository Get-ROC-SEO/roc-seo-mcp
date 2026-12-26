# ROC SEO MCP server

<img src="logo.png" alt="ROC SEO logo" width="96" height="96">

SEO checks for AI assistants. ROC SEO is a remote MCP server that checks public web pages for technical SEO and AI search readiness. No sign-in is needed.

All 21 tools are read-only. With them, your assistant can:

- Run a full check of one page and its site files, with a "Fix first" list
- Compare two pages and see only what differs
- Check hreflang tags, HTTP headers and internal links
- Draft schema markup, llms.txt and robots.txt for you to review

- Server address: `https://app.getrocseo.com/mcp`
- Transport: Streamable HTTP
- Website: https://getrocseo.com/
- Setup guide: https://getrocseo.com/features/mcp-server/
- Available in the Claude directory: https://claude.ai/directory/connectors/roc-seo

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

| Tool | What it does |
|---|---|
| `full_check` | One page and its site files together: audit, structured data, redirects, AI bots, robots.txt, llms.txt and sitemap, with a "Fix first" list of up to 10 items |
| `audit_page` | Status, title, meta description, H1 and heading order, canonical, noindex, language, viewport, Open Graph, Twitter card, structured data, links, image alt text, word count, mixed content and favicon of one page |
| `compare_pages` | What differs between two pages: title, description, headings, word count, schema types, links and blocked bots |
| `check_ai_bots` | Whether Googlebot, Bingbot, GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended and other bots may crawl a site |
| `test_robots_txt` | Whether one user agent may crawl one URL, with the rule that decides, the crawl delay and the sitemaps |
| `check_llms_txt` | The site's llms.txt file and its format |
| `check_sitemap` | A sitemap's status, type and the addresses it lists |
| `check_structured_data` | The JSON-LD on a page, with the required and recommended fields Google expects |
| `check_hreflang` | The hreflang tags of a page, and whether up to 10 language versions link back |
| `check_headers` | The HTTP response headers of a URL and what they mean for search |
| `check_internal_links` | The links on a page, with the status of up to 25 internal addresses |
| `trace_redirects` | Every redirect hop to the final page, with status codes and timing |
| `check_status_codes` | The status of up to 20 URLs at once |
| `check_article_dates` | When a page was published and last updated |
| `check_website_down` | Whether a site is up, with its status and answer time, or whether the domain does not exist |
| `check_rank` | Where a site ranks in Google's top 50 for a keyword, in 23 countries, with the top 10 results |
| `speed_test` | Google PageSpeed on mobile and desktop, with Core Web Vitals from real users |
| `mobile_test` | Viewport, sideways scrolling, small text and small tap targets on a phone screen |
| `generate_schema` | Writes JSON-LD for an FAQ, Organization, LocalBusiness, Article or Breadcrumb from the details you give |
| `generate_llms_txt` | Drafts an llms.txt from the site's sitemap and page titles |
| `generate_robots_txt` | Writes a robots.txt with separate rules for AI search bots and AI training bots |

Every tool has a daily limit; `check_rank`, `speed_test` and `mobile_test` have a small one. The numbers are on the [setup page](https://getrocseo.com/features/mcp-server/).

## Example questions

- "Run a full check of https://example.com/ and list what to fix first."
- "Compare my product page with this one and show me what differs."
- "Can GPTBot and ClaudeBot crawl example.com?"
- "Trace the redirects of http://example.com/."

## Privacy and help

The tools read public pages or return text; they change nothing on any website. What you check and the results are not saved. Privacy policy: https://getrocseo.com/privacy/

Questions: support@getrocseo.com
