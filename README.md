# ForgeCrawl Free n8n Automation Templates

Production-ready, zero-browser **n8n workflow templates** powered by fast HTTP-first Actors from **[ForgeCrawl Labs](https://apify.com/forgecrawl)** on Apify.

## Included Templates

| Template | Use Case | Apify Actors Used | File |
| --- | --- | --- | --- |
| **B2B Hiring-Signal Lead Gen** | Daily Greenhouse/Lever/Ashby monitor + EU Impressum, VAT/IČO, Tech Stack & DNS MX enrichment -> Google Sheets | `forgecrawl/ats-jobs-scraper` + `forgecrawl/eu-contact-impressum-enricher` | `workflows/b2b-hiring-signal-eu-enricher.json` |
| **CZ/AT Real Estate Deal Alert Bot** | 30-min Sreality.cz + Willhaben.at monitor with stateful deduplication & `price/m²` filter -> Telegram | `forgecrawl/sreality-cz-scraper` + `forgecrawl/willhaben-at-scraper` | `workflows/cz-at-real-estate-telegram-alerts.json` |

## Quick Start (2 Minutes)
1. Copy your Apify API token (`$5/mo` free tier included).
2. Import any `.json` from `workflows/` into n8n (`Workflows -> Import from File`).
3. Fill in the **Config** node and test.

## Technical Migration & Architecture Guides
- [How to Scrape Sreality.cz After `/api/cs/v2/estates` 404 (Next.js SSR & Exact City Filtering)](guides/sreality-nextjs-ssr-migration.md)
- [EU B2B Contact & Impressum Enrichment (DE/AT/CH/CZ) Without Per-Subpage Billing Shock](guides/eu-b2b-impressum-enrichment-without-per-page-billing.md)
