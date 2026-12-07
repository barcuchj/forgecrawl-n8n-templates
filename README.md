# ForgeCrawl Free n8n Automation Templates

Production-ready, zero-browser **n8n workflow templates** powered by fast HTTP-first Actors from **[ForgeCrawl Labs](https://apify.com/forgecrawl)** on Apify.

## Included Templates (5 Ready-to-Import JSON Workflows)

| Template | Use Case | Apify Actors Used | File |
| --- | --- | --- | --- |
| **YouTube Transcript -> AI Executive Brief** | Webhook/Manual YouTube URL -> auto-translated transcript (`publishedAt` + residential proxy built-in) -> structured LLM TL;DR, Action Items & Markdown/Telegram digest | [`forgecrawl/youtube-video-transcript-scraper`](https://apify.com/forgecrawl/youtube-video-transcript-scraper) ($0.50/1k) | [`workflows/youtube-transcript-ai-summary-notion.json`](workflows/youtube-transcript-ai-summary-notion.json) |
| **Shopify Competitor Price & Restock Bot** | 6-hour stateful Shopify catalog monitor (no DB needed) detecting price drops, active sales, restocks & new launches -> Telegram | [`forgecrawl/shopify-products-fast-scraper`](https://apify.com/forgecrawl/shopify-products-fast-scraper) ($0.40/1k) | [`workflows/shopify-competitor-price-stock-alerts.json`](workflows/shopify-competitor-price-stock-alerts.json) |
| **App Store 1–2★ Competitor Review Miner** | Weekly Apple App Store low-star review scraper with deduplication -> LLM feature-gap, complaint & positioning digest -> Telegram | [`forgecrawl/appstore-reviews-apps-scraper`](https://apify.com/forgecrawl/appstore-reviews-apps-scraper) ($0.30/1k) | [`workflows/appstore-1star-competitor-review-miner.json`](workflows/appstore-1star-competitor-review-miner.json) |
| **B2B Hiring-Signal Lead Gen (EU)** | Daily Greenhouse/Lever/Ashby monitor + EU Impressum, VAT/IČO, Tech Stack & DNS MX enrichment -> Google Sheets | [`forgecrawl/ats-jobs-scraper`](https://apify.com/forgecrawl/ats-jobs-scraper) ($0.80/1k) + [`forgecrawl/eu-contact-impressum-enricher`](https://apify.com/forgecrawl/eu-contact-impressum-enricher) ($0.80/1k) | [`workflows/b2b-hiring-signal-eu-enricher.json`](workflows/b2b-hiring-signal-eu-enricher.json) |
| **CZ/AT Real Estate Deal Alert Bot** | 30-min Sreality.cz + Willhaben.at monitor with stateful deduplication & `price/m²` filter -> Telegram | [`forgecrawl/sreality-cz-scraper`](https://apify.com/forgecrawl/sreality-cz-scraper) ($0.60/1k) + [`forgecrawl/willhaben-at-scraper`](https://apify.com/forgecrawl/willhaben-at-scraper) ($0.60/1k) | [`workflows/cz-at-real-estate-telegram-alerts.json`](workflows/cz-at-real-estate-telegram-alerts.json) |

## Quick Start (2 Minutes)
1. Copy your Apify API token (`$5/mo` free tier included — covers thousands of runs).
2. Import any `.json` from `workflows/` into n8n (`Workflows -> Import from File`).
3. Fill in the **Config** node and click **Test workflow**.

## Technical Migration & Architecture Guides
- [How to Scrape Sreality.cz After `/api/cs/v2/estates` 404 (Next.js SSR & Exact City Filtering)](guides/sreality-nextjs-ssr-migration.md)
- [EU B2B Contact & Impressum Enrichment (DE/AT/CH/CZ) Without Per-Subpage Billing Shock](guides/eu-b2b-impressum-enrichment-without-per-page-billing.md)
