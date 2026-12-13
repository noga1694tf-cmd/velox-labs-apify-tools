# Velox Labs — Fast Zero-Browser Apify Actors for AI Agents (MCP), n8n & Data Pipelines

A production suite of **9 live, zero-browser Apify Actors** built for **B2B lead enrichment**, **Shopify e-commerce intelligence**, **domain/email verification**, **AI search (GEO/AEO) auditing**, **PDF-to-Markdown extraction**, **remote job aggregation**, and **real-time Google News & RSS briefings**.

Every Actor runs on **256 MB RAM** using pure HTTP, native DNS, and official public JSON/RSS APIs (no slow headless browsers, no residential proxy markups) with transparent **Pay-Per-Event** pricing and **Store tier discounts** (Bronze `-10%`, Silver `-20%`, Gold `-30%`).

> Also explore our free interactive calculators & developer utilities at **[Velox Tools](https://noga1694tf-cmd.github.io/velox-tools/)**.

---

## Published Apify Actors (9 Live on Apify Store)

| # | Actor | Best For | Base Pricing (Pay-Per-Event) | Apify Store |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Website Contact, Verified Emails & Tech Stack Enricher** | Extracting MX-verified emails, Cloudflare-protected emails, phones, socials, 40+ tech stack signals, SEO & `llms.txt` in one pass | `$2.50 / 1,000` domains | [Try on Apify](https://apify.com/velox_labs/website-contact-tech-enricher) |
| 2 | **Shopify Store, Products & Bestsellers Intelligence** | Pulling Shopify best-selling rankings, pricing, discounts, stock status, collections & 25+ installed Shopify apps via JSON | `$1.50 / 1,000` items | [Try on Apify](https://apify.com/velox_labs/shopify-store-bestsellers-analyzer) |
| 3 | **Bulk Domain Availability, RDAP WHOIS & DNS Checker** | Bulk domain availability, official IANA RDAP (1,200+ TLDs), registrar/expiry dates, brand keyword TLD expansion & live MX/SPF/DMARC | `$1.50 / 1,000` domains | [Try on Apify](https://apify.com/velox_labs/bulk-domain-rdap-checker) |
| 4 | **PDF to Clean Markdown, Text & Tables Extractor (AI & RAG)** | Converting remote PDF URLs into clean LLM-ready Markdown, page-by-page chunks, and structured tables | `$2.00 / 1,000` PDFs | [Try on Apify](https://apify.com/velox_labs/pdf-to-markdown-tables-extractor) |
| 5 | **Apple Podcasts & RSS Feed Lead, Email & Episode Extractor** | Finding podcasts by keyword/country and extracting verified host/owner emails, RSS feeds, episode lists & social links | `$2.00 / 1,000` podcasts | [Try on Apify](https://apify.com/velox_labs/podcast-rss-lead-extractor) |
| 6 | **Bulk Email Verifier, MX/SPF/DMARC & Mail Provider Detector** | Zero-SMTP-spam bulk email verification: syntax, disposable domain detection, role-account flags, live DNS MX/SPF/DMARC & provider detection | `$1.00 / 1,000` emails | [Try on Apify](https://apify.com/velox_labs/bulk-email-mx-security-verifier) |
| 7 | **AI Search (GEO/AEO) & Technical SEO Website Auditor** | Auditing sites for GPTBot/ClaudeBot/PerplexityBot `robots.txt` rules, `llms.txt`, JSON-LD schema types, meta tags & 0-100 SEO/GEO scores | `$2.50 / 1,000` pages | [Try on Apify](https://apify.com/velox_labs/ai-seo-geo-audit-crawler) |
| 8 | **Remote Tech & AI Jobs Aggregator (4 Boards Unified)** | Aggregating, deduplicating & normalizing remote tech & AI jobs across Remotive, Himalayas, Jobicy, and Arbeitnow with salary parsing | `$1.50 / 1,000` jobs | [Try on Apify](https://apify.com/velox_labs/remote-tech-ai-jobs-aggregator) |
| 9 | **Google News & Multi-RSS AI Briefing Scraper** | Extracting localized Google News by keyword/country/time window + custom RSS/Atom feeds with deduplication & RAG-ready markdown blocks | `$1.00 / 1,000` articles | [Try on Apify](https://apify.com/velox_labs/google-news-rss-ai-briefing) |

---

## Quick Start with AI Agents (MCP — Claude Desktop / Cursor / Windsurf)

All 9 Actors work directly through the official [Apify MCP Server](https://mcp.apify.com). Add this snippet to your MCP configuration to give your AI agent instant access:

```json
{
  "mcpServers": {
    "apify-velox-labs": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "velox_labs/website-contact-tech-enricher,velox_labs/shopify-store-bestsellers-analyzer,velox_labs/bulk-domain-rdap-checker,velox_labs/pdf-to-markdown-tables-extractor,velox_labs/podcast-rss-lead-extractor,velox_labs/bulk-email-mx-security-verifier,velox_labs/ai-seo-geo-audit-crawler,velox_labs/remote-tech-ai-jobs-aggregator,velox_labs/google-news-rss-ai-briefing"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

---

## Quick Start with n8n, Make & HTTP API

Use the official **Apify node** or call the synchronous dataset endpoint directly:

### 1. Remote Tech & AI Jobs Aggregator
```http
POST https://api.apify.com/v2/acts/velox_labs~remote-tech-ai-jobs-aggregator/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{
  "keywords": ["AI", "Python", "TypeScript"],
  "sources": ["remotive", "himalayas", "jobicy", "arbeitnow"],
  "maxJobs": 25,
  "remoteOnly": true
}
```

### 2. Google News & Multi-RSS AI Briefing
```http
POST https://api.apify.com/v2/acts/velox_labs~google-news-rss-ai-briefing/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{
  "queries": ["Artificial Intelligence", "SaaS startups"],
  "language": "en",
  "country": "US",
  "when": "7d",
  "maxItemsPerFeed": 15
}
```

### 3. Website Contact & Tech Stack Enricher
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

---

## Quick Start in JavaScript / Python

### JavaScript (`apify-client`)
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const run = await client.actor('velox_labs/remote-tech-ai-jobs-aggregator').call({
    keywords: ['AI', 'Engineer'],
    maxJobs: 25,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### Python (`apify-client`)
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("velox_labs/google-news-rss-ai-briefing").call(run_input={
    "queries": ["Artificial Intelligence"],
    "country": "US",
    "when": "7d",
    "maxItemsPerFeed": 15,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["headline"], "|", item["sourceDomain"])
```

---

## Why Velox Labs Actors?

- **Zero Headless Browser Bloat:** Pure HTTP + Cheerio + official APIs + native DNS = 1–3 second runs on 256 MB RAM.
- **High-Signal Structured Output:** Built for LLMs, RAG pipelines, n8n automations, and Apify MCP agents.
- **Predictable Costs:** Pay-Per-Event billing with Store tier discounts and no surprise compute bills.
