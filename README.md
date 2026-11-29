# MCP Servers, Apify Actors & n8n Data Pipelines Hub

A growing collection of **ultra-fast, zero-browser** data extraction APIs and **Model Context Protocol (MCP) Servers** built for **Claude Desktop, Cursor, n8n, Make, and autonomous AI agents**.

### Why Choose These Tools?
- **~1 Second Runtime:** Direct HTTP / JSON / XML / Cheerio engines — zero heavy headless browser overhead.
- **Pay-Per-Event Pricing ($2 / 1,000 results):** No monthly subscriptions. Pay only for the exact structured items you extract.
- **24/7 Automated Canary Monitoring:** Every live Actor is continuously tested and auto-healed when upstream websites change.

---

## Live Production Catalog (10 Active Tools)

| Tool | Engine | Speed | Pricing | Links |
| :--- | :--- | :--- | :--- | :--- |
| **US Treasury Official Exchange Rates JSON API** | `http-json` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/us-treasury-fx-rates) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-us-treasury-fx-rates) |
| **GitHub Global Security Advisories & CVEs API** | `http-json` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/github-security-advisories) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-github-security-advisories) |
| **OpenLibrary Daily Trending Books & Authors API** | `http-json` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/openlibrary-trending-books) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-openlibrary-trending-books) |
| **Hacker News Live Stories & Points API** | `http-json` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/hn-algolia-latest-stories) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-hn-algolia-latest-stories) |
| **Ask HN Startup Pain Points & Market Research API** | `http-json` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/hn-ask-painpoints-api) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-hn-ask-painpoints-api) |
| **Product Hunt Daily Startup Launches Atom Feed** | `xml-feed` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/producthunt-frontpage-rss) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-producthunt-frontpage-rss) |
| **NIST NVD Latest Cybersecurity CVEs JSON API** | `http-json` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/nvd-cve-security-feed) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-nvd-cve-security-feed) |
| **Hugging Face Top AI Models & Downloads API** | `http-json` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/huggingface-trending-models) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-huggingface-trending-models) |
| **US Federal Register New Regulations & Rules API** | `http-json` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/federal-register-us-rules) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-federal-register-us-rules) |
| **US FDA Drug Enforcement & Recall Alerts API** | `http-json` | ~1s | $2 / 1,000 items | [Run on Apify](https://apify.com/furkan_orbeyi/openfda-drug-recalls) · [n8n + MCP Pack](https://github.com/furkanorbeyi/mcp-n8n-openfda-drug-recalls) |

---

## Quick MCP Setup (Claude Desktop / Cursor)
Use the official Apify MCP Server with any tool above:
```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server", "--actors", "furkan_orbeyi/us-treasury-fx-rates"],
      "env": { "APIFY_TOKEN": "<YOUR_APIFY_TOKEN>" }
    }
  }
}
```

*Need a custom niche data feed or MCP server? Open an Issue in this repository!*
