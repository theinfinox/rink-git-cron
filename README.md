# RINK Sync Engine (`rink-git-cron`)

The shared serverless ETL data pipeline, fail-safe static JSON API, and WebP asset CDN powering the **Research Innovation Network Kerala (RINK)** portals under **Kerala Startup Mission (KSUM)**.

Live CDN Index: **[https://rink-git-cron.vercel.app/](https://rink-git-cron.vercel.app/)**

---

## Table of Contents

1. [Documentation Index](#1-documentation-index)
2. [Architecture & Data Flow](#2-architecture--data-flow)
3. [Active Datasets & Endpoints](#3-active-datasets--endpoints)
4. [Pipeline Capabilities & Built-In Fail-Safes](#4-pipeline-capabilities--built-in-fail-safes)
5. [Automation & Hosting](#5-automation--hosting)
6. [Local Quick Start & Scripts](#6-local-quick-start--scripts)
7. [Repository Structure](#7-repository-structure)
8. [Configuration & License](#8-configuration--license)

---

## 1. Documentation Index

| Guide | Purpose | Audience |
|---|---|---|
| **[minimal_sop_ksum.md](minimal_sop_ksum.md)** | Step-by-step data entry, proofreading, approval, and Drive image rules with visual flowcharts | Non-tech data entry team, interns, proofreaders |
| **[HOSTING.md](HOSTING.md)** | Fail-safe cloud (`Vercel + GitHub Actions`) and self-hosted (`Docker Compose + Nginx` / `PM2 + Cron`) setup & recovery runbooks | DevOps, SRE, SysOps engineers |
| **[HANDOVER_NOTES.md](HANDOVER_NOTES.md)** | System inventory, Google Sheet IDs, completed production hardening, and lead transfer checklist | Engineering leads & project maintainers |
| **[SHEETS_CONFIG_GUIDE.md](SHEETS_CONFIG_GUIDE.md)** | Complete reference for declarative YAML rules in `config/sheets.yaml` | Backend / config maintainers |
| **[public/API_DIRECTORY.md](public/API_DIRECTORY.md)** | Auto-generated endpoint map, row counts, and image analytics from the latest sync | Frontend & API consumers |
| **[public/LLM_REPORT.md](public/LLM_REPORT.md)** | Auto-generated zero-token AI chunk & `llms.txt` index summary | AI / LLM tooling integrations |

---

## 2. Architecture & Data Flow

There is **no SQL or NoSQL database server**. Public Google Sheets act as the CMS; this engine fetches CSV exports, enforces validation/filtering rules from [config/sheets.yaml](config/sheets.yaml), optimizes Google Drive images to `.webp`, and writes static JSON files consumed over HTTPS.

```mermaid
flowchart LR
    Sheets["Public Google Sheets\n(CSV Exports)"] --> Sync["scripts/sync.js\n(HTML Guard, Filtering, Auto-ID, Filters)"]
    Drive["Google Drive / Image URLs"] --> Img["scripts/downloadImages.js\n(Sharp WebP q=80 + Clean Fallback)"]

    Pub["public/\n*.json + /api/{sheet}/*.json + llms.txt"]
    PubAssets["public/assets/{sheet}/*.webp"]
    Sync --> Pub
    Img --> PubAssets
    Sync --> Data["data/\n*_hash.json, sync_history.json, backups/"]

    Pub --> Vercel["Vercel Static CDN\n(rink-git-cron.vercel.app)"]
    PubAssets --> Vercel
    Pub --> Express["Express Server (server.js)\nDocker / PM2 (:3000 / 127.0.0.1:8300)"]
    PubAssets --> Express
```

---

## 3. Active Datasets & Endpoints

Configured declaratively in [config/sheets.yaml](config/sheets.yaml):

| Dataset Key | JSON Endpoint | Filter Taxonomy Endpoint | Source Tabs / Merging | Active Guardrails |
|---|---|---|---|---|
| `instrument` | `/instrument.json` | `/api/instrument/filters.json` | `Main Data` + merged `Intake Form Responses` (`inst_form_200001+`), `Instituitiion list`, `Subsidized` | Excludes `tag`, `test`, `warnings`, `warnings_gemini` on `Main Data`; fallback auto-ID `inst_102000+`; `join` taxonomy on `correct_provider_key` |
| `services` | `/services.json` | `/api/services/filters.json` | `main_services` (`hierarchical_rows: true`) | Excludes `added_time`, `ip_address`, `ksum_uid`; strict `includeRowsWhere: approved in [Approved, Yes]`; auto-ID `service_100001+` |
| `rink_tech` | `/rink_tech.json` | — | `technologies`, `institutions` | Shared backend endpoint for the RINK Technology Transfer dataset |
| `RINK_instrumentation_portal_form` | `/rink_instrumentation_portal_form.json` | — | `Sheet1` (`onlyIncludeMapped: true`) | Mapped intake form export; auto-ID `form_inst_200001+` |

Every sync also updates the static root overview at `/index.html`, `/API_DIRECTORY.md`, and `/LLM_REPORT.md`.

---

## 4. Pipeline Capabilities & Built-In Fail-Safes

* **Atomic JSON Swaps ([scripts/FailSafeStore.js](scripts/FailSafeStore.js)):** Writes to `*.json.tmp`, copies the prior live file to `*.json.bak`, and atomically renames over live JSON. [scripts/sync.js](scripts/sync.js) also retains the last 3 timestamped snapshots per dataset in `data/backups/`.
* **Restricted-Sheet HTML Guard (`fetchSheetCsv` in [scripts/sync.js](scripts/sync.js)):** If a Google Sheet accidentally turns Private, Google responds with HTTP `200` and an HTML sign-in page. `fetchSheetCsv` detects `text/html` / `<!DOCTYPE html>` (`ERR_HTML_RESPONSE`), retries transient timeouts/network failures (`2` attempts, `25s` timeout), and aborts cleanly so existing live JSON stays untouched.
* **Publishing Allowlists & Exclusions ([config/sheets.yaml](config/sheets.yaml)):** Supports `excludeColumns`, `excludeRowsWhere`, `includeRowsWhere`, `splitColumns`, `hierarchical_rows`, `columnMapping`, and conditional `autoGenerateId`.
* **Incremental MD5 Caching:** Caches per-tab sheet + YAML configuration MD5 hashes under `data/*_hash.json` to skip unchanged tabs.
* **WebP Image Pipeline ([scripts/downloadImages.js](scripts/downloadImages.js)):** Restricts processing to declared `imageColumns`, converts images via `sharp` (`webp`, quality `80`) into `public/assets/{sheet}/`, sanitizes dead/private (`404`/HTML) links back to `""` in JSON, and garbage-collects orphaned assets and `/api/{sheet}/{id}.json` chunks.
* **AI & Local MCP Endpoints:** Generates condensed `/api/{sheet}/llms.txt` indexes and per-record `/api/{sheet}/{id}.json` chunks, plus a local stdio MCP server ([scripts/mcp-server.js](scripts/mcp-server.js)) exposing `search_<dataset>` tools.
* **Hardened Express Server ([server.js](server.js)):** Serves `./public` with `helmet`, `compression`, `morgan`, `GET /health`, and a strict dynamic CORS whitelist (`localhost:3000`, `rink-inst.vercel.app`, `rink-ui.vercel.app`, `startupmission.in`, and `*.startupmission.in`).

---

## 5. Automation & Hosting

* **Cloud (Active Production — GitHub Actions + Vercel):** [.github/workflows/cron-sync.yml](.github/workflows/cron-sync.yml) runs on Node `24` daily at `00:00 UTC` (`05:30 AM IST`) and supports manual `workflow_dispatch` triggers. It runs `sync.js` and `downloadImages.js`, unstages `data/backups/` and `*.bak` files via `git restore`, rebases/pushes changes to `main`, and Vercel serves `public/` statically.
* **Self-Hosted Docker ([docker-compose.yml](docker-compose.yml)):** Runs non-root `web` (`rink-sync-web`, `127.0.0.1:8300 -> 3000`) and `cron-worker` (`rink-sync-cron`, `crond` at `00:00` `Asia/Kolkata` configured in [config/crontab](config/crontab), logging to `/var/log/cron.log`) sharing persistent `rink-public-data` and `rink-internal-data` named volumes.
  * **Important:** [.dockerignore](.dockerignore) excludes `public/` and `data/`, and `docker-compose.yml` requires `.env` (`touch .env`). On first Docker boot, run a manual initial sync inside `rink-sync-cron`. See [HOSTING.md](HOSTING.md) for step-by-step instructions.

---

## 6. Local Quick Start & Scripts

**Requirements:** Node.js `>= 18` (`node:18-alpine` in Docker, `24` in GitHub Actions). No API keys or `.env` secrets are required to run sync locally.

```bash
# Install dependencies
npm install

# 1. Sync configured Google Sheets to public/*.json & AI chunks
npm run sync

# 2. Download, convert to WebP, and sanitize image links
npm run download-images

# 3. Start local Express static & health server (default port 3000)
npm start
```

| NPM Script | Underlying Command | Purpose |
|---|---|---|
| `npm run sync` | `node scripts/sync.js` | Fetch CSVs, validate/transform data, update filters, AI chunks, backups & reports |
| `npm run download-images` | `node scripts/downloadImages.js` | Optimize `imageColumns` assets to `.webp` and clear dead URLs cleanly |
| `npm start` | `node server.js` | Serve `./public` on `PORT \|\| 3000` with CORS, Helmet, Compression, and `/health` |

---

## 7. Repository Structure

```text
rink-git-cron/
├── .github/workflows/cron-sync.yml   # Nightly 00:00 UTC + manual workflow_dispatch sync
├── config/
│   ├── sheets.yaml                   # Declarative sheet IDs, filters, exclusions & auto-ID rules
│   └── crontab                       # Midnight IST cron schedule for Docker worker
├── data/
│   ├── *_hash.json                   # Incremental sync hashes per tab
│   ├── *_sync_history.json           # Recent run logs (gitignored local log outputs)
│   └── backups/                      # Rolling last 3 timestamped JSON snapshots per sheet
├── public/                           # Live static API endpoints, AI chunks & optimized assets
│   ├── assets/{sheet}/*.webp         # Optimized WebP images
│   ├── api/{sheet}/{id}.json         # Zero-token individual record chunks & filters.json
│   ├── *.json / *.json.bak           # Live JSON endpoints + single-step rollback backups
│   ├── API_DIRECTORY.md              # Auto-generated endpoint analytics report
│   ├── LLM_REPORT.md                 # Auto-generated LLM endpoint overview
│   └── index.html                    # Static CDN directory landing page
├── scripts/
│   ├── sync.js                       # Core ETL, HTML guard, filter builder & reporter
│   ├── downloadImages.js             # Sharp WebP converter, manifest cache & sanitizer
│   ├── FailSafeStore.js              # Atomic tmp -> bak -> rename file writer
│   └── mcp-server.js                 # Local stdio Model Context Protocol server
├── server.js                         # Production Express static & CORS server
├── Dockerfile / Dockerfile.cron      # Non-root Alpine containers (Node 18 + dcron/tzdata)
├── docker-compose.yml                # Self-hosted web + cron-worker volume orchestration
├── HOSTING.md                        # Cloud & self-hosted SRE operations runbook
├── HANDOVER_NOTES.md                 # Handover checklist & system inventory
├── minimal_sop_ksum.md               # Non-technical data team & proofreading SOP
└── SHEETS_CONFIG_GUIDE.md            # sheets.yaml schema documentation
```

---

## 8. Configuration & License

All environment behavior outside [config/sheets.yaml](config/sheets.yaml) is optional:

* `PORT` (`server.js`): HTTP listen port (defaults to `3000`).

Licensed under the [MIT License](LICENSE) (`Copyright (c) 2026 Govind S R`). Developed for **Research Innovation Network Kerala (RINK)**, **Kerala Startup Mission (KSUM)**.
