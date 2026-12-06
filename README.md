# Copper Consulting Agency — Portfolio

Working software by Copper Consulting Agency (Baton Rouge, LA). This is
**one business-grade system first, portfolio pieces second** — not a pile
of small scrapers or demos.

## The business system

**`bidfind`** (Go CLI) is the one integrated bidding system the agency
uses every day: find live bids, track deadlines, filter, parse listings,
and prepare bid work across LaPAC, BidNet Direct, BidExpress, and Source
Louisiana / SupplierOne. Daily workflow: `status` → `sync` → `deadlines`
→ `prep`, with an AI layer (`ai summarize|match|risks|draft`) that reads
bid docs, matches bids to capabilities, flags risks, and drafts supplier
emails — always labeled as an AI draft for human review. Live data is the
real mode (a dedicated live store, kept fresh by a scheduled daily LaPAC
sync); sample data is only a labeled offline fallback. 45 tests passing.
Planned repo: `github.com/CopperConsulting/bidfind`.

## biddesk — bidding tool for other businesses

**`biddesk`** (Go backend API server + Vue.js frontend dashboard) is the
12th product: the same bidding workflow as a full-stack tool for other
businesses the agency serves — live bid sync, matching per business,
storage, deadline tracking, AI summaries, and supplier-draft emails in a
dashboard. Its AI defaults to a free/open model served locally
(Hermes-style via Ollama) behind an OpenAI-compatible interface, deployable
locally on the same machine or on a VPS via one setting (the model base
URL); a pluggable paid-provider key slot stays for later if a stronger
model is wanted. With no model or key available it degrades gracefully to
rules-based mode. 19/19 Go tests passing; frontend builds clean.
Planned repo: `github.com/CopperConsulting/biddesk`.

## Honest status (applies to everything below)

- Every product is **built and tested locally**. **Nothing is deployed** —
  no live production service, no app-store listing, no mainnet contract
  deployment.
- **Live data is the real mode; sample data is only an offline fallback /
  demo mode**, clearly labeled wherever it is used. No bids, clients, or
  past performance are invented anywhere.
- **No tool submits a bid anywhere.** Bid submission always waits for the
  owner's explicit approval for that specific bid. AI output is always a
  labeled draft for human review — never auto-submitted or auto-sent.
- **Nothing here is pushed to GitHub yet.** Each product has a planned repo
  under the Copper Consulting organization (`CopperConsulting` on GitHub —
  never a personal account), marked "planned — not yet published" until it
  exists. This README is the index for the hub repo
  (`github.com/CopperConsulting/portfolio`), which links to each product
  repo.
- No personal name appears in any product, README, or proof file — only
  "Copper Consulting Agency" / "the owner".

## Portal coverage (all bidding tools)

- **LaPAC** (Louisiana state bids) — public, no login. Live-capable now:
  tools fetch the live listing or read the agency's synced bid data.
  `bidfind` syncs it daily (scheduled 6:00 AM Central); `biddesk` syncs
  on a configurable background interval.
- **BidNet Direct** (Louisiana Purchasing Group), **BidExpress**, and
  **Source Louisiana / SupplierOne** — login-gated. The tools read their
  bids only via an imported bids file in the agency's ops JSON shape; no
  tool logs in to, fetches from, or submits to any of these portals.

## The products

### The system + biddesk

| Language / stack | Product | What it does | Status (verified Dec 6, 2026) | Planned repo |
|---|---|---|---|---|
| Go | `bidfind` | The one business-grade CLI: list, search, filter, deadlines, live LaPAC sync, import, bid-prep sheets, status digest, AI summarize/match/risks/draft | 45 tests passing; live store 168 entries; daily sync scheduled 6:00 AM Central and verified; AI rules-based now, pluggable LLM slot (no key yet) | `github.com/CopperConsulting/bidfind` |
| Go + Vue.js | `biddesk` | Full-stack bidding tool for other businesses: Go API server + Vue dashboard, per-business matching, deadlines, AI summaries, supplier drafts | 19/19 Go tests passing; frontend builds clean; seeded 168 bids; live LaPAC sync fetched 140; AI defaults to free local open model (none installed on this machine — rules-based fallback proven), local-or-VPS via one setting, paid key slot kept | `github.com/CopperConsulting/biddesk` |

