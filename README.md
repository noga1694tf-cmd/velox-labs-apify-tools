# Velox Labs — Fast Zero-Browser Apify Actors for AI Agents (MCP), n8n & Data Pipelines

A production suite of ultra-lightweight, zero-browser Apify Actors designed for **B2B lead enrichment**, **Shopify e-commerce intelligence**, and **bulk domain RDAP/DNS reconnaissance**.

Every Actor runs on **256 MB RAM** with pure HTTP / native DNS (no slow headless browsers, no residential proxy markups) and transparent **Pay-Per-Event** pricing.

---

## Published Apify Actors

| Actor | Best For | Pricing (Pay-Per-Event) | Apify Store |
| :--- | :--- | :--- | :--- |
| **Website Contact, Verified Emails & Tech Stack Enricher** | Extracting MX-verified emails, Cloudflare-protected emails, phones, socials, 40+ tech stack signals, SEO & `llms.txt` in one pass | `$2.50 / 1,000` domains | [Try on Apify](https://apify.com/velox_labs/website-contact-tech-enricher) |
| **Shopify Store, Products & Bestsellers Intelligence** | Pulling Shopify best-selling rankings, pricing, discounts, stock status, collections & 25+ installed Shopify apps via JSON | `$1.50 / 1,000` items | [Try on Apify](https://apify.com/velox_labs/shopify-store-bestsellers-analyzer) |
| **Bulk Domain Availability, RDAP WHOIS & DNS Checker** | Bulk domain availability, official IANA RDAP (1,200+ TLDs), registrar/expiry dates, brand keyword TLD expansion & live MX/SPF/DMARC | `$1.50 / 1,000` domains | [Try on Apify](https://apify.com/velox_labs/bulk-domain-rdap-checker) |

---

## Quick Start with AI Agents (MCP — Claude Desktop / Cursor / Windsurf)

All three tools work directly through the official [Apify MCP Server](https://mcp.apify.com). Add this to your MCP configuration to give your AI agent instant access to all three Actors:

```json
{
  "mcpServers": {
    "apify-velox-labs": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "velox_labs/website-contact-tech-enricher,velox_labs/shopify-store-bestsellers-analyzer,velox_labs/bulk-domain-rdap-checker"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

---

## Quick Start with n8n & Make

Use the official **Apify node** (or a single HTTP Request node calling the synchronous dataset endpoint):

```http
POST https://api.apify.com/v2/acts/velox_labs~website-contact-tech-enricher/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{
  "startUrls": ["https://apify.com", "https://stripe.com"],
  "maxPagesPerSite": 4,
  "verifyEmailMx": true,
  "detectTechStack": true,
  "checkAiReadiness": true
}
```

### Shopify Bestsellers Sync Call

```http
POST https://api.apify.com/v2/acts/velox_labs~shopify-store-bestsellers-analyzer/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{
  "storeUrls": ["https://allbirds.com"],
  "outputMode": "store_summary",
  "maxProductsPerStore": 25,
  "sortByBestselling": true,
  "detectShopifyApps": true
}
```

### Bulk Domain RDAP & Brand Keyword Expansion Call

```http
POST https://api.apify.com/v2/acts/velox_labs~bulk-domain-rdap-checker/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{
  "keywords": ["veloxlabs"],
  "tlds": ["com", "io", "ai", "app", "dev"],
  "checkRdap": true,
  "checkDns": true,
  "onlyAvailable": false
}
```

---

## Quick Start in JavaScript / Python

### JavaScript (`apify-client`)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const run = await client.actor('velox_labs/website-contact-tech-enricher').call({
    startUrls: ['https://stripe.com'],
    verifyEmailMx: true,
    detectTechStack: true,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### Python (`apify-client`)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("velox_labs/shopify-store-bestsellers-analyzer").call(run_input={
    "storeUrls": ["https://allbirds.com"],
    "outputMode": "products",
    "maxProductsPerStore": 20,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["bestsellerRank"], item["title"], item["priceMin"], item["currency"])
```

---

## Why Velox Labs Actors?

- **Zero Headless Browser Bloat:** Pure HTTP + Cheerio + official IANA RDAP + native DNS = 2-second runs at 256 MB RAM.
- **High-Signal Outputs:** Built-in Cloudflare `data-cfemail` decoding, DNS MX & disposable email scoring, 40+ tech & 25+ Shopify app detectors, and clean JSON schemas designed for LLMs and automation pipelines.
- **Predictable Costs:** Pay-Per-Event billing with no surprise compute bills.
