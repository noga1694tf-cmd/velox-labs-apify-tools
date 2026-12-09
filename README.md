# Velox Labs — 7 Fast Zero-Browser Apify Actors for AI Agents (MCP), n8n & Data Pipelines

A production suite of **7 ultra-lightweight, zero-browser Apify Actors** plus [61 free browser utilities](https://noga1694tf-cmd.github.io/velox-tools/) designed for **B2B lead enrichment**, **email deliverability & ESP fingerprinting**, **Shopify e-commerce intelligence**, **bulk domain RDAP/DNS reconnaissance**, **PDF-to-Markdown RAG ingestion**, **Podcast host lead discovery**, and **AI Search (GEO/AEO) & Technical SEO auditing**.

Every Actor runs on **256 MB RAM** with pure HTTP / native DNS (no headless browsers, no residential proxy markups) and transparent **Pay-Per-Event** pricing.

---

## Published Apify Actors (7-Tool Suite)

| # | Actor | Best For | Pricing (Pay-Per-Event) | Apify Store |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Website Contact, Verified Emails & Tech Stack Enricher** | MX-verified emails, Cloudflare-protected emails, phones, socials, 40+ tech signals, SEO & `llms.txt` | `$2.50 / 1,000` domains | [Try on Apify](https://apify.com/velox_labs/website-contact-tech-enricher) |
| **2** | **Shopify Store, Products & Bestsellers Intelligence** | Shopify best-selling rankings, pricing, discounts, stock status, collections & 25+ Shopify apps | `$1.50 / 1,000` items | [Try on Apify](https://apify.com/velox_labs/shopify-store-bestsellers-analyzer) |
| **3** | **Bulk Domain Availability, RDAP WHOIS & DNS Checker** | Bulk domain availability, official IANA RDAP (1,200+ TLDs), expiry dates, keyword TLD expansion & MX/SPF/DMARC | `$1.50 / 1,000` domains | [Try on Apify](https://apify.com/velox_labs/bulk-domain-rdap-checker) |
| **4** | **PDF to Clean Markdown, Text & Tables Extractor (AI & RAG)** | Converting PDF URLs into clean LLM-ready Markdown, page chunks, metadata, emails & links | `$2.00 / 1,000` PDFs | [Try on Apify](https://apify.com/velox_labs/pdf-to-markdown-tables-extractor) |
| **5** | **Apple Podcasts & RSS Feed Lead, Email & Episode Extractor** | Public `<itunes:email>` host emails, websites, 90-day activity & MP3 audio URLs from Apple Podcasts & RSS | `$2.00 / 1,000` podcasts | [Try on Apify](https://apify.com/velox_labs/podcast-rss-lead-extractor) |
| **6** | **Bulk Email Verifier, MX/SPF/DMARC & Mail Provider Detector** | Live DNS MX, SPF/DMARC, disposable/role/typo checks & Google Workspace / Microsoft 365 / Mimecast detection | `$1.00 / 1,000` emails | [Try on Apify](https://apify.com/velox_labs/bulk-email-mx-security-verifier) |
| **7** | **AI Search (GEO/AEO) & Technical SEO Website Auditor** | GPTBot/ClaudeBot/PerplexityBot `robots.txt` audit, `llms.txt`, JSON-LD schema types & 0–100 SEO/GEO scores | `$2.50 / 1,000` URLs | [Try on Apify](https://apify.com/velox_labs/ai-seo-geo-audit-crawler) |

---

## Free Companion Browser Tools (61 Utilities, Zero Signup)

Need quick single-item calculations before scaling in bulk? Try **[Velox Tools](https://noga1694tf-cmd.github.io/velox-tools/)** — 61 free browser-side calculators & utilities (Email Cleaner, 22 Shopify Niche Calculators, 20 Freelance Rate Calculators, 12 AI API Cost & ROI Calculators, Domain Generator, JSON/CSV/Markdown Converter, `llms.txt` Generator, and SaaS MRR Calculator).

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
        "velox_labs/website-contact-tech-enricher,velox_labs/shopify-store-bestsellers-analyzer,velox_labs/bulk-domain-rdap-checker,velox_labs/pdf-to-markdown-tables-extractor,velox_labs/podcast-rss-lead-extractor,velox_labs/bulk-email-mx-security-verifier,velox_labs/ai-seo-geo-audit-crawler"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```
