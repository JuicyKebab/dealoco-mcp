# Dealoco MCP server

A hosted [Model Context Protocol](https://modelcontextprotocol.io/) server that gives AI assistants live access to Belgian supermarket and retail promotions, with per-unit prices and price history.

Data from [Dealoco](https://www.dealoco.be) — 40+ Belgian stores (Colruyt, Lidl, Aldi, Delhaize, Jumbo, Albert Heijn, Carrefour, Action, Hubo, Brico, Coolblue and more), refreshed daily.

- **Endpoint:** `https://www.dealoco.be/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none (public, read-only)

## Install

Claude Code:

```bash
claude mcp add --transport http dealoco https://www.dealoco.be/mcp
```

Any MCP client that supports Streamable HTTP: point it at `https://www.dealoco.be/mcp`.

```json
{
  "mcpServers": {
    "dealoco": {
      "transport": "http",
      "url": "https://www.dealoco.be/mcp"
    }
  }
}
```

## Tools

| Tool | What it does |
|------|--------------|
| `search_deals` | Search current promotions. Filter by text, store, category, minimum discount (%), max price. Returns each deal with a link to its Dealoco page. |
| `get_deal` | Fetch one deal by id, with full details. |
| `list_stores` | List all stores with the number of active deals each. |
| `get_price_history` | Price history for a product (by deal id, or store + item): tells you whether the current promo price is actually low versus earlier promotions (logged daily since May 2026). Unique vs flyer aggregators. |

## Example

> "Find the deepest supermarket promotions on coffee under €5 in Belgium this week, and tell me if the price is actually low."

The assistant calls `search_deals` (q: coffee, maxPrice: 5), then `get_price_history` on a result to confirm it is genuinely a low price, and links the user to the deal on dealoco.be.

## Notes

- Read-only. No account, no API key.
- Deals expire; the server reflects the retailer's published promo period.
- Prices are the promo price the retailer itself advertises. Price history is the trend of the advertised promo price, not an unscoped "cheapest ever".

## About

Built and maintained by [Dealoco](https://www.dealoco.be) — all Belgian supermarket promotions in one place, per product, with price history. NL / FR / EN.

## License

MIT — see [LICENSE](LICENSE).
