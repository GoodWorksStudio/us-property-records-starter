# NYC, SF & Cook County Property Records: Owner & Last Sale — Starter Kit

More Good Works Studio tools & free sample: https://goodworksstudio.github.io

By **Good Works Studio**.

Starter kit for **[NYC, SF & Cook County Property Records: Owner & Last Sale](https://apify.com/goodworksstudio/us-county-property-records-mcp)** on Apify Store: ready-to-import n8n workflow, Make.com setup guide, pinned MCP config, and verified sample output (JSON + CSV).

Each record joins the public parcel, assessment, owner or taxpayer, and last recorded sale data for **New York City (all 5 boroughs)**, **San Francisco**, and **Cook County, IL (Chicago)** into one spreadsheet-ready row. **Change Monitor** mode returns only parcels that are new or changed since your last run, so unchanged parcels are not charged.

## Cost math (Pay-Per-Event, no subscription)

- **100 joined property records = $1.505** ($0.005 run start + $0.015 × 100)
- **Change Monitor repeat run with no new or changed parcels:** $0.005 run start only
- No monthly subscription, proxy fees, or county logins.

## Separate county datasets vs. our joined record

Real records from verified 512 MB runs on December 27, 2026.

| Parcel | What the base county dataset shows | Our joined record adds |
| --- | --- | --- |
| Cook County PIN `17281070131018` | Assessed total $28,384, class 299. No address, owner, or sale in the assessed-values dataset. | 2322 S CANAL ST 407, CHICAGO, 60616; owner and taxpayer HAIQING XIONG; mailing address; last sale **2026-11-25 for $324,900**, buyer YU JIAN LAO |
| NYC BBL `4006250046` (33-12 30 AVENUE, 11103) | Owner TK 33-12 30TH AVE LLC, assessed total $479,700 | Market value **$1,066,000**, last sale **2025-10-23 for $2,400,000** |
| NYC BBL `4006250044` (33-08 30 AVENUE, 11103) | Owner 33-08 30TH AVE LAST BUY LLC, assessed total $439,650 | Market value **$977,000**, last sale **2021-07-20 for $2,500,000** |
| San Francisco parcel `0235009` | Padded location text | Clean address **20 CALIFORNIA ST**, last sale date 2015-09-23 |

Cook County owner and taxpayer names come from the Assessor parcel address file, which can lag a recent sale. The buyer on the latest sale is returned separately in `lastSaleBuyer`.

### Change Monitor, verified live

| Run | Records returned | `property-record` charged |
| --- | ---: | ---: |
| First run `cF5PUsEbScRgg2KZU` (3 counties, maxItems 9) | 9 | 9 |
| Second run, same input `A3Mqnp53eHZiP6xhI` | 0 | **0** |
| Repeat on the current build `TllpZdvLul6cZQrBO` | 0 | **0** |

See [`sample-output.csv`](./sample-output.csv) and [`sample-output.json`](./sample-output.json) for full verified rows.

## What's included

- [`n8n-workflow.json`](./n8n-workflow.json) — scheduled Change Monitor that appends only new or changed parcels to Google Sheets (uses an `httpHeaderAuth` credential, no hardcoded token).
- [`make-blueprint-guide.md`](./make-blueprint-guide.md) — Make.com setup, including Zapier HTTP notes.
- [`mcp-config.json`](./mcp-config.json) — pinned Apify MCP server config.
- [`sample-input.json`](./sample-input.json) — example Change Monitor input.
- [`llms.txt`](./llms.txt) — machine-readable summary for AI agents.

## Quickstart: n8n, Make, Zapier

```
POST https://api.apify.com/v2/acts/goodworksstudio~us-county-property-records-mcp/run-sync-get-dataset-items?memory=512
Authorization: Bearer <YOUR_APIFY_TOKEN>
Content-Type: application/json
```

- **n8n:** import `n8n-workflow.json`, or Schedule Trigger → HTTP Request (POST the URL above) → Google Sheets "Append Row".
- **Make:** Schedule → HTTP "Make a request" → Iterator → Google Sheets "Add a Row".
- **Zapier:** Schedule → Webhooks "POST" → Google Sheets or CRM "Create Record".

## Links

- **Apify Store:** https://apify.com/goodworksstudio/us-county-property-records-mcp
- **Apify MCP:** `https://mcp.apify.com?tools=goodworksstudio/us-county-property-records-mcp`
