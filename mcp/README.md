# Stock Expert AI Research — MCP endpoint

A public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server run by [Stock Expert AI](https://www.stockexpertai.com). No account and no API key.

- Endpoint (Streamable HTTP): `https://www.stockexpertai.com/mcp/research`
- Server: `stockexpertai-research` 0.1.0, protocol `2025-06-18`
- Machine-readable description: [`server.json`](server.json) (MCP registry format)
- Tool list as served on 2026-12-11: [`tools-snapshot.json`](tools-snapshot.json)

## Tools (all read-only, idempotent)

| Tool | What it returns |
|---|---|
| `stockexpertai_get_stock_summary` | MoonshotScore, band, five pillar scores, one-line read, bull/bear case, dates and the page URL for one ticker |
| `stockexpertai_compare_stocks` | The same metrics side by side for 2–4 tickers |
| `stockexpertai_screen_stocks` | A ranked list for a sector, industry, theme or strategy (`best`, `undervalued`, `dividend`, `high-growth`, `small-cap`) |
| `stockexpertai_get_earnings` | Next provider-listed report date (with a confirmed flag) and the last reported quarter's date for one ticker |
| `stockexpertai_search_ticker` | Ticker symbols for a company name or partial ticker |

Resource: `stockexpertai://methodology` — the MoonshotScore methodology as Markdown (same content as [METHODOLOGY.md](../METHODOLOGY.md)).

The tools return Stock Expert AI's own ratings, sentences and dates. Raw market figures (price, market cap, P/E) are not returned; each result links to the page that shows them. Every result carries an as-of date and a source link.

## Connect

Any MCP client that supports remote Streamable HTTP servers can add the URL above. Quick check from a terminal:

```sh
curl -s -X POST https://www.stockexpertai.com/mcp/research \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

> MoonshotScore is an educational research rating, not a buy or sell recommendation. This is educational content, not investment advice. Past performance does not guarantee future results.
