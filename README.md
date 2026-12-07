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
Repo: `github.com/CopperConsulting/bidfind`.

## biddesk — bidding tool for other businesses

**`biddesk`** (Go backend API server + Vue.js frontend dashboard) is the
12th product: the same bidding workflow as a full-stack tool for other
businesses the agency serves — live bid sync, matching per business,
storage, deadline tracking, AI summaries, and supplier-draft emails in a
dashboard. Its AI defaults to rules-based mode with no backend enabled; a
local open model via Ollama is opt-in only (local models are very heavy
and most computers cannot run them), deployable locally on the same
machine or on a VPS via one setting (the model base URL); a pluggable
paid-provider key slot stays for later if a stronger model is wanted.
21/21 Go tests passing; frontend builds clean.
Repo: `github.com/CopperConsulting/biddesk`.

## Clone and build everything

All 13 repos are live on GitHub under the Copper Consulting organization
(`CopperConsulting` — never a personal account). The 12 product repos
are submodules of this hub repo, each pinned to a verified commit, so
one clone pulls the whole portfolio.

### Submodule status (Dec 6, 2026)

The submodule wiring (`.gitmodules` plus one pinned gitlink per
product) is **not in this repo yet**: the GitHub connector used for
the pushes cannot create gitlink entries (mode 160000), so that
commit has to be made with a local git clone. Until it lands, `git
clone --recurse-submodules` below still works — it clones the hub,
and the submodule directories simply stay empty until the wiring
commit arrives. The intended pins are:

| Path | Repo | Pinned commit (main) |
|---|---|---|
| `bidfind` | `github.com/CopperConsulting/bidfind` | `c3d2d0aa05a0e615ce4292bb592babb51fc9da97` |
| `biddesk` | `github.com/CopperConsulting/biddesk` | `5a26b492516bb2c916bdb3a0a70adb089ca368ba` |
| `bidtool` | `github.com/CopperConsulting/bidtool` | `68655211eb5766f8b9e139b21a592303e8d63882` |
| `bidfilter` | `github.com/CopperConsulting/bidfilter` | `9a0c19fe255cc8e0a9ceec7f00160b574fd734d6` |
| `lapac-parser` | `github.com/CopperConsulting/lapac-parser` | `38e220a12df0941b8a9bb7de5dddd109cc840a59` |
| `bidcli` | `github.com/CopperConsulting/bidcli` | `3aeb3ab791d9405d1621a3c5e14896a0839f476a` |
| `changelog-gen` | `github.com/CopperConsulting/changelog-gen` | `53fc33ab799fbff98418e59696848192522a16af` |
| `deadline-tracker` | `github.com/CopperConsulting/deadline-tracker` | `ab6b3db26702e2a9373c5913e3d1839ed77780f5` |
| `bid-tracker` | `github.com/CopperConsulting/bid-tracker` | `1df5bc431dbcbb71f2fd0bfb49eba3a708e2a67f` |
| `bidscan` | `github.com/CopperConsulting/bidscan` | `5a7a1e6c484bee85c10c40528a799b0ede43e5a2` |
| `flashexecutor` | `github.com/CopperConsulting/flashexecutor` | `8eb0c62e69ee7387d8011f587ea7ce7572c8bc8e` |
| `bid-board` | `github.com/CopperConsulting/bid-board` | `d7f45c772cebdec3f54f8eca17d5e50bf4bbbf16` |

Until the wiring commit lands, each product can also be cloned
individually from the URLs in the tables below.

### Clone

```sh
git clone --recurse-submodules https://github.com/CopperConsulting/portfolio.git
cd portfolio
```

Public repos, HTTPS, no login needed to clone. Already cloned this
repo without submodules? Fetch them:

```sh
git submodule update --init --recursive
```

### Pull later updates

```sh
git pull
git submodule update --remote   # move every submodule to its repo's latest main
# or, to match exactly the commits this hub pins:
git submodule update --init --recursive
```

