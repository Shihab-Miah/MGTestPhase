# MGTestPhase

Version: `0.1.0` (`20261202_1238`)

A non-commercial, zero-dollar manga and webtoon reader web platform built for 60Hz–120Hz+ scrolling performance across mobile, tablet, and desktop.

## Core Stack ($0 Budget)

- **Frontend Hosting & CDN:** Cloudflare Pages (static-first / SSR, unlimited static bandwidth)
- **Edge API & Caching:** Cloudflare Workers (Edge Cache + Turnstile anti-spam on comments)
- **Catalog & Comments DB:** Turso (libSQL) or Cloudflare D1 (metadata, chapter indexes, series/chapter comments)
- **Scheduled Sync:** GitHub Actions cron workflows (incremental feed discovery and metadata updates)
- **Client State:** Browser IndexedDB (reading progress, bookmarks, reader settings, user-added extension repo configs)

## Resource Strategy

- **Open APIs & Archives:** MangaDex non-commercial API (with attribution and rate limits), AniList/Jikan metadata, NamiComi, Internet Archive, Comic Book Plus, Digital Comic Museum, and public OPDS feeds.
- **User-Supplied Extension Repos:** Modular `index.json` / Cubari-style JSON manifest / OPDS / local `.cbz` support managed client-side.

## Docs

- [Architecture & Core Plan (V0.1.0)](docs/MGTestPhase_Architecture_V0.1.0_20261202_1238.md)
