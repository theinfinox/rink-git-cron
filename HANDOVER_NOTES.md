# RINK Portal — Engineering & Operations Handover Notes
**Scope:** Shared Backend Sync & CDN (`rink-git-cron`) + Instruments & Services Frontend (`rink-instruments`)  
*(Note: The sibling Technology Transfer frontend repo is maintained separately by its assigned developer; however, `rink-git-cron` continues serving `rink_tech.json` and `/assets/rink_tech/` as the shared backend.)*

---

## 1. System Architecture & Data Flow

```mermaid
flowchart LR
    subgraph Sources["Google Sheets CMS"]
        S1["Instruments Master\n(1DMW9Dfa...)"]
        S2["Intake Form Sheet\n(1yECxIL...)"]
        S3["Services Sheet\n(1E9Pk8Zv...)"]
        S4["RINK Tech Sheet\n(1HXlzT50...)"]
    end

    subgraph Backend["rink-git-cron (Branch: main)"]
        Cron["GitHub Actions\n(00:00 UTC / 5:30 AM IST)"] --> Sync["scripts/sync.js\n+ downloadImages.js"]
        Sync --> CDN["Vercel Static API & WebP Assets\n(rink-git-cron.vercel.app)"]
    end

    subgraph Frontend["rink-instruments (Branch: master)"]
        SSG["Next.js 16 (ISR 60s)\ninstruments.startupmission.in"]
        Admin["Visual Config Studio\n/yaml-builder & /yaml-builder/docs"]
    end

    S1 & S2 & S3 & S4 --> Cron
    CDN -- "instrument.json / services.json / filters.json" --> SSG
    S4 -. "Shared Backend: rink_tech.json" .-> Sibling["Sibling Tech Portal"]
```

---

## 2. Active Production Inventory

### A. Repositories
1. **Backend & Image CDN (`rink-git-cron`):** https://github.com/theinfinox/rink-git-cron (`main`)
   - Config: `config/sheets.yaml`
   - Pipeline: `scripts/sync.js`, `scripts/downloadImages.js`, `scripts/FailSafeStore.js`
   - Cron schedule: `.github/workflows/cron-sync.yml` (`0 0 * * *` UTC + manual `workflow_dispatch`)
   - Live Directory: https://rink-git-cron.vercel.app/
2. **Frontend Portal (`rink-instruments`):** https://github.com/theinfinox/rink-instruments (`master`)
   - Production Host: https://instruments.startupmission.in *(Staging: `https://rink-inst.vercel.app`)*
   - Admin Tool: `/yaml-builder` and `/yaml-builder/docs`

### B. Configured Google Sheets (`config/sheets.yaml`)
| Dataset Key | Spreadsheet ID | Active Tabs & GIDs | Consumers |
|---|---|---|---|
| `instrument` | `1DMW9DfaLEMvNoL29Yvj7HR4e1SIGpn_QXvEhPdI4U8k` | `Main Data` (`5695880`), `Instituitiion list` (`1583764603`), `Subsidized` (`641457189`) | `rink-instruments` |
| *(Merge into `instrument`)* | `1yECxIL-BGmUiIIfLFeZWVT1Ot_qxaeE4clITiIugHE8` | `Sheet1` (`0`) → auto-merged as `inst_form_200001+` | `rink-instruments` |
| `services` | `1E9Pk8ZvWxlVju4H-rJ9KtbrbWKwuSZnreDhuezXbnoE` | `main_services` (`0`) | `rink-instruments` |
| `rink_tech` *(Shared)* | `1HXlzT504-AhqzfU6Nm3bktAspIjaQm2l1z45qROZrFc` | `technologies` (`0`), `institutions` (`1979443544`) | Sibling Tech Transfer Portal |

### C. Drive Folder & Static Asset Locations
- **Subsidized Rates Drive Folder:** https://drive.google.com/drive/folders/1YwKnovndm_3RioRpqURcs7lVgAEh9VOK *(individual PDFs linked via `Subsidized` tab)*
- **CDN Optimized Assets (`rink-git-cron/public/assets/`):**
  - `instrument/` (`290` WebP), `services/` (`23` WebP), `rink_tech/` (`43` WebP / `41` active refs), `.image_manifest.json`
- **Frontend Static Branding (`rink-instruments/public/images/`):**
  - `institutions/` (`28` logos), `districts/` (`14`), `sectors/` (`12`), plus `rink_logo.png`

---

## 3. Production Hardening Completed Before Handover