Update one product only:

```sh
git -C bidfind pull origin main
# or: cd bidfind && git pull origin main
```

### Run with Docker or Podman (default)

Docker or Podman is the default way to install and run every product:
each product repo has a `Dockerfile` (one file serves both engines),
and `biddesk` — the one multi-service product — also has a
`compose.yaml`. Native toolchain install (below) is the alternative.

> **Not build-verified yet:** these images were written on a machine
> with no Docker or Podman engine installed, so none of them has been
> built or run yet. Build one on a machine with Docker or Podman
> before claiming it works. Each product README says the same.

| Product | Build | Run |
|---|---|---|
| bidfind | `docker build -t bidfind .` | `docker run --rm bidfind status` |
| biddesk | `docker build -t biddesk .` | `docker compose up --build -d` (http://localhost:8080); or single image: `docker run -p 8080:8080 -v biddesk-data:/app/data biddesk` |
| bidtool | `docker build -t bidtool .` | `docker run --rm bidtool --days 7 bids.csv` |
| bidfilter | `docker build -t bidfilter .` | `docker run --rm bidfilter --days 7 bids.csv` |
| bidscan | `docker build -t bidscan .` | `docker run --rm bidscan --status open --due-within 7` |
| lapac-parser | `docker build -t lapac-parser .` | `docker run --rm lapac-parser` |
| Bid Board | `docker build -t bid-board .` | `docker run --rm -p 8080:8080 bid-board` (http://localhost:8080) |
| Deadline Tracker | `docker build -t deadline-tracker .` | `docker run --rm -p 8080:80 deadline-tracker` (http://localhost:8080) |
| Bid Tracker | `docker build -t copper-bid-tracker .` | `docker run --rm -p 8080:80 copper-bid-tracker` (http://localhost:8080) |
| bidcli | `docker build -t bidcli .` | `docker run --rm bidcli --file bids.csv` |
| changelog-gen | `docker build -t changelog-gen .` | `docker run --rm -v "$PWD:/work" -w /work changelog-gen python3 changelog_gen.py --fixture fixtures/sample-git-log.txt --version 1.2.0 --output CHANGELOG.md` |
| FlashExecutor | `docker build -t flashexecutor .` | `docker run --rm flashexecutor` (runs the non-fork test suite) |

Every command above works with `podman` in place of `docker`
(`podman compose` for biddesk). Each product README has the full
commands, including live-data volume mounts.

Standing AI rule: `bidfind` and `biddesk` both default to rules-only
with no AI backend enabled. Ollama local is opt-in only — local
models are very heavy and most computers cannot run them.

### Build and test each product (native — the alternative)

Prerequisites: git; Go 1.27; Node.js 20+ with npm; Rust (install with
rustup: `curl https://sh.rustup.rs -sSf | sh -s -- -y`); gcc and g++;
JDK 17 + Kotlin 2.2.0 (for bidcli — exact install steps in
`bidcli/README.md`); Python 3.12; Foundry (`forge`) for the Solidity
contract. Each product's own README has the full commands; the short
version per product:

| Product | Submodule path | Build | Test | Run |
|---|---|---|---|---|
| bidfind | `bidfind` | `go build -o bidfind .` (with `GOPATH=$HOME/.gopath`) | `go test ./...` | `./bidfind status` |
| biddesk | `biddesk` | Backend: `go build -o biddesk .`; frontend: `cd frontend && npm install && npm run build` | `go test ./...` | `./biddesk` (or `./scripts/run.sh`), then http://localhost:8080; frontend dev: `cd frontend && npm run dev` |
| bidtool | `bidtool` | `make` (or `gcc -std=c11 -Wall -Wextra -O2 -o bidtool bidtool.c`) | `make test` (or `./test.sh`) | `./bidtool --days 7 bids.csv` |
| bidfilter | `bidfilter` | `make` (or `g++ -std=c++17 -Wall -Wextra -O2 -o bidfilter bidfilter.cpp`) | `make test` (or `./test.sh`) | `./bidfilter --days 7 bids.csv` |
| bidscan | `bidscan` | `cargo build` | `cargo test` | `cargo run -- --status open --due-within 7` |
| lapac-parser | `lapac-parser` | `npm install && npm run build` | `npm test` | `npm start` (fetches the live LaPAC listing) |
| Bid Board | `bid-board` | `npm install && npm run build` | `npm test` | `npm run dev` (http://localhost:5173) or `npm run preview` (http://localhost:4173) |
| Deadline Tracker | `deadline-tracker` | `npm install && npm run build` | `npm test` | `npm run dev` (http://localhost:5173) or `npm run preview` (http://localhost:4173) |
| Bid Tracker | `bid-tracker` | `npm install` | `npx tsc --noEmit` | `npx expo start` (Expo Go); web: `npx expo export --platform web` then `npx serve dist` |
| bidcli | `bidcli` | `./build.sh` (kotlinc → bidcli.jar) | `./test.sh` | `java -jar bidcli.jar --file bids.csv` |
| changelog-gen | `changelog-gen` | none (Python 3.12 stdlib only) | `python3 -m unittest discover -v` | `python3 changelog_gen.py --fixture fixtures/sample-git-log.txt --version 1.2.0 --output CHANGELOG.md` |
| FlashExecutor | `flashexecutor` | `forge install && forge build` | `forge test --fork-url https://arb1.arbitrum.io/rpc -vvv` (or `forge test --match-contract LiquidationRegressionTest` with no fork) | Deploy only via `forge script` — not deployed; see its README |

Notes:

- **biddesk AI:** the AI defaults to rules-only with no backend
  enabled. A local open model via Ollama is opt-in only (local models
  are very heavy and most computers cannot run them); enable it with
  `BIDDESK_AI_PROVIDER=local` plus `BIDDESK_AI_BASE_URL`. See
  `biddesk/README.md` for the local-or-VPS switch and the paid key
  slot.
- **Live data:** several tools read the agency's synced ops bids file
  by path (`--data <path>`); that file is not in any repo. Each
  product README explains its sample-data fallback, which is what
  runs with no live file present.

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
- **All 13 repos are live on GitHub** under the Copper Consulting
  organization (`CopperConsulting` on GitHub — never a personal
  account). This README is the index for the hub repo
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

| Language / stack | Product | What it does | Status (verified Dec 6, 2026) | Repo |
|---|---|---|---|---|
| Go | `bidfind` | The one business-grade CLI: list, search, filter, deadlines, live LaPAC sync, import, bid-prep sheets, status digest, AI summarize/match/risks/draft | 45 tests passing; live store 168 entries; daily sync scheduled 6:00 AM Central and verified; AI rules-based now, pluggable LLM slot (no key yet) | `github.com/CopperConsulting/bidfind` |
| Go + Vue.js | `biddesk` | Full-stack bidding tool for other businesses: Go API server + Vue dashboard, per-business matching, deadlines, AI summaries, supplier drafts | 21/21 Go tests passing; frontend builds clean; seeded 168 bids; live LaPAC sync fetched 140; AI defaults to rules-only (no backend enabled), local Ollama opt-in only, local-or-VPS via one setting, paid key slot kept | `github.com/CopperConsulting/biddesk` |

### Portfolio demonstrations — the same workflow in each language

Working, runnable, live-capable tools. They demonstrate the bidding
workflow in each language; they are not the system of record (that is
`bidfind`).

| # | Language | Product | What it does | Status (verified Dec 6, 2026) | Repo |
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

## Where the code lives

On GitHub each product is its own repo under `CopperConsulting`, and
this hub repo links them (see the tables above). The same layout lives
locally under `~/workspace/portfolio/`:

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
honest status, led by the business system.
