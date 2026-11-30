# RINK Portal — Fail-Safe Server Hosting & SRE Operations Guide
**Audience:** Junior DevOps / SRE / Systems Operations Engineers  
**Scope:** Shared Backend Sync & CDN (`rink-git-cron`, branch `main`) + Frontend Portal ([theinfinox/rink-instruments](https://github.com/theinfinox/rink-instruments), branch `master`)

---

## 1. Architecture & Traffic Topology

The RINK stack has **zero SQL/NoSQL database servers**. The backend compiles Google Sheets into static `.json` + `.webp` files on disk/volume, and the Next.js server reads those endpoints over HTTPS with ISR caching (`60s`).

```mermaid
flowchart LR
    Users["Public Users & Researchers"] --> Proxy["Nginx / Cloudflare TLS\n(Ports 80 / 443)"]

    Proxy -- "instruments.startupmission.in" --> FE["Frontend Container\nrink-tech-prod\n127.0.0.1:8302 -> :3000"]
    Proxy -- "cdn / api domain" --> BE["Backend Web Container\nrink-sync-web\n127.0.0.1:8300 -> :3000"]

    FE -- "JSON + /assets/*.webp" --> BE
    BE --- VolPub["Volume: rink-public-data\n(/app/public)"]
    Cron["Cron Worker Container\nrink-sync-cron\n(crond 00:00 IST)"] --- VolPub
    Cron --- VolData["Volume: rink-internal-data\n(/app/data)"]
    Sheets["Google Sheets + Drive\n(Public CSV & Media)"] --> Cron
```

### Choose Your Hosting Option

| Topology | Best For | Pros | Watch-Outs |
|---|---|---|---|
| **Option A: Vercel + GitHub Actions** *(Current Setup)* | Minimal ops effort, zero server patching | Free global CDN, zero disk management, HTTPS built-in | GitHub Actions ([cron-sync.yml](.github/workflows/cron-sync.yml)) runs daily at `00:00 UTC` (`05:30 IST`) or manual `workflow_dispatch`; pushes JSON/assets to `main` and Vercel auto-redeploys |
| **Option B: Linux VPS + Docker Compose** *(Recommended Self-Hosted)* | Hosting on KSUM/govt VPS, AWS EC2, DigitalOcean | Non-root containers, persistent named volumes, loopback port isolation (`127.0.0.1`) | Requires initial manual sync on empty volume + Nginx SSL setup |
| **Option C: Linux VPS + PM2 + System Cron** | Simple single-VM bare metal without Docker | Easy log inspection (`pm2 logs`), direct disk access | Needs `flock` lock to prevent overlapping cron syncs; manual Node upgrades |

---

## 2. CRITICAL Pre-Flight Gotchas (Read Before Running Anything!)

These 5 traps were verified directly in the repository Dockerfiles and configs—read them so you never hit them in production:

> [!CAUTION]
> **Gotcha 1: `.dockerignore` Starts Docker Volumes Completely EMPTY**  
> [.dockerignore](.dockerignore#L2-L3) ignores `public/` and `data/`. On a fresh Docker deployment, `/app/public/instrument.json` **does NOT exist** until midnight (`0 0 * * *`) unless you manually run the initial sync right after `docker compose up`!

> [!WARNING]
> **Gotcha 2: `.env` File Must Exist Before Starting Backend Compose**  
> [docker-compose.yml](docker-compose.yml#L15-L16) sets `env_file: .env` on both `web` and `cron-worker`. If `.env` does not exist, Docker Compose aborts immediately. Run `touch .env` first!

> [!IMPORTANT]
> **Gotcha 3: `NEXT_PUBLIC_CDN_BASE_URL` Is Baked at Frontend BUILD Time**  
> Next.js embeds `NEXT_PUBLIC_*` variables during `RUN npm run build` inside [rink-instruments/Dockerfile](https://github.com/theinfinox/rink-instruments/blob/master/Dockerfile#L21), **not** when the container starts. Always create `.env.production` (or pass `--build-arg`) **before** building the frontend container, and make sure the backend CDN URL is already online!

> [!NOTE]
> **Gotcha 4: Backend `crontab` Runs Daily at Midnight IST & Logs to `/var/log/cron.log`**  
> [config/crontab](config/crontab#L1) runs `0 0 * * *` (`TZ=Asia/Kolkata` in [Dockerfile.cron](Dockerfile.cron#L5)), writing script stdout/stderr to `/var/log/cron.log` inside `rink-sync-cron` (`docker logs` only shows `crond` daemon start notices). [server.js](server.js) is an Express static/health server with **no** boot sync or internal cron loop.

> [!NOTE]
> **Gotcha 5: Custom Domain Needs CORS + Image Allowlist + Note Frontend Container Name**  
> Currently [server.js](server.js#L33-L52) allows `localhost:3000`, `rink-inst.vercel.app`, `rink-ui.vercel.app`, `startupmission.in`, and `*.startupmission.in`. If you host on another domain (e.g., `staging.example.org`), add it to `allowedOrigins` in `server.js` and `images.remotePatterns` in [next.config.mjs](https://github.com/theinfinox/rink-instruments/blob/master/next.config.mjs#L56-L122). Note also that [rink-instruments/docker-compose.yml](https://github.com/theinfinox/rink-instruments/blob/master/docker-compose.yml#L4-L7) names the Instruments frontend container `rink-tech-prod` (legacy name from template—do not confuse with the separate `RINK-TECH` portal).

---

## 3. Option A: Current Cloud Setup (Vercel + GitHub Actions)

This is the **active zero-server topology** used today. No Linux VPS, Nginx, or Docker daemon is needed—GitHub Actions compiles Sheets to static files on `main`, and Vercel serves both repos over global HTTPS.

```mermaid
flowchart LR
    Sheets["Google Sheets + Drive\n(Public CSV & Media)"] --> GHA["GitHub Actions\n(cron-sync.yml\n00:00 UTC / Manual)"]
    GHA -- "Commit public/ + data/\n(excludes data/backups & *.bak)" --> RepoBE["GitHub: rink-git-cron\n(branch: main)"]
    RepoBE -- "Auto-Deploy Static public/" --> VercelBE["Vercel Backend CDN\nrink-git-cron.vercel.app"]
    VercelBE -- "JSON + /assets/*.webp\n(60s ISR / 30s Runtime TTL)" --> VercelFE["Vercel Frontend SSR/ISR\nrink-inst.vercel.app"]
    Users["Public Users"] --> VercelFE
```

### Step 1: GitHub Actions Sync Pipeline (`rink-git-cron`)
Configured in [.github/workflows/cron-sync.yml](.github/workflows/cron-sync.yml):
- **Schedule:** Runs automatically daily at `00:00 UTC` (`05:30 AM IST`) via `cron: '0 0 * * *'`, plus **Run workflow** (`workflow_dispatch`) for on-demand runs.
- **No GitHub Secrets Required:** Public spreadsheet IDs live inside [config/sheets.yaml](config/sheets.yaml).
- **Mandatory Repo Setting (Fail-Safe Check):** In GitHub **Settings → Actions → General → Workflow permissions**, keep **Read and write permissions** enabled (required so `permissions: contents: write` can push updated JSONs/images back to `main`).

> [!IMPORTANT]
> **Git Workflow Rule for Developers & Ops on `rink-git-cron`:**  
> Because GitHub Actions commits automated sync updates directly to `main`, **always run `git pull --rebase origin main`** before pushing manual changes to [config/sheets.yaml](config/sheets.yaml) or scripts.

### Step 2: Backend Vercel Project (`rink-git-cron`)
1. Import `https://github.com/theinfinox/rink-git-cron.git` (branch `main`) into Vercel.
2. Under **Project Settings → Build & Development Settings**:
   - **Framework Preset:** `Other`
   - **Output Directory:** `public`
   - **Build Command:** Override to blank / skip (e.g., `true`)—`cron-sync.yml` already commits generated JSON and `.webp` files into `public/`, so Vercel deploys static assets in seconds without re-hitting Google Sheets on deploy. *(Note: Vercel static hosting bypasses [server.js](server.js).)*
3. **Environment Variables:** None required.
4. **Resulting Live Endpoints:** `https://rink-git-cron.vercel.app/instrument.json`, `https://rink-git-cron.vercel.app/services.json`, and `https://rink-git-cron.vercel.app/assets/...`.

> [!NOTE]
> **If the Backend Vercel URL Changes or Client-Side Cross-Origin Fetch Is Needed:**  
> Next.js server rendering/ISR fetches JSON server-to-server without browser CORS, whereas client store fallback [useStore.ts](https://github.com/theinfinox/rink-instruments/blob/master/src/store/useStore.ts#L102) fetches `${CDN_HOST}/instrument.json` directly from the browser. If hosting a custom static CDN origin without `server.js`, ensure CORS response headers are configured (or self-host via Option B where [server.js](server.js) sets strict CORS automatically).

### Step 3: Frontend Vercel Project (`rink-instruments`)
1. Import `https://github.com/theinfinox/rink-instruments.git` (branch `master`) into Vercel.
2. **Framework Preset:** `Next.js` (default install/build commands).
3. Under **Project Settings → Environment Variables** (Production & Preview):
   - `NEXT_PUBLIC_CDN_BASE_URL` = `https://rink-git-cron.vercel.app` *(defaults to `https://rink-git-cron.vercel.app` in [utils.ts](https://github.com/theinfinox/rink-instruments/blob/master/src/lib/utils.ts#L8) if omitted; **requires a Vercel Redeploy** whenever changed)*.
   - `REVALIDATE_SECRET` = `REPLACE_WITH_STRONG_RANDOM_SECRET` *(used by `/api/revalidate`; defaults to `'rink-refresh-2024'` in [route.ts](https://github.com/theinfinox/rink-instruments/blob/master/src/app/api/revalidate/route.ts#L20) if unset—set a custom secret in Production)*.
4. Assign your custom domain (e.g., `instruments.startupmission.in` or `rink-inst.vercel.app`) under **Project Settings → Domains**, and keep `frontendBaseUrl` in [config/sheets.yaml](config/sheets.yaml#L1) aligned with your production domain.

### Step 4: Option A Day-2 Operations & Instant Recovery
- **Force an Immediate Sheet Sync (Without Waiting for `05:30 AM IST`):**
  1. Go to GitHub **Actions → Nightly RINK Data Sync → Run workflow** (`main`).
  2. Wait ~1–2 minutes until green, then allow Vercel ~30s to deploy backend `public/`.
  3. Immediately flush frontend cache:
     ```bash
     curl -sf "https://rink-inst.vercel.app/api/revalidate?secret=YOUR_REVALIDATE_SECRET"
     ```
     *(Listing routes refresh at once; detail pages refresh within `60s` ISR via [layout.tsx](https://github.com/theinfinox/rink-instruments/blob/master/src/app/layout.tsx#L53).)*
- **If a Sync Workflow Fails:** Open the red workflow run in GitHub Actions:
  - `ERR_HTML_RESPONSE`: Someone set a Google Sheet to Restricted/Private → restore **Anyone with the link can view** and re-run the workflow. Live Vercel production data stays untouched.
  - `git push` rejected (`403` / non-fast-forward): verify `Workflow permissions` allow Read and write, or re-run the workflow (`cron-sync.yml` automatically rebases onto `main`).
- **Instant Rollback (Zero SSH Needed):**
  - Open Vercel **Deployments** for either `rink-git-cron` or `rink-instruments`, pick the last healthy deployment, and click **`...` → Instant Rollback** (also revert bad commits in GitHub if rolling back `main`/`master` permanently).

---

## 4. Option B: Self-Hosted Server Setup (Docker Compose + Nginx + SSL)

### Prerequisites on Linux Server (Ubuntu 22.04 / 24.04 LTS)
- **Specs:** 2 vCPU, 2–4 GB RAM (Next.js build needs ~2 GB RAM/swap), >= 15 GB disk.
- **Firewall (`ufw`):** Allow ONLY SSH (`22`), HTTP (`80`), HTTPS (`443`). Never expose ports `8300`, `8302`, or `3000` publicly—both `docker-compose.yml` files already bind strictly to `127.0.0.1`!

```bash
# 1. Verify firewall
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

### Step 1: Deploy Backend (`rink-git-cron`) First
```bash
sudo mkdir -p /opt/rink && sudo chown $USER:$USER /opt/rink
cd /opt/rink
git clone https://github.com/theinfinox/rink-git-cron.git
cd rink-git-cron

# Mandatory: Docker Compose requires .env to exist
touch .env

# Build & boot web (127.0.0.1:8300 -> 3000) + cron-worker
docker compose up -d --build

# Mandatory Bootstrap: Populate empty named volume immediately!
docker exec -u appuser rink-sync-cron sh -c "cd /app && npm run sync && npm run download-images"
```

**Verify Backend Health & Data:**
```bash
curl -sf http://127.0.0.1:8300/health
# Expected: {"status":"ok","timestamp":"..."}

curl -sf http://127.0.0.1:8300/instrument.json | head -c 200
curl -sf http://127.0.0.1:8300/services.json | head -c 200
```

### Step 2: Expose Backend & Frontend Over HTTPS (Nginx + Certbot)
Point your DNS A-records to the server IP first (e.g. `cdn.startupmission.in` and `instruments.startupmission.in`).

Create `/etc/nginx/sites-available/rink.conf`:

```nginx
# Backend Data & WebP Asset CDN -> 127.0.0.1:8300
server {
    listen 80;
    server_name cdn.startupmission.in;

    location /assets/ {
        proxy_pass http://127.0.0.1:8300;
        proxy_set_header Host $host;
        expires 7d;
        add_header Cache-Control "public, max-age=604800, immutable";
    }

    location / {
        proxy_pass http://127.0.0.1:8300;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# Frontend Next.js Portal -> 127.0.0.1:8302
server {
    listen 80;
    server_name instruments.startupmission.in;

    location /_next/static/ {
        proxy_pass http://127.0.0.1:8302;
        expires 365d;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    location / {
        proxy_pass http://127.0.0.1:8302;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable Nginx & issue SSL certificates **before** building the frontend container:
```bash
sudo ln -s /etc/nginx/sites-available/rink.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d cdn.startupmission.in -d instruments.startupmission.in
```

### Step 3: Build & Start Frontend (`rink-instruments`)
```bash
cd /opt/rink
git clone https://github.com/theinfinox/rink-instruments.git
cd rink-instruments

# 1. Set production env BEFORE docker build (NEXT_PUBLIC_* is baked into bundle)
cat << 'EOF' > .env.production
NEXT_PUBLIC_CDN_BASE_URL=https://cdn.startupmission.in
REVALIDATE_SECRET=REPLACE_WITH_STRONG_RANDOM_SECRET
EOF

# 2. Inject .env.production at runtime too (runner stage omits .env.production,
#    so without this, REVALIDATE_SECRET falls back to 'rink-refresh-2024')
cat << 'EOF' > docker-compose.override.yml
services:
  rink-tech:
    env_file:
      - .env.production
EOF

# 3. Build standalone Next.js container & run on 127.0.0.1:8302 -> 3000
docker compose up -d --build
```

**Verify Frontend Health:**
```bash
curl -I http://127.0.0.1:8302
# Should return HTTP/1.1 200 OK
```

---

## 5. Option C: Bare-Metal VPS Setup (PM2 + System Cron, No Docker)

Use this if the target server does not run Docker (requires **Node.js >= 20 LTS**, and ensures `ufw` blocks external access to `8300` and `8302` since Node binds all interfaces by default):

```bash
# 1. Backend API (Port 8300 to avoid colliding with Next.js) + Initial Sync
cd /opt/rink/rink-git-cron
npm ci --only=production
npm run sync && npm run download-images
PORT=8300 pm2 start server.js --name rink-sync-web

# 2. Frontend Build & Run (Next.js on Port 8302, matches Nginx config above)
cd /opt/rink/rink-instruments
cat << 'EOF' > .env.production
NEXT_PUBLIC_CDN_BASE_URL=https://cdn.startupmission.in
REVALIDATE_SECRET=REPLACE_WITH_STRONG_RANDOM_SECRET
EOF
npm ci
npm run build
PORT=8302 pm2 start npm --name rink-instruments -- start

# 3. Auto-start on VPS reboot
pm2 save
pm2 startup
```

### Fail-Safe System Crontab (`crontab -e`)
Always wrap cron syncs in `flock -n` so a slow network never triggers two overlapping `sync.js` processes, and ping `/api/revalidate` only after a clean exit:

```cron
0 0 * * * /usr/bin/flock -n /tmp/rink-sync.lock /bin/bash -c 'cd /opt/rink/rink-git-cron && npm run sync && npm run download-images >> /var/log/rink-cron.log 2>&1 && curl -sf "http://127.0.0.1:8302/api/revalidate?secret=REPLACE_WITH_STRONG_RANDOM_SECRET" > /dev/null'
```

---

## 6. Built-In Fail-Safes & Server Backup Strategy

### What Already Protects You Automatically
1. **Atomic File Swaps ([FailSafeStore.js](scripts/FailSafeStore.js) + [sync.js](scripts/sync.js)):** Writes `*.json.tmp` → copies current file to `*.json.bak` → atomically renames over live JSON. `sync.js` also retains the last 3 timestamped snapshots per sheet in `data/backups/`.
2. **Restricted Sheet Protection (`ERR_HTML_RESPONSE` in `sync.js`):** If someone accidentally makes a Google Sheet Private, Google sends an HTML sign-in page with HTTP 200. `sync.js` aborts that sheet cleanly and leaves yesterday's live JSON intact.
3. **Broken Image Sanitization ([downloadImages.js](scripts/downloadImages.js)):** Private/404 Google Drive links reset cleanly to `""` in JSON so Next.js renders vector artwork instead of broken `<img>` 404s.
4. **Frontend Retry & Coalescing (`dataFetcher.ts`):** Parallel builds and live renders retry `3x` automatically and reuse cached non-empty responses cleanly.

### SRE Server Backup Rule (Off-Box / Snapshot)
First check your actual Docker volume name (usually `rink-git-cron_rink-public-data` when cloned into `/opt/rink/rink-git-cron`):
```bash
docker volume ls | grep rink
```
Then add a daily backup of that volume in root's `crontab -e`:

```cron
30 1 * * * mkdir -p /opt/rink/backups && docker run --rm -v rink-git-cron_rink-public-data:/src:ro -v /opt/rink/backups:/backup alpine tar czf /backup/rink-public-$(date +\%F).tar.gz -C /src . && find /opt/rink/backups -type f -mtime +7 -delete
```

> [!CAUTION]
> **NEVER Run `docker compose down -v` or `docker volume prune` on the Backend!**  
> Adding `-v` permanently deletes `rink-public-data` (all downloaded WebP assets and JSONs) and `rink-internal-data` (sync history & caches). Always use `docker compose down` (without `-v`) or `docker compose up -d --build`.

---

## 7. SRE Incident Triage & Recovery Playbook (Self-Hosted & Cloud)

*(For Option A Vercel/GitHub Actions triage, see Section 3 Step 4 above; use the chart and commands below for self-hosted Option B/C and shared Google Sheet/Drive failures.)*

```mermaid
flowchart TD
    Alert["Incident Reported"] --> Type{"What is broken?"}

    Type -- "Site down or 502 Bad Gateway" --> CheckC["Run: docker ps & curl 127.0.0.1:8300/health"]
    Type -- "Edits in Google Sheets missing" --> CheckLog["Check Cron Sync Log:\ndocker exec rink-sync-cron tail -n 100 /var/log/cron.log"]
    Type -- "Images show illustrations instead of photos" --> DrivePerm["Check Drive Link Sharing:\nMust be Anyone with link (Viewer)"]
    Type -- "Bad code deploy broke UI or Sync" --> Rollback["Git Revert + Rebuild Container"]

    CheckLog --> HtmlErr{"ERR_HTML_RESPONSE\nin log?"}
    HtmlErr -- "Yes" --> FixPerm["Restore Google Sheet sharing to\nAnyone with the link can view"]
    HtmlErr -- "No" --> ManualSync["Force Manual Sync +\nHit /api/revalidate"]
```

### Rapid Recovery Commands

1. **Force an Immediate Data + Image Sync (Docker):**
   ```bash
   docker exec -u appuser rink-sync-cron sh -c "cd /app && npm run sync && npm run download-images"
   curl -sf "https://instruments.startupmission.in/api/revalidate?secret=YOUR_REVALIDATE_SECRET"
   ```
   *(Clears in-memory dataset cache + revalidates main listing routes immediately; individual `/instruments/[id]` detail pages refresh via `60s` ISR.)*
2. **Check Cron Logs & Sync History (Permissions or Schema Errors):**
   ```bash
   docker exec rink-sync-cron tail -n 100 /var/log/cron.log
   docker exec rink-sync-web cat /app/data/instrument_sync_history.json | head -n 40
   docker exec rink-sync-web cat /app/data/services_sync_history.json | head -n 40
   ```
3. **Instant Data Rollback After Corrupted Manual Sync:**
   Restore the previous `.bak` file inside `/app/public` without touching Git:
   ```bash
   docker exec -u appuser rink-sync-cron sh -c "cp /app/public/instrument.json.bak /app/public/instrument.json"
   curl -sf "https://instruments.startupmission.in/api/revalidate?secret=YOUR_REVALIDATE_SECRET"
   ```
4. **Instant Code Rollback (Safe Deployment Recovery):**
   ```bash
   cd /opt/rink/rink-instruments   # or rink-git-cron
   git log -n 5 --oneline
   git checkout <LAST_GOOD_COMMIT_SHA> -- .   # or git revert HEAD
   docker compose up -d --build
   ```
5. **Disk Usage & Log Health Check (Run Monthly):**
   ```bash
   df -h
   docker system df
   # Safe cleanup (NEVER use --volumes):
   docker image prune -f
   ```

---

## 8. Quick Health Verification Cheat Sheet (Copy-Paste Check)

### Option A (Current Cloud: Vercel + GitHub Actions)
| Check | Command | Expected Output |
|---|---|---|
| Backend JSON Live | `curl -sf -o /dev/null -w "%{http_code}\n" https://rink-git-cron.vercel.app/instrument.json` | `200` |
| Backend WebP Asset | `curl -sf -I https://rink-git-cron.vercel.app/assets/instrument/inst_100001_image_link.webp` | `HTTP/2 200` (`image/webp`) |
| Frontend SSR Live | `curl -sf -o /dev/null -w "%{http_code}\n" https://rink-inst.vercel.app` | `200` |
| Force ISR Refresh | `curl -sf "https://rink-inst.vercel.app/api/revalidate?secret=..."` | `{"success":true,...}` |

### Option B / C (Self-Hosted Linux Server Loopback Checks)
| Check | Command | Expected Output |
|---|---|---|
| Containers Running | `docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"` | `rink-sync-web`, `rink-sync-cron`, `rink-tech-prod` (`Up`) |
| Backend Health | `curl -sf http://127.0.0.1:8300/health` | `{"status":"ok",...}` |
| JSON Endpoints Live | `curl -sf -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8300/instrument.json` | `200` |
| Assets Serving | `curl -sf -I http://127.0.0.1:8300/assets/instrument/inst_100001_image_link.webp` | `HTTP/1.1 200 OK` (`image/webp`) |
| Frontend SSR Live | `curl -sf -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8302` | `200` |
| Force ISR Refresh | `curl -sf "http://127.0.0.1:8302/api/revalidate?secret=..."` | `{"success":true,...}` |
