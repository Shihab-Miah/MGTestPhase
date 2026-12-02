# MGTestPhase Architecture & Core Plan

- **Version:** `0.1.0`
- **Build Timestamp:** `20261202_1238`
- **Status:** Phase 1 Complete (Pre-Implementation Blueprint)

## 1. Constraints & Billing Safety

- **Budget:** Strictly non-commercial, `$0` target.
- **No Uncapped Object Storage:** Cloudflare R2 has no hard spending cap above its 10 GB free tier. Do not bulk-mirror external images into R2. Store only lightweight metadata and chapter pointers in Turso/D1, and resolve chapter page manifests on demand from compliant open APIs/archives or user-connected local/OPDS sources.
- **Zero-Card Core:** Cloudflare Pages, Workers, D1, Turso, and public GitHub Actions operate with no billing risk.

## 2. Website Structure

- `/` — Home (Continue Reading from IndexedDB, Latest Updates, Trending, Format filters)
- `/browse` — Search with include/exclude tag filters, status, language, and sort controls
- `/series/[slug]` — Metadata, alt titles, group attribution, Start/Continue Reading, filterable chapter list, series comments
- `/read/[series]/[chapter]` — Full-viewport 120Hz reader (Vertical Webtoon Strip, Paged RTL/LTR, Double-Page Spread, tap/keyboard HUD, chapter comments)
- `/library` — Reading statuses, history, JSON backup import/export
- `/extensions` — User-managed `index.json` repo loader, OPDS/Suwayomi endpoints, local `.cbz` reader
- `/settings` — Reader defaults, preload depth, AMOLED black/dark/light themes

## 3. High-Refresh-Rate (60Hz–120Hz+) Reader Engineering

1. **Virtual Windowing:** Render only visible panels + ±2–3 adjacent panels while keeping exact `aspect-ratio` containers for offscreen panels to avoid mobile GPU memory pressure and eliminate layout shift (`0 CLS`).
2. **Off-Main-Thread Pre-Decoding:** Prefetch next 2–4 panels/pages and invoke `img.decode()` ahead of viewport entry.
3. **Compositor-Only Motion:** Animate HUDs and drawers strictly via `transform` and `opacity`; attach `passive: true` scroll/touch listeners; apply `content-visibility: auto` on catalog grids.
4. **Edge + Local Caching:** Cache catalog payloads at Cloudflare Edge and in IndexedDB for instant back/forward navigation.

## 4. Source Connector & Automated Sync Pipeline

- **GitHub Actions Cron** fetches global "Latest Updates" feeds incrementally from approved open APIs/archives and upserts normalized metadata into Turso/D1.
- **No Anti-Bot Bypass / Unauthorized Mirroring:** Connectors target documented, open, non-commercial APIs, public-domain comic archives, OPDS catalogs, and official deep-link metadata hubs.

## 5. SEO & Community Layer

- Server-rendered canonical `/series/[slug]` pages with `ComicSeries`/`Book` JSON-LD metadata and XML sitemaps.
- Chapter-anchored and series-anchored comments stored in D1/Turso with spoiler tags, nested replies, and Cloudflare Turnstile spam protection.
