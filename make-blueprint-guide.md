# Make.com setup: US County Property Records to Google Sheets

By Good Works Studio.

Actor: https://apify.com/goodworksstudio/us-county-property-records-mcp

## Step 1 — Trigger

Add a **Schedule** or **Webhook** trigger depending on whether you run batch lookups or on-demand parcel checks.

## Step 2 — Call the Actor

Add **HTTP → Make a request**.

- URL: `https://api.apify.com/v2/acts/goodworksstudio~us-county-property-records-mcp/run-sync-get-dataset-items?memory=512`
- Method: `POST`
- Header `Authorization`: `Bearer YOUR_APIFY_TOKEN`
- Header `Content-Type`: `application/json`
- Body type: Raw, JSON
- Request content:

```json
{
  "counties": ["nyc"],
  "zipCode": "11103",
  "onlyNewOrChanged": true,
  "monitorKey": "weekly-astoria-11103",
  "maxItems": 25
}
```

Turn on **Parse response**.

## Step 3 — Append rows to Google Sheets

Add an **Iterator** on the HTTP array, then **Google Sheets → Add a Row**.

Map: `county`, `state`, `parcelId`, `address`, `city`, `zipCode`, `ownerName`, `taxpayerName`, `mailingAddress`, `assessedTotalValue`, `marketValue`, `lastSaleDate`, `lastSalePrice`, `lastSaleBuyer`, `changeType`, `zoning`, `sourceUrl`.

With `onlyNewOrChanged: true`, each scheduled run returns only parcels that are new or changed under that `monitorKey`, and unchanged parcels are not charged.

**Zapier:** Schedule → Webhooks "POST" to the same URL with the same headers and body → Google Sheets or CRM "Create Record".

Cost is $0.005 per run plus $0.015 per property record returned (100 records = $1.505).