### Portfolio demonstrations — the same workflow in each language

Working, runnable, live-capable tools. They demonstrate the bidding
workflow in each language; they are not the system of record (that is
`bidfind`).

| # | Language | Product | What it does | Status (verified Dec 6, 2026) | Planned repo |
|---|---|---|---|---|---|
| 1 | C | `bidtool` | C11 CLI: filter bids by due date / keyword from CSV or live JSON | 11 checks passing; live `--data` run over the 168-entry ops file verified | `github.com/CopperConsulting/bidtool` |
| 2 | C++ | `bidfilter` | C++17 CLI: same filters, outputs JSON | 11 checks passing; live `--data` run over the 168-entry ops file verified | `github.com/CopperConsulting/bidfilter` |
| 3 | Rust | `bidscan` | Std-only Rust CLI: filter/summarize bids, live JSON or sample CSV | 16 `cargo test` tests passing; live `--data` run over the 168-entry ops file verified | `github.com/CopperConsulting/bidscan` |
| 4 | JavaScript / TypeScript | `lapac-parser` | LaPAC bid-listing HTML → structured JSON, filterable | 15 tests passing; live fetch parsed 140 bids from the real LaPAC page | `github.com/CopperConsulting/lapac-parser` |
| 5 | Vue.js | Bid Board | Vue 3 + Vite dashboard: search, filter, sort bids by due date | Build clean; served HTTP 200; live-data loader verified against the 168-entry ops file | `github.com/CopperConsulting/bid-board` |
| 6 | React | Deadline Tracker | React 18 + Vite + TypeScript: due-date countdowns, filter, search | Build clean (`tsc` + Vite); served HTTP 200; live-data loader verified against the 168-entry ops file | `github.com/CopperConsulting/deadline-tracker` |
| 7 | React Native | Bid Tracker | Expo app: bid list, detail view, status filter | `tsc` clean; web export builds and serves HTTP 200; live loader verified against the 168-entry ops file. Verified via web export + typecheck (no device/emulator in the build environment) | `github.com/CopperConsulting/bid-tracker` |
| 8 | Kotlin | `bidcli` | JVM CLI: filter bids by status / due date from CSV or live JSON | 10/10 tests passing; live `--data` run over the 168-entry ops file verified | `github.com/CopperConsulting/bidcli` |
| 9 | Python | `changelog-gen` | Conventional commits → CHANGELOG.md, incl. breaking-change flags | 31 stdlib unittest tests passing; demo CHANGELOG generated from fixture | `github.com/CopperConsulting/changelog-gen` |
| 10 | Solidity | `FlashExecutor` | Flash-loan arbitrage + Aave V3 liquidation executor (Balancer 0% / Aave 0.05%) | `forge build` clean; 9 fork tests passed on Arbitrum. **Not deployed to mainnet, not audited** | `github.com/CopperConsulting/flashexecutor` |

## Where the code lives (local, pre-push)

Each product lives in its own local directory under `~/workspace/portfolio/`,
mirroring its planned repo:

- `go/` — `bidfind` (the business system; + `README.md`, `PROOF.md` with
  verbatim test/run output; live store under `data/`, gitignored)
- `biddesk/` — `biddesk` (Go server + `frontend/` Vue app)
- `c/` — `bidtool`
- `cpp/` — `bidfilter`
- `rust/bidscan/` — `bidscan`
- `javascript-typescript/` — `lapac-parser`
- `vue/` — Bid Board
- `react/` — Deadline Tracker
- `react-native/` — Bid Tracker (Expo)
- `kotlin/` — `bidcli`
- `python/changelog-gen/` — `changelog-gen`
- `solidity/` — `FlashExecutor` contracts, fork tests, Foundry config

Every product directory has a `README.md` (what it does, how to run and
test it) and a `PROOF.md` (verbatim terminal output of the build, tests,
and demo/live runs that prove it works).

## Showcase

A shareable showcase website presents these same products with the same
honest status, led by the business system. It is built separately as a
hosted page; it links to no GitHub URL that does not exist yet.
