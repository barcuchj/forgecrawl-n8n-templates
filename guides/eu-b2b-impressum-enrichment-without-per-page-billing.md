# EU B2B Contact & Impressum Enrichment (DE/AT/CH/CZ) Without Per-Subpage Billing Shock

One of the most common frustrations with legacy contact scrapers on Apify is **unpredictable per-page billing**: you pass 1,000 company domains expecting a `$2` bill, the crawler follows 10–30 internal links per site, and your invoice jumps to `$20–$70+`—often returning unverified or dead emails (`noreply@`, expired domains) without European legal identifiers.

## Recommended HTTP-First EU Enrichment Architecture

1. **Targeted Legal Page Discovery (Max 3–5 Pages/Domain):**
   Never spider an entire website. Fetch the homepage and prioritize only high-signal legal & contact routes:
   - German/Austrian/Swiss: `/impressum`, `/imprint`, `/kontakt`, `/rechtliches`, `/ueber-uns`
   - Czech/Slovak: `/kontakt`, `/obchodni-podminky`, `/fakturacni-udaje`, `/o-nas`
2. **Parse Structured EU Legal Identifiers & Multiple Executives:**
   - **Czechia:** `IČO` (validate with modulo-11 checksum so random 8-digit numbers never pollute your CRM!) and `DIČ` (`CZ...`).
   - **DACH:** German `USt-IdNr` (`DE...`) & `HRB`/`HRA`, Austrian `ATU` & `FN`, Swiss `CHE-UID`.
   - **Multiple Decision Makers:** Split comma/`und`/`&`-delimited lists after `Geschäftsführer`, `Vorstand`, `Vertreten durch`, or `Jednatelé` into individual executive names.
   - **Separate Voice vs. Fax:** Extract `Fax`/`Telefax` numbers into a dedicated `faxNumbers[]` field so sales dialers never call fax lines.
3. **Run Free DNS MX Verification Before Paid SMTP Tools:**
   A lightweight `dns.resolveMx(domain)` check filters out dead domains and typos in milliseconds and flags role-based addresses (`info@`, `office@`, `fakturace@`) separately from personal emails.
4. **Hard Per-Domain Timeouts:**
   Enforce a strict per-request (15s) and per-domain (45s) timeout so one slow corporate server never stalls a 500-domain batch.

## Ready-Made Actor & Free n8n Hiring-Signal Template

- **HTTP-First Apify Actor:** [`forgecrawl/eu-contact-impressum-enricher`](https://apify.com/forgecrawl/eu-contact-impressum-enricher) — billed strictly **1 event per enriched domain (`$0.80 / 1,000 domains`)** regardless of how many Impressum/Contact subpages are checked, `$0` Actor start fee, built-in DNS MX validation, `faxNumbers[]`, multiple `managingDirectors[]`, and 25+ tech stack detections.
- **Free n8n B2B Workflow:** [`workflows/b2b-hiring-signal-eu-enricher.json`](../workflows/b2b-hiring-signal-eu-enricher.json) — monitors Greenhouse/Lever/Ashby hiring signals and auto-enriches hiring companies into Google Sheets.

*(Full disclosure: ForgeCrawl Labs maintains the Actors referenced above.)*
