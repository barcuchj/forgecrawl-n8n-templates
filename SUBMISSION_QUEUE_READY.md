# n8n Creator Portal — Submission Queue Ready (ForgeCrawl Labs)

All 3 templates below have been offline-validated (`validate_n8n_template.py`: **100% PASS**, 0 overlaps, 0 secrets, 0 hardcoded credentials, 0 `NoOp` nodes) and every `Code` node has been unit-tested in Node.js against real Actor output schemas.

> **Reminder (`creators.n8n.io` slot rule):** Submit **one fresh template at a time** via *Share new template* (never resubmit into stale `IMPLEMENT CHANGES` cards or use *Upload new version* on already-published templates).

---

## Template 1: B2B Hiring-Intent Lead Pipeline

- **Workflow JSON:** `workflows/b2b-hiring-intent-eu-lead-pipeline.json`
- **Node Count:** 31 functional nodes + 11 sticky notes (1 yellow overview + 10 gray sections)
- **ForgeCrawl Actors Used:**
  - [`forgecrawl/ats-jobs-scraper`](https://apify.com/forgecrawl/ats-jobs-scraper?fpr=forgecrawl)
  - [`forgecrawl/eu-contact-impressum-enricher`](https://apify.com/forgecrawl/eu-contact-impressum-enricher?fpr=forgecrawl)
  - [`forgecrawl/bulk-email-mx-validator`](https://apify.com/forgecrawl/bulk-email-mx-validator?fpr=forgecrawl)
- **Creator Portal Title:** `Qualify B2B hiring-intent leads with Apify, OpenAI & Slack`
- **Categories:** `Sales`, `Lead Generation`, `AI`
- **Short Description (<= 160 chars):**
  `Detect hiring companies on Greenhouse, Lever & Ashby, enrich EU Impressum contacts + MX-verified emails, score ICP fit with an AI agent, and send Slack/Gmail briefs.`

### Long Description (Copy-Paste to `creators.n8n.io`)

```markdown
## Quick overview

Turn live engineering and executive job postings into verified, ICP-scored B2B sales leads without manual prospecting or brittle browser scrapers. This production workflow monitors Greenhouse, Lever, and Ashby career boards, enriches newly hiring companies with EU Impressum legal data and tech stacks, validates every email address via live DNS MX checks, and uses an AI ICP Qualification Agent to score fit and draft role-specific outreach openers.

## How it works

1. **Dual intake & config guard**: Runs automatically every weekday at 08:30 via Schedule Trigger or on demand through an internal SDR Form Trigger. An IF + Stop and Error guard halts execution early if placeholder tokens have not been replaced.
2. **ATS hiring-signal extraction & 30-day deduplication**: Calls the HTTP-first [ATS Jobs Scraper](https://apify.com/forgecrawl/ats-jobs-scraper?fpr=forgecrawl) on Apify, compares results against your Google Sheets `SeenAccounts` tab and 30-day workflow static memory, and computes a hiring-velocity score per company based on open role count, senior/executive ratio, and remote distribution.
3. **EU Impressum & tech stack enrichment**: Sends new hiring domains to [EU Contact & Impressum Enricher](https://apify.com/forgecrawl/eu-contact-impressum-enricher?fpr=forgecrawl) to extract Impressum emails, VAT/IČO identifiers, managing directors, LinkedIn URLs, and detected technologies.
4. **Bulk DNS MX & disposable filtering**: Validates all extracted emails in one batch via [Bulk Email MX Validator](https://apify.com/forgecrawl/bulk-email-mx-validator?fpr=forgecrawl), discarding invalid syntax and disposable domains while prioritizing direct non-role contacts.
5. **AI ICP Qualification Agent**: Iterates through verified accounts using an n8n AI Agent (`gpt-4o-mini`) equipped with a Think tool, a live Company Homepage HTTP Request tool, and a Structured Output Parser to assign a 0–100 ICP score, tier (`A`/`B`/`C`), buying-signal summary, and a 2-sentence personalized opener.
6. **CRM logging & multi-channel digest**: Routes Tier-A accounts to Google Sheets (`QualifiedLeads`) and lower-fit accounts to `NurtureQueue`, exports a clean HTML brief, and delivers daily summaries to Slack and Gmail—backed by a dedicated Error Trigger alert.

## Setup

1. Create a Google Sheet with three tabs: `SeenAccounts`, `QualifiedLeads`, and `NurtureQueue`.
2. Open **Set Pipeline Config** and replace `YOUR_APIFY_API_TOKEN`, `YOUR_GOOGLE_SHEET_ID`, `YOUR_SLACK_CHANNEL_ID`, and `YOUR_SALES_EMAIL`.
3. Connect your OpenAI, Google Sheets, Slack, and Gmail credentials in n8n.
4. Run a manual test using **On-Demand Account Scan Form** or wait for the weekday schedule.

## Requirements

- [Apify account](https://apify.com?fpr=forgecrawl) (free tier covers hundreds of runs) with API token
- OpenAI API key (`gpt-4o-mini` or compatible chat model)
- Google Sheets, Slack, and Gmail accounts connected in n8n

## Customization

- Update `boards` and `keyword` in **Set Pipeline Config** to track any Greenhouse, Lever, or Ashby company boards.
- Adjust `minIcpScore` (default `70`) to tighten or widen Tier-A qualification criteria.
- Edit the AI Agent system prompt to reflect your exact product value proposition and target persona.
```

---

## Template 2: Competitor App & Reddit Churn Radar

- **Workflow JSON:** `workflows/competitor-app-reddit-churn-radar.json`
- **Node Count:** 29 functional nodes + 11 sticky notes (1 yellow overview + 10 gray sections)
- **ForgeCrawl Actors Used:**
  - [`forgecrawl/appstore-reviews-apps-scraper`](https://apify.com/forgecrawl/appstore-reviews-apps-scraper?fpr=forgecrawl)
  - [`forgecrawl/reddit-ai-research-scraper`](https://apify.com/forgecrawl/reddit-ai-research-scraper?fpr=forgecrawl)
- **Creator Portal Title:** `Track competitor App Store & Reddit churn signals with Apify & OpenAI`
- **Categories:** `Product`, `Marketing`, `AI`
- **Short Description (<= 160 chars):**
  `Mine 1-2 star competitor App Store reviews and Reddit switching threads in parallel, cluster pain points, generate AI battlecards, and log cards to Notion, Sheets & Slack.`

### Long Description (Copy-Paste to `creators.n8n.io`)

```markdown
## Quick overview

Spot competitor product regressions, billing backlash, and switching intent before your sales and product teams hear about them anecdotally. This workflow combines 1–2 star Apple App Store reviews with Reddit complaint threads in parallel, deduplicates feedback over a 90-day sliding window, clusters recurring pain points, and deploys an AI Churn & Feature-Gap Agent to produce battlecards and roadmap tickets in Notion, Google Sheets, and Slack.

## How it works

1. **Weekly schedule, PM webhook & validation guard**: Triggers every Monday at 09:00 or on demand via a POST webhook (`/competitor-churn-radar`) so product managers can audit any competitor set. Stops cleanly if the Apify API token placeholder is still present.
2. **Parallel cross-channel collection**: Runs [App Store Reviews Scraper](https://apify.com/forgecrawl/appstore-reviews-apps-scraper?fpr=forgecrawl) (filtered to `maxRating: 2` and `onlyNewReviews: true`) alongside [Reddit AI Research Scraper](https://apify.com/forgecrawl/reddit-ai-research-scraper?fpr=forgecrawl) (targeting switching/pricing/performance threads with nested comments) and merges both feeds.
3. **90-day pain-point deduplication & clustering**: Normalizes both schemas, tracks seen review and post IDs with automatic 90-day TTL pruning, classifies each item into `crash_bug`, `billing_pricing`, `switching_intent`, `performance_ux`, or `missing_feature`, and aggregates high-urgency clusters (`urgencyScore >= 40`).
4. **AI Churn & Feature-Gap Agent**: Evaluates each top pain cluster using an AI Agent (`gpt-4o-mini`) with a Think tool and a live iTunes Lookup HTTP tool to verify current competitor app versions before outputting structured root-cause analysis, churn risk (1–10), a roadmap proposal, and a sales battlecard talk track.
5. **Notion, Google Sheets & Slack distribution**: Logs cluster metrics to Google Sheets (`ChurnRadarLog`), creates Notion feature-gap database pages, exports a downloadable Markdown battlecard, posts a weekly Slack digest, and escalates P0 competitor crash spikes immediately.

## Setup

1. Create a Google Sheet with a `ChurnRadarLog` tab and a Notion database for feature-gap cards.
2. Open **Set Competitor Radar Config** and replace `YOUR_APIFY_API_TOKEN`, `YOUR_GOOGLE_SHEET_ID`, `YOUR_NOTION_DATABASE_ID`, and `YOUR_SLACK_CHANNEL_ID`.
3. Add your target Apple App Store numeric IDs (`appIds`) and relevant subreddits (`subreddits`).
4. Connect OpenAI, Google Sheets, Notion, and Slack credentials in n8n.

## Requirements

- [Apify account](https://apify.com?fpr=forgecrawl) with API token
- OpenAI API key (`gpt-4o-mini`)
- Google Sheets, Notion, and Slack credentials in n8n

## Customization

- Change `country` (e.g. `us`, `gb`, `de`) and `searchQuery` in **Set Competitor Radar Config** to monitor regional stores or specific competitor brand names.
- Lower or raise the `urgencyScore >= 40` filter in **Filter High-Urgency Clusters** to control weekly volume.
- Trigger ad-hoc audits by POSTing `{ "appIds": ["..."], "subreddits": ["..."] }` to **Product PM Webhook Trigger**.
```

---

## Template 3: Shopify Competitor Price & Stockout Spy

- **Workflow JSON:** `workflows/shopify-competitor-price-stockout-spy.json`
- **Node Count:** 28 functional nodes + 11 sticky notes (1 yellow overview + 10 gray sections)
- **ForgeCrawl Actors Used:**
  - [`forgecrawl/shopify-products-fast-scraper`](https://apify.com/forgecrawl/shopify-products-fast-scraper?fpr=forgecrawl)
- **Creator Portal Title:** `Monitor Shopify competitor price drops & stockouts with Apify & OpenAI`
- **Categories:** `E-commerce`, `Sales`, `AI`
- **Short Description (<= 160 chars):**
  `Track competitor Shopify catalogs every 6 hours, diff historical prices (>=5% drops) and stockouts against Google Sheets, get AI pricing strategy notes, and alert Telegram & Slack.`

### Long Description (Copy-Paste to `creators.n8n.io`)

```markdown
## Quick overview

Protect your e-commerce margins and capture competitor stockout demand automatically. This workflow monitors competitor Shopify storefronts every 6 hours, compares live SKU prices and stock availability against your historical Google Sheets ledger, detects price drops of 5% or more alongside sudden stockouts and restocks, and runs an AI Pricing Strategy Agent to recommend margin-safe counter-moves via Telegram, Slack, and CSV reports.

## How it works

1. **6-hour schedule, merchandising form & config guard**: Runs automatically every 6 hours or on demand via an Ad-Hoc Store Audit Form where merchandisers can override store URLs, keyword filters, or the minimum price-drop percentage.
2. **Fast Shopify catalog scrape & historical read**: Calls [Shopify Products Fast Scraper](https://apify.com/forgecrawl/shopify-products-fast-scraper?fpr=forgecrawl) in parallel with reading your Google Sheets `PriceSnapshots` tab, then merges live and historical state.
3. **Historical diff engine (price drops >= 5% & stockouts)**: Compares every SKU against its last recorded price and availability (backed by Sheets plus a 30-day TTL static cache), flagging `price_drop` (`dropPct >= minDropPct`), `stockout`, and `restock` events. Quiet runs log a lightweight audit row to `RunHeartbeat`.
4. **Event routing & AI Pricing Strategy Agent**: Routes top priority price drops and stockouts into a batched AI Agent (`gpt-4o-mini`) equipped with a Think tool and a live Shopify Product `.json` verification tool to inspect variant-level inventory and classify each move (`flash_sale`, `clearance`, `stockout_opportunity`, `restock_watch`) with actionable pricing and ad-bidding guidance.
5. **Ledger logging, CSV export & instant alerts**: Appends fresh prices to `PriceSnapshots` and AI strategy notes to `PricingAlerts`, exports a downloadable CSV summary, and sends instant alerts to both Telegram and Slack—with a dedicated Error Trigger fallback.

## Setup

1. Create a Google Sheet with three tabs: `PriceSnapshots`, `PricingAlerts`, and `RunHeartbeat`.
2. Open **Set Competitor Store Config** and replace `YOUR_APIFY_API_TOKEN`, `YOUR_GOOGLE_SHEET_ID`, `YOUR_TELEGRAM_CHAT_ID`, and `YOUR_SLACK_CHANNEL_ID`.
3. Add your competitor Shopify storefront or collection URLs in `storeUrls`.
4. Connect OpenAI, Google Sheets, Telegram, and Slack credentials in n8n.

## Requirements

- [Apify account](https://apify.com?fpr=forgecrawl) with API token
- OpenAI API key (`gpt-4o-mini`)
- Google Sheets, Telegram Bot, and Slack credentials in n8n

## Customization

- Adjust `minDropPct` (default `5`) and `keywordFilter` inside **Set Competitor Store Config** to focus on hero product categories.
- Track specific collections (e.g. `https://store.com/collections/bestsellers`) by passing collection URLs in `storeUrls`.
- Update the schedule interval in **Every 6 Hours Price Check** to hourly during Black Friday / Q4 promotional events.
```
