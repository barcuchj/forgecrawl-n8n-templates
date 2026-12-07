# How to Scrape Sreality.cz After `/api/cs/v2/estates` 404 (Next.js SSR Guide)

If your Czech real estate scraper recently started failing with **`HTTP 404 Not Found`** on `https://www.sreality.cz/api/cs/v2/estates` or getting stuck on **Seznam CMP consent dialogs** in Playwright, here is what changed—and the cleanest HTTP-only way to migrate.

## What Changed on Sreality.cz?

1. **Legacy REST v2 retired:** The old `/api/cs/v2/estates` endpoint now returns `HTTP 404`.
2. **New Next.js SSR architecture:** Sreality.cz now server-renders search pages (`/hledani/...`) with hydrated React Query state embedded directly inside `<script id="__NEXT_DATA__">`.
3. **Browser consent walls:** Launching headless Chrome/Playwright from cloud IPs frequently hits Seznam consent redirects, driving high failure rates and slow runtimes.

## Pure-HTTP Extraction Pattern (Zero Playwright)

### 1. Server-side filtering down to exact city, town, district, or street
Instead of scraping an entire Czech region (`kraj`) and filtering locally, pass `?region=` directly in the search URL—Sreality resolves municipalities, quarters, wards, and streets server-side:

```text
https://www.sreality.cz/hledani/prodej/byty?region=Brno&velikost=2%2Bkk&plocha-od=40&plocha-do=70&cena-do=9000000
https://www.sreality.cz/hledani/prodej/byty?region=Praha+6&strana=2
https://www.sreality.cz/hledani/prodej/byty?region=Mikulov&vzdalenost=10
```

### 2. Parse `estatesSearch` from `__NEXT_DATA__`
Locate the React Query entry in `props.pageProps.dehydratedState.queries` where `queryKey[0] === "estatesSearch"`. Each item in `state.data.results` contains:
- `id`, `name`, `priceCzk`, `priceCzkPerSqM`
- `categoryMainCb`, `categorySubCb` (`2+kk`, `3+1`, …), `categoryTypeCb`
- `locality` (`street`, `city`, `cityPart`, `district`, `region`, `latitude`, `longitude`)
- `images[]` (prepend `https:` to protocol-relative `//d18-a.sdn.cz/...` URLs)

### 3. Fast JSON detail pages without locale redirect loops
Instead of scraping 600 KB HTML detail pages (which can trigger locale redirects when `Accept-Language` defaults to `en-US`), read `buildId` from `__NEXT_DATA__` and fetch:

```text
https://www.sreality.cz/_next/data/{buildId}/cs/detail/{type}/{main}/{sub}/{locality}/{id}.json
```
Always send `Accept-Language: cs-CZ,cs;q=0.9` to avoid redirect loops.

## Ready-Made Alternative & Free n8n Bot

If you don't want to maintain Sreality SSR parsing, pagination, and proxy rotation yourself:
- **HTTP-First Apify Actor:** [`forgecrawl/sreality-cz-scraper`](https://apify.com/forgecrawl/sreality-cz-scraper) — `$0.60 / 1,000 results`, `$0` start fee, server-side city/town/district/radius/disposition/area/price filters.
- **Free n8n Telegram Alert Bot:** [`workflows/cz-at-real-estate-telegram-alerts.json`](../workflows/cz-at-real-estate-telegram-alerts.json) — monitors Sreality.cz + Willhaben.at every 30 minutes and alerts only on new listings below your target `price/m²`.

*(Full disclosure: ForgeCrawl Labs maintains the Actors referenced above.)*
