# Velox Labs — Fast Zero-Browser Apify Actors for AI Agents (MCP), n8n & Data Pipelines

A production suite of **5 ultra-lightweight, zero-browser Apify Actors** plus [free browser utilities](https://noga1694tf-cmd.github.io/velox-tools/) designed for **B2B lead enrichment**, **Shopify e-commerce intelligence**, **bulk domain RDAP/DNS reconnaissance**, **PDF-to-Markdown RAG ingestion**, and **Podcast host lead discovery**.

Every Actor runs on **256 MB RAM** with pure HTTP / native DNS (no headless browsers, no residential proxy markups) and transparent **Pay-Per-Event** pricing.

---

## Published Apify Actors (5-Tool Suite)

| # | Actor | Best For | Pricing (Pay-Per-Event) | Apify Store |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Website Contact, Verified Emails & Tech Stack Enricher** | Extracting MX-verified emails, Cloudflare-protected emails, phones, socials, 40+ tech signals, SEO & `llms.txt` | `$2.50 / 1,000` domains | [Try on Apify](https://apify.com/velox_labs/website-contact-tech-enricher) |
| **2** | **Shopify Store, Products & Bestsellers Intelligence** | Pulling Shopify best-selling rankings, pricing, discounts, stock status, collections & 25+ Shopify apps via JSON | `$1.50 / 1,000` items | [Try on Apify](https://apify.com/velox_labs/shopify-store-bestsellers-analyzer) |
| **3** | **Bulk Domain Availability, RDAP WHOIS & DNS Checker** | Bulk domain availability, official IANA RDAP (1,200+ TLDs), registrar/expiry dates, brand keyword expansion & MX/SPF/DMARC | `$1.50 / 1,000` domains | [Try on Apify](https://apify.com/velox_labs/bulk-domain-rdap-checker) |
| **4** | **PDF to Clean Markdown, Text & Tables Extractor (AI & RAG)** | Converting PDF URLs into clean LLM-ready Markdown, page chunks, metadata, emails & links without external API keys | `$2.00 / 1,000` PDFs | [Try on Apify](https://apify.com/velox_labs/pdf-to-markdown-tables-extractor) |
| **5** | **Apple Podcasts & RSS Feed Lead, Email & Episode Extractor** | Searching Apple Podcasts & parsing RSS feeds for public `<itunes:email>` host emails, websites, 90-day activity & MP3 audio URLs | `$2.00 / 1,000` podcasts | [Try on Apify](https://apify.com/velox_labs/podcast-rss-lead-extractor) |

---

## Free Companion Browser Tools (No Signup Required)

Need quick single-item checks before scaling in bulk? Try **[Velox Tools](https://noga1694tf-cmd.github.io/velox-tools/)** — 19 free browser-side calculators & utilities (Email List Cleaner, Shopify Profit/ROAS Calculators across 12 niches, Domain Name Generator, JSON/CSV/Markdown Converter, `llms.txt` Generator, and SaaS MRR Calculator).

---

## Quick Start with AI Agents (MCP — Claude Desktop / Cursor / Windsurf)

```json
{
  "mcpServers": {
    "apify-velox-labs": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "velox_labs/website-contact-tech-enricher,velox_labs/shopify-store-bestsellers-analyzer,velox_labs/bulk-domain-rdap-checker,velox_labs/pdf-to-markdown-tables-extractor,velox_labs/podcast-rss-lead-extractor"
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

Call any Actor synchronously with a single HTTP Request node:

```http
POST https://api.apify.com/v2/acts/velox_labs~website-contact-tech-enricher/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{
  "startUrls": ["https://apify.com", "https://stripe.com"],
  "verifyEmailMx": true,
  "detectTechStack": true
}
```

### Extract Podcast Host Emails in 1 Call

```http
POST https://api.apify.com/v2/acts/velox_labs~podcast-rss-lead-extractor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{
  "searchQueries": ["saas marketing"],
  "maxResultsPerQuery": 25,
  "onlyWithEmail": true
}
```

### Convert PDF URLs to RAG Markdown in 1 Call

```http
POST https://api.apify.com/v2/acts/velox_labs~pdf-to-markdown-tables-extractor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{
  "pdfUrls": ["https://pdfobject.com/pdf/sample.pdf"],
  "includePageBreakdown": true
}
```

---

## Quick Start in JavaScript / Python

```javascript
import { ApifyClient } from 'apify-client';
const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('velox_labs/podcast-rss-lead-extractor').call({
    searchQueries: ['artificial intelligence'],
    maxResultsPerQuery: 20,
    onlyWithEmail: true,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```