### Backend (`rink-git-cron`)
- **Restricted-Sheet HTML Guard (`scripts/sync.js`):** Detects `text/html` or `<!DOCTYPE html>` responses on HTTP `200 OK` CSV exports (`ERR_HTML_RESPONSE`) across primary and merge sources—aborts cleanly without overwriting live JSON or corrupting hash caches.
- **Services Allowlist (`includeRowsWhere`):** Enforces `approved` in `['Approved', 'Yes']` in `config/sheets.yaml`, blocking accidental publication of `Pending`, `Draft`, or `Hold` rows.
- **`Main Data` Fallback Auto-ID (`inst_102000+`):** Prevents volatile MD5 row-hash IDs if a junior leaves `id` blank; existing `inst_100XXX` / `inst_form_200XXX` IDs are untouched.
- **Dual-Key `imageColumns` & Sanitization (`sync.js` + `downloadImages.js`):** Prevents non-image URLs (brochures, websites) from being rewritten as images, and resets broken/private Drive links to `""` atomically via `FailSafeStore` (zero 404 console errors).
- **CORS Update (`server.js`):** Whitelists `https://rink-inst.vercel.app` alongside `https://instruments.startupmission.in`.
- **`tag` Kept Excluded:** `Main Data` keeps `tag` inside `excludeColumns` as requested.
- **Security & Docs:** Untracked sample workflow CSV via `.gitignore` and replaced `HOSTING.md` with the verified fail-safe cloud & self-hosted SRE operations guide.

### Frontend (`rink-instruments`)
- **4-Step Graceful Booking CTA (`src/app/instruments/[id]/page.tsx`):** Removed dead `'https://docs.google.com/forms/'` placeholder; cascades cleanly: `website_booking_link` → `website_booking_link_fallback` / institution website → `mailto:` → `tel:` → hidden cleanly.
- **Services Media & Logo Parity (`services/[id]`):** Separated startup `logo` from offering `thumbnail`, wired startup logos into "Browse by Startups", and added `ServiceDetailMedia` + `ClientStartupLogo` with `<SectorIllustration>` fallback.
- **Parallel Build Coalescing & Retry (`src/lib/dataFetcher.ts`):** Added 3-attempt retry + in-worker deduplication cache (`300s` during SSG build, `30s` at runtime) wired into `/api/revalidate` (`clearDataFetcherCache()`), cutting `npm run build` down to ~7–13s with zero `ConnectTimeoutError` across all 963 static pages.
- **Search API TTL & Endpoint Hardening:** Added 5-minute TTL in `src/app/api/instruments/search/route.ts`, removed the HTTP 401 secret hint in `src/app/api/revalidate/route.ts`, validated `spreadsheetId`/`gid` in `src/app/api/sheet-metadata/route.ts`, and escaped `<` in JSON-LD script tags via `serializeJsonLd`.

---

## 4. Lead Handover Action Checklist

### A. Accounts, Ownership & Environment Variables
1. **GitHub & Cron Ownership:** Transfer/fork `theinfinox/rink-git-cron` and `theinfinox/rink-instruments` into the KSUM organization (verify `.github/workflows/cron-sync.yml` has `contents: write` permission enabled).
2. **Vercel Projects & Environment Variables (`rink-instruments`):**
   - `NEXT_PUBLIC_CDN_BASE_URL` → `https://rink-git-cron.vercel.app` (or new KSUM cron deployment URL)
   - `REVALIDATE_SECRET` → set a custom secret (used by `GET /api/revalidate?secret=<token>`)
   - Update `frontendBaseUrl` in `rink-git-cron/config/sheets.yaml` to `https://instruments.startupmission.in` when ready for production canonical LLM links.
3. **SOP Missing External URLs:** Ask the Google/Zoho form & Drive owner to paste these 3 links into the top table of `minimal_sop_ksum.md`:
   - Public Instruments Intake Form submission URL (`1yECxIL...` source)
   - Public Startup Services Listing Form URL (`1E9Pk8Zv...` source)
   - Raw uploaded media parent Google Drive folder(s)
4. **Google Sheets Guardrails:** Add Google Sheets **Data → Data validation → Dropdown** on `main_services.approved` (`Approved, Pending, No`) and both `district` / `standardized_district` columns (14 Kerala districts).
5. **If Adding Service Equipment Photos Later:** Add the new column name (e.g. `image_link`) under `services` → `imageColumns` in `config/sheets.yaml` (can be done visually via `/yaml-builder`).

### B. Safe to Ignore / Archive (Optional Housekeeping)
*(Verify nothing deploys from old aliases before deleting.)*
- Local duplicate clone (`rink-inst/rink-instruments`) — stale duplicate clone from Sept 2026
- `theinfinox/rink-frontend` (`rink-ui.vercel.app`) — superseded pre-overhaul frontend repo
- Standalone `RINK_instrumentation_portal_form` section in `sheets.yaml` (lines 171–208) + `public/assets/rink_instrumentation_portal_form/` (`24` files) — redundant if nothing outside `rink-instruments` reads `/rink_instrumentation_portal_form.json` directly (since `mergeSources` already merges it into `instrument.json`)
- Legacy `Master Directory` leftovers: `rink-git-cron/public/assets/master_directory/` (`243` files), `master_*` files in `rink-git-cron/data/backups/`, and `mou` tab (`gid=1204232309`) in the Master Sheet
- `rink-instruments/public/images/districts/old_district/` (`42` unused archive files)
- Local CSV/XLSX proofreading archive folders (`rink-proofreading`, `rink-report`)
