# US County Property Records (NYC, SF & Cook County) — Starter Kit

**By Good Works Studio**

Starter kit for **[Property Records: NYC, San Francisco & Cook County (MCP)](https://apify.com/goodworksstudio/us-county-property-records-mcp)** on Apify Store: ready-to-import n8n workflow, Make.com setup guide, pinned MCP config, and verified sample output (JSON + CSV).

Query official open assessor and tax-roll data for **New York City (all 5 boroughs)**, **San Francisco**, and **Cook County, IL (Chicago)** in one normalized schema—no proxies or county logins needed.

## Cost Math (Pay-Per-Event, No Subscription)

- **100 normalized property records:** **$1.51** ($0.005 run start + $0.015 × 100)
- **No monthly subscription or proxy fees.**

## Verified Output Sample (December 27, 2026)

| County | Parcel ID | Address | Owner | Assessed Total | Zoning |
|---|---|---|---|---|---|
| NYC (Manhattan) | `1008000057` | 130 WEST 25 STREET, 10001 | 25 BUILDING ASSOCIATES | `$5,953,950` | `M1-8A/R11` |

See [`sample-output.csv`](./sample-output.csv) and [`sample-output.json`](./sample-output.json) for full verified rows.

## What's Included

- [`n8n-workflow.json`](./n8n-workflow.json) — Manual/scheduled property lookup appending normalized parcel records to Google Sheets (uses `httpHeaderAuth` credential).
- [`make-blueprint-guide.md`](./make-blueprint-guide.md) — Step-by-step Make.com setup.
- [`mcp-config.json`](./mcp-config.json) — Pinned Apify MCP server config.
- [`sample-input.json`](./sample-input.json) — Example NYC ZIP code query.
- [`llms.txt`](./llms.txt) — Machine-readable summary for AI agents.

## Links

- **Apify Store:** https://apify.com/goodworksstudio/us-county-property-records-mcp
- **Apify MCP:** `https://mcp.apify.com?tools=goodworksstudio/us-county-property-records-mcp`
