# Shopify App Store Vendor Leads & Pricing Intelligence: n8n workflow, MCP server config & no-code integrations

> **Run it now:** [**Shopify App Store Vendor Leads & Pricing Intelligence on Apify Store**](https://apify.com/maor-data-labs/shopify-app-store-vendor-leads). Press *Start* and get structured data in minutes.

Turn the public Shopify App Store into a vendor database: app developers, public support emails, websites, ratings, review counts, pricing plans, launch dates and categories.

<!-- why:start -->
## What buyers complain about in lead tools, and what this Actor does

| What buyers complain about | What happens here |
|---|---|
| Contact details that turn out missing or wrong | `supportEmail` is the address the developer publishes on the listing. When there is none, the field is left out. `developerWebsite` is never a privacy-policy generator, a help desk or a free-mail provider. |
| Runs that come back empty | The source is the public App Store itself. A page that fails with a temporary error is retried, then named in the log, and the other sources continue. |
| Bills that surprise | You pay per result, one row per app, and `maxItems` caps the run before it starts. |

**What it does not do:** It returns support contacts of vendors, not personal emails of named people.

### Copy and paste: Claude (MCP)

```bash
claude mcp add --transport http apify "https://mcp.apify.com/?actors=maor-data-labs/shopify-app-store-vendor-leads" --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

Then ask: *"Run maor-data-labs/shopify-app-store-vendor-leads on these Shopify app vendors and give me a table."*

### Copy and paste: n8n

HTTP Request node, method `POST`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, JSON body = the Actor input:

```text
https://api.apify.com/v2/acts/maor-data-labs~shopify-app-store-vendor-leads/run-sync-get-dataset-items
```

Ready workflow file: [n8n-workflow.json](https://github.com/maorshabat15/apify-shopify-app-store-vendor-leads-n8n-mcp/blob/main/n8n-workflow.json)

### Free sample: 25 rows from your own target

[Ask for a free sample](https://github.com/maorshabat15/apify-shopify-app-store-vendor-leads-n8n-mcp/issues/new?title=Free+25-row+sample&body=Target%3A%20) with the public site or search term you care about. You get up to 25 live rows as CSV. The request is public, so leave out private details.
<!-- why:end -->

This repository holds ready-made integrations for the Apify Actor
[`maor-data-labs/shopify-app-store-vendor-leads`](https://apify.com/maor-data-labs/shopify-app-store-vendor-leads), so you can push its data into **n8n, Make (Integromat), Clay, Google
Sheets, Zapier** or any **AI agent over MCP** without writing a scraper.

- `n8n-workflow.json`: import into n8n (manual or daily schedule), which runs the Actor and returns CSV
- `mcp-config.json`: connects Claude Desktop, Cursor, VS Code or any MCP client to the Actor
- No servers, proxies or browser to maintain: the Actor runs on Apify's cloud.

## What data you get

Fields include: `appHandle`, `name`, `tagline`, `appUrl`, `developerName`, `developerUrl`, `developerWebsite`, `supportEmail`, `rating`, `reviewCount`, `pricingSummary`, `pricingPlans`, `launchedAt`, `categories`, `builtForShopify`, `languages`, `worksWith`, `iconUrl`, `scrapedAt`.

Real example record (from a live run):

```json
{
  "appHandle": "instafeed",
  "name": "Instafeed ‑ Instagram Feed ",
  "tagline": "Show Instagram feeds, Reels as shoppable videos and Insta UGC",
  "appUrl": "https://apps.shopify.com/instafeed",
  "developerName": "Mintt Studio",
  "developerUrl": "https://apps.shopify.com/partners/mintt-studio",
  "developerWebsite": "https://minttstudio.com",
  "supportEmail": "support@minttstudio.com",
  "rating": 4.9,
  "reviewCount": 2367,
  "pricingSummary": "Free plan available. Free trial available.",
  "pricingPlans": [
    {
      "name": "Starter",
      "price": "Free",
      "priceUsd": 0
    },
    {
      "name": "Pro",
      "price": "$8/month",
      "priceUsd": 8,
      "freeTrialDays": 7
    },
    {
      "name": "Plus",
      "price": "$20/month",
      "priceUsd": 20,
      "freeTrialDays": 7
    }
  ],
  "launchedAt": "2016-09-30",
  "categories": [
    "marketing-and-conversion-social-trust-social-proof",
    "store-design-images-and-media-image-gallery"
  ],
  "builtForShopify": true,
  "languages": [
    "English",
    "Spanish",
    "Portuguese (Brazil)"
  ],
  "worksWith": [
    "Checkout",
    "Shopify Admin",
    "Facebook"
  ],
  "iconUrl": "https://cdn.shopify.com/app-store/listing_images/ff3b61a8718cbdeb80d3a8dcf0b25014/icon/CMuQhfjG05EDEAE=.png",
  "scrapedAt": "2026-12-20T02:07:45.752Z"
}
```

## How to use Shopify App Store Vendor Leads & Pricing Intelligence with n8n

1. Download [`n8n-workflow.json`](n8n-workflow.json) and in n8n choose **Workflows → Import from file**.
2. Open the **Run shopify-app-store-vendor-leads on Apify** node and create an **HTTP Header Auth** credential:
   `Authorization` = `Bearer YOUR_APIFY_TOKEN` (get the token in Apify Console → Settings → API & Integrations).
3. Edit the JSON body (the Actor input) and run it. Results come back as items, ready for
   Google Sheets, Airtable, Postgres, Slack, HubSpot or a webhook.

The workflow calls the Apify API endpoint
`POST https://api.apify.com/v2/acts/maor-data-labs~shopify-app-store-vendor-leads/run-sync-get-dataset-items`, which runs the Actor
and returns the dataset in one request.

## How to connect Shopify App Store Vendor Leads & Pricing Intelligence to an AI agent (MCP)

Add [`mcp-config.json`](mcp-config.json) to your MCP client (Claude Desktop `claude_desktop_config.json`,
Cursor, Windsurf, VS Code). Use the hosted Apify MCP server (`https://mcp.apify.com`) or the local
`@apify/actors-mcp-server` package. Your agent can then call the Actor as a tool ("get me the data
for these sites") and reason over fresh results.

## How to send the data to Google Sheets

- **No code:** on the [Actor page](https://apify.com/maor-data-labs/shopify-app-store-vendor-leads) open *Integrations → Google Sheets* and pick a sheet.
  Every run appends rows automatically.
- **Through n8n:** replace the *Save results as CSV* node with a *Google Sheets → Append row* node.

## How to use it with Make (Integromat)

Use the official **Apify** app in Make: *Run an Actor* (`maor-data-labs/shopify-app-store-vendor-leads`, synchronous), then
*Get Dataset Items* → map them to Google Sheets, HubSpot, Pipedrive or Airtable modules.

## How to enrich rows in Clay

In Clay add an **HTTP API** enrichment column:
`POST https://api.apify.com/v2/acts/maor-data-labs~shopify-app-store-vendor-leads/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN`,
with a JSON body that passes the row's website/domain into the Actor input. Map the returned fields
to new columns.

## Example input

```json
{
  "categoryUrls": [
    {
      "url": "https://apps.shopify.com/categories/store-design"
    }
  ],
  "searchTerms": [],
  "maxItems": 20
}
```

## Pricing

Pay per result: **$5.00 per 1,000 results**, and you only pay for data you get. See current pricing on the [Actor page](https://apify.com/maor-data-labs/shopify-app-store-vendor-leads).

## FAQ

**Do I need to code?** No. Use the Apify Console, n8n, Make, Clay or Google Sheets.
**Is the data public?** Yes. The Actor reads only publicly available, structured sources, with no login.
**Can I schedule it?** Yes. Use Apify Schedules, or the daily trigger in the n8n workflow.

---
Built and maintained by [maor-data-labs on Apify](https://apify.com/maor-data-labs).
Repository: `apify-shopify-app-store-vendor-leads-n8n-mcp`. MIT licensed.

<!-- related-actors:start -->
## Related B2B Automation Actors by Maor Data Labs

Other ready-to-run Apify Actors from the same publisher, each with a free n8n workflow template:

- **[SaaS Pricing Plan Monitor](https://apify.com/maor-data-labs/saas-pricing-plan-monitor)** — track competitors’ SaaS plans, prices and limits, with a diff when they change. n8n template: [apify-saas-pricing-plan-monitor-n8n-mcp](https://github.com/maorshabat15/apify-saas-pricing-plan-monitor-n8n-mcp)
- **[Shopify Catalog & Price Monitor](https://apify.com/maor-data-labs/shopify-b2b-catalog-monitor)** — products, prices, discounts, SKUs and stock from any Shopify store. n8n template: [apify-shopify-b2b-catalog-monitor-n8n-mcp](https://github.com/maorshabat15/apify-shopify-b2b-catalog-monitor-n8n-mcp)
- **[WooCommerce Store API Extractor](https://apify.com/maor-data-labs/woocommerce-store-api-extractor)** — products, prices and stock from WooCommerce stores, no login needed. n8n template: [apify-woocommerce-store-api-extractor-n8n-mcp](https://github.com/maorshabat15/apify-woocommerce-store-api-extractor-n8n-mcp)
- **[Schema.org Business Lead Extractor](https://apify.com/maor-data-labs/schema-org-business-lead-extractor)** — company name, phone, email, address and socials from business websites. n8n template: [apify-schema-org-business-lead-extractor-n8n-mcp](https://github.com/maorshabat15/apify-schema-org-business-lead-extractor-n8n-mcp)

All Actors: [apify.com/maor-data-labs](https://apify.com/maor-data-labs)
<!-- related-actors:end -->
