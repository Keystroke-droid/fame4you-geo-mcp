# Fame4You SEO & GEO Website-Check — Public Remote MCP Server

[![Fame4You Website-Check MCP connector](https://glama.ai/mcp/connectors/io.fame4you/fame4you-seo-and-geo-audit/badges/score.svg)](https://glama.ai/mcp/connectors/io.fame4you/fame4you-seo-and-geo-audit)

Free, stateless, zero-auth **Model Context Protocol (MCP)** server over Streamable HTTP (JSON-RPC 2.0) for auditing any public website's technical **SEO** and **GEO (Generative Engine Optimization / AI-Search visibility)**.

- **Remote MCP Endpoint:** `https://www.fame4you.io/api/mcp`
- **Web Interface & Docs:** [https://www.fame4you.io/website-check#mcp](https://www.fame4you.io/website-check#mcp)
- **Built by:** [Fame4You](https://www.fame4you.io/ki-agentur) (AI & Digital Agency, Herne, Germany)
- **Empirical Open-Data Benchmark:** [Ruhrgebiet SME GEO Study 2026 (N=86)](https://www.fame4you.io/blog/ki-sichtbarkeit-ruhrgebiet-studie-2026) · [CC-BY-4.0 Dataset](https://github.com/Keystroke-droid/ki-sichtbarkeit-ruhrgebiet-2026)

---

## Features

- **Zero setup, no API key required** — connect directly via Streamable HTTP.
- **24 Search & AI Crawler Checks** — individually parses `robots.txt` for `Googlebot`, `Bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `GPTBot`, `PerplexityBot`, `Perplexity-User`, `Claude-SearchBot`, `Claude-User`, `ClaudeBot`, `Google-Extended`, `Applebot`, and more.
- **Subpage Canonical Audit** — samples an actual subpage from `sitemap.xml` to catch the common root-canonical bug that silently de-indexes inner pages.
- **Structured Data & Entity Verification** — validates JSON-LD blocks, `Organization` / `LocalBusiness`, `Person` entities, ISO dates, and `FAQPage` HTML consistency.
- **SSR HTML Readability** — detects JavaScript-only shells that AI crawlers cannot read.
- **Empirical Benchmark Comparison** — compares live scores against Fame4You's 2026 Ruhrgebiet SME study (`N = 86` reachable sites: SEO mean `87.8`, GEO mean `74.8`).
- **SSRF-Protected** — blocks loopback, RFC 1918, link-local, non-standard ports, and oversized responses.

---

## Quick Connect

Add the remote server to **Claude Desktop**, **Cursor**, **Windsurf**, **VS Code**, or any MCP-compatible client:

```json
{
  "mcpServers": {
    "fame4you-geo-check": {
      "url": "https://www.fame4you.io/api/mcp"
    }
  }
}
```

### Verify via `curl`

Discovery manifest (`GET`):
```bash
curl -s https://www.fame4you.io/api/mcp | jq .
```

List tools (`POST` JSON-RPC 2.0):
```bash
curl -s -X POST https://www.fame4you.io/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Run a live SEO & GEO audit:
```bash
curl -s -X POST https://www.fame4you.io/api/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "check_website_seo_geo",
      "arguments": { "url": "https://www.fame4you.io" }
    }
  }'
```

---

## Tools

### 1. `check_website_seo_geo`
Audits any public website URL and returns both a concise Markdown summary and `structuredContent` JSON (`scores`, `findings`, `bots`, `benchmark2026`).

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | `string` | Yes | Public URL or domain (e.g. `https://www.example.de` or `example.de`) |

### 2. `get_ruhrgebiet_geo_benchmark_2026`
Returns the verified summary metrics from Fame4You's 2026 Ruhrgebiet SME AI-Visibility Benchmark (`N = 86` reachable SME websites across Herne, Bochum, Dortmund, Essen, and Gelsenkirchen).

---

## Limits & Fair Use

- **Rate limit:** 20 live `check_website_seo_geo` calls per IP per hour (`get_ruhrgebiet_geo_benchmark_2026` is instant and unthrottled).
- **Methodology transparency:** Scores (`0–100`) are Fame4You's technical heuristics based on publicly documented crawler and schema guidelines — not official Google or OpenAI rankings.

## License

MIT License — Documentation & MCP specification metadata in this repository are MIT-licensed. Benchmark dataset is CC-BY-4.0.
