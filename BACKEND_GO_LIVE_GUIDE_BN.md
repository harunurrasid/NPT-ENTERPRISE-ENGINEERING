# NPT Backend: জিরো থেকে Live Server + HTML Connection Guide

Version: backend 0.3.0 · Shell (Stream B template) 0.5.0 · Date: 2026-12-04

**Status (সৎভাবে):**

| Item | Status |
|---|---|
| Backend + local PostgreSQL 16-এ সব feature | PASS (113/113 automated tests) |
| Shell + Mother + real backend একসাথে (local) | PASS (27/27 browser E2E) |
| Production-mode start (local DB) | PASS |
| Real VPS / hosting-এ চালানো | NOT TESTED (hosting এখনো approve হয়নি) |
| Domain, HTTPS, nginx config | NOT TESTED |
| Neon database | BLOCKED (owner decision 2026-12-03: not approved) |

নিচের Part C (live server) আপনার written approval পাওয়ার পরেই করা হবে। Part B আপনি নিজের computer-এ এখনই চেষ্টা করতে পারেন।

---

## Part A: আগে Concept টা বুঝি

### A1. তিনটা অংশ

```
 ┌───────────────────────┐      HTTPS       ┌──────────────────────┐      SQL      ┌──────────────────┐
 │  FRONTEND (Browser)   │  ─────────────▶  │  BACKEND (Server)    │  ──────────▶  │  DATABASE        │
 │  Mother HTML + Shell  │  /api/v1/...     │  npt-backend (Node)  │               │  PostgreSQL 16   │
 │  যা user চোখে দেখে     │  ◀─────────────  │  নিয়ম, security, logic │  ◀──────────  │  সব data স্থায়ী   │
 └───────────────────────┘      JSON        └──────────────────────┘               └──────────────────┘
```

একটা restaurant-এর সাথে তুলনা করুন:

- **Frontend (আপনার HTML)** হলো dining hall আর menu card। Customer এখানে বসে, order দেয়, result দেখে।
- **Backend (npt-backend)** হলো kitchen আর manager। কে order দিতে পারবে, কোন company-র data কে দেখবে, plan-এর limit কত, সব এখানে check হয়।
- **Database (PostgreSQL)** হলো store room। সব project, customer, BOQ, quotation এখানে স্থায়ীভাবে থাকে।

### A2. এখন কী হচ্ছে, আর backend কী বদলাবে

এখন আপনার Mother HTML সব data রাখে **browser-এর localStorage**-এ। এর মানে:

- প্রতিটা computer/browser-এর data আলাদা। অফিসের PC-তে বানানো project বাসার laptop-এ দেখা যায় না।
- Browser cache clear করলে data হারিয়ে যেতে পারে।
- Multi-user, company আলাদা রাখা (multi-tenant), login, role, SaaS subscription, কিছুই আসলে enforce হয় না।

Backend যুক্ত হলে data থাকবে central server-এ। Login, MFA, role (RBAC), company isolation, plan limit, audit log, backup, সব server enforce করবে।

### A3. HTML-এর সাথে connect হবে কীভাবে (খুব গুরুত্বপূর্ণ)

**Mother HTML-এর ভেতরে কোনো code বদলাতে হবে না।** Mother read-only থাকবে।

Connection হবে **Stream B Shell** দিয়ে (`npt-workspace/stream-b-template/`):

```
 Browser:  https://app.yourdomain.com/
 ┌──────────────────────────────────────────────────────────┐
 │ Shell bar: Login · Company · Licence · Sync status       │  ← shell (index.html + src/)
 │ ┌──────────────────────────────────────────────────────┐ │
 │ │  Mother HTML (unchanged, iframe-এর ভেতরে)              │ │  ← NPT_V26_9_3_RC2.html
 │ └──────────────────────────────────────────────────────┘ │
 └──────────────────────────────────────────────────────────┘
        │ shell-এর api-client.js  →  /api/v1/...  (একই domain)
        ▼
   nginx  ── /api/v1/* ──▶  backend (127.0.0.1:8080)  ──▶  PostgreSQL (127.0.0.1:5432)
```

- Shell আগে Mother-এর SHA-256 check করে। Hash না মিললে connect করে না।
- Mother-এর পুরোনো cloud call (`/api/auth/*`, `/api/projects*`) shell-এর translator ধরে নতুন `/api/v1`-এ পাঠায়।
- Shell, Mother আর API **একই domain**-এ থাকবে (same origin)। তাই আলাদা API URL বা CORS setting লাগবে না। Shell config-এ শুধু `api.baseUrl = "/api/v1"`।
- Database password, secret key কখনো HTML-এ যাবে না। এগুলো শুধু server-এ থাকে।

---

## Part B: নিজের computer-এ চালিয়ে দেখা (Practice, কোনো approval লাগবে না)

Windows হলে **WSL2 + Ubuntu 24.04** install করুন (Microsoft Store থেকে "Ubuntu")। নিচের সব command Ubuntu terminal-এ চলবে।

### B1. Software install (একবারই)

```bash
# Node.js 22 (backend-এর জন্য Node ≥ 22.18 লাগবে)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v            # v22.18 বা তার বেশি হতে হবে

# PostgreSQL 16
sudo apt-get install -y postgresql-16 postgresql-client-16
sudo service postgresql start
```

### B2. Package extract ও check

```bash
mkdir -p ~/npt && cd ~/npt
# npt-backend-0.3.0.tar.gz আর .sha256 file এই folder-এ copy করুন
sha256sum -c npt-backend-0.3.0.tar.gz.sha256      # "OK" দেখাতে হবে
tar xzf npt-backend-0.3.0.tar.gz
cd npt-backend
npm ci                                            # dependencies install
```

### B3. Database বানানো (local, disposable)

```bash
sudo bash scripts/db-setup.sh npt_dev
# Output: "OK: npt_dev ready (owner=npt_owner, app=npt_app)"
```

এটা দুইটা role বানায়: `npt_owner` (table-এর মালিক, migration চালায়) আর `npt_app` (backend এটা দিয়ে connect করে, Row Level Security সবসময় চালু)। তারপর 8টা migration চালায়।

### B4. Secret আর settings

```bash
cp .env.example .env
node scripts/gen-secrets.ts        # MFA_ENCRYPTION_KEY, FILE_URL_SECRET, LICENSE_SIGNING_KEY... print করবে
nano .env                          # print হওয়া value গুলো .env-এ বসান
```

### B5. Backend চালু

```bash
node --env-file=.env src/server.ts
```

আরেকটা terminal-এ check:

```bash
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/ready
# {"status":"ready","checks":{"database":"ok","migrations":"ok"}} আসলে backend PASS
```

### B6. HTML (Shell + Mother) কে backend-এর সাথে connect করে দেখা

```bash
# workspace folder structure ঠিক রাখুন:
#   ~/npt/files/NPT_V26_9_3_RC2.html
#   ~/npt/files/npt-workspace/stream-b-template/...
cd ~/npt/files/npt-workspace/stream-b-template
node tests/verify-mother.mjs                        # Mother hash PASS হতে হবে
node mock/mock-server.mjs 8765 ~/npt/files http://127.0.0.1:8080
```

Backend-এর `.env`-এ `APP_PUBLIC_URL=http://127.0.0.1:8765` দিন (file upload link-এর জন্য), backend restart করুন।

Browser-এ খুলুন: `http://127.0.0.1:8765/npt-workspace/stream-b-template/index.html`

Shell bar থেকে Register → email verify → Login করুন। Local-এ email যায় না, mail `npt-backend/var/mail/` folder-এ file হিসেবে জমা হয়। সেখান থেকে verification link নিন।

এখানে `mock-server.mjs` শুধু local test-এর জন্য একটা ছোট web server, যেটা `/api/v1` আপনার backend-এ পাঠায়। Live server-এ এর কাজ করবে nginx।

---

## Part C: Live Server-এ চালানো (Owner approval-এর পরে)

এই অংশ **NOT TESTED**, কারণ এখনো কোনো hosting approve হয়নি। Approval দিলে আমি প্রতিটা ধাপ real server-এ test করে evidence দেবো।

### C1. যা কিনতে/ঠিক করতে হবে

| জিনিস | Recommendation | কেন |
|---|---|---|
| VPS server | Ubuntu 24.04, 2 vCPU, 4 GB RAM, 80 GB SSD (DigitalOcean / Hetzner / Vultr / AWS Lightsail, Singapore region) | Bangladesh থেকে কম latency; একই server-এ PostgreSQL রাখলে Neon লাগবে না |
| Domain | যেমন `app.northernpowertech.com` | HTTPS আর professional URL |
| DNS | Domain-এর A record → VPS-এর IP | |
| Email provider | পরে (SMTP/API) | Verification ও invitation mail-এর জন্য। এখন BLOCKED |

### C2. Server setup (সংক্ষেপে)

```bash
# 1. Software
sudo apt-get update && sudo apt-get install -y nginx postgresql-16 certbot python3-certbot-nginx
# Node 22: B1-এর মতো

# 2. আলাদা Linux user, code রাখার জায়গা
sudo useradd -r -m -d /srv/npt npt
sudo -u npt tar xzf npt-backend-0.3.0.tar.gz -C /srv/npt
cd /srv/npt/npt-backend && sudo -u npt npm ci --omit=dev

# 3. Database: শক্ত password দিয়ে
sudo NPT_OWNER_PW='<strong-1>' NPT_APP_PW='<strong-2>' bash scripts/db-setup.sh npt_prod
#    (db-setup.sh আগের database DROP করে। প্রথমবারের পর আর কখনো চালাবেন না।
#     পরের version-এ শুধু: OWNER_DATABASE_URL=... node scripts/migrate.ts up)

# 4. Production settings: /srv/npt/npt-backend/.env (chmod 600)
NODE_ENV=production
HOST=127.0.0.1
PORT=8080
APP_DATABASE_URL=postgres://npt_app:<strong-2>@127.0.0.1:5432/npt_prod
APP_PUBLIC_URL=https://app.yourdomain.com
TRUST_PROXY=true
STORAGE_DIR=/srv/npt/data/storage
MAIL_DIR=/srv/npt/data/mail
# + gen-secrets.ts থেকে MFA_ENCRYPTION_KEY, FILE_URL_SECRET, LICENSE_SIGNING_KEY
```

### C3. Backend কে service বানানো (server restart হলেও নিজে চালু হবে)

`/etc/systemd/system/npt-backend.service`:

```ini
[Unit]
Description=NPT Backend API
After=network.target postgresql.service

[Service]
User=npt
WorkingDirectory=/srv/npt/npt-backend
ExecStart=/usr/bin/node --env-file=.env src/server.ts
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now npt-backend
curl http://127.0.0.1:8080/ready
```

Mail worker-এর জন্য একই রকম আরেকটা service: `ExecStart=/usr/bin/node --env-file=.env scripts/mail-worker.ts`।

### C4. Frontend file রাখা

```
/srv/npt/shell/   ← stream-b-template-এর index.html, src/, config/
/srv/npt/mother/NPT_V26_9_3_RC2.html   ← Mother, byte-for-byte একই (sha256sum দিয়ে check)
```

`/srv/npt/shell/config/npt-shell.config.json`-এ:
- `mother.path` = `/mother/NPT_V26_9_3_RC2.html`
- `api.baseUrl` = `/api/v1` (যেমন আছে)
- `features.pushToBackend` = `false` (আপনার approval ছাড়া on হবে না)

### C5. nginx: সব একই domain-এ জোড়া লাগানো

```nginx
server {
  server_name app.yourdomain.com;
  root /srv/npt/shell;
  location /mother/ { alias /srv/npt/mother/; add_header Cache-Control "no-cache"; }
  location /api/v1/ {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
    client_max_body_size 30m;
  }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d app.yourdomain.com      # free HTTPS certificate
```

এখন `https://app.yourdomain.com` খুললে shell আসবে, ভেতরে Mother চলবে, আর data যাবে backend → PostgreSQL-এ।

### C6. Go-live-এর আগে বাকি কাজ

1. Firewall: শুধু port 22, 80, 443 খোলা। **5432 (database) আর 8080 (backend) কখনো internet-এ খুলবেন না।**
2. প্রথম platform admin হাতে বানাতে হবে (কোনো HTTP route নেই, ইচ্ছা করেই) এবং MFA চালু করতে হবে।
3. Nightly backup: `scripts/backup.sh` + `scripts/restore-verify.sh`। Backup file আলাদা জায়গায় (অন্য server/cloud) রাখুন।
4. Hourly: subscription lifecycle call (`DEPLOYMENT_GUIDE.md` দেখুন)।
5. `/health` monitoring (UptimeRobot জাতীয় free service)।

---

## Part D: আপনার কাছ থেকে যেসব approval লাগবে

| # | Decision | এখন অবস্থা |
|---|---|---|
| 1 | Hosting provider + region (যেমন VPS, Singapore) | Pending |
| 2 | Domain name | Pending |
| 3 | Database: VPS-এ নিজের PostgreSQL, নাকি Neon | Neon NOT APPROVED; VPS-local PostgreSQL-এর জন্য Neon লাগে না |
| 4 | Email provider (SMTP/API) | Pending |
| 5 | Shell-এর `pushToBackend` চালু করা | Pending |
| 6 | Payment gateway live | শুধু sandbox (decision 2026-12-03) |

আপনি #1 আর #2 approve করলে আমি একটা staging server-এ পুরো Part C চালিয়ে PASS/FAIL evidence সহ report দেবো। Production তার পরে, আলাদা approval-এ।

## Part E: কোন ভুল করবেন না

- Mother HTML edit করবেন না। Connection-এর সব কাজ shell করে।
- `.env` file, database password বা secret কখনো HTML, GitHub বা WhatsApp-এ পাঠাবেন না।
- `db-setup.sh` live database-এ দ্বিতীয়বার চালাবেন না (এটা database মুছে নতুন বানায়)।
- `mock-server.mjs` live server-এ চালাবেন না। এটা শুধু local test-এর জন্য।
- Backend সরাসরি internet-এ expose করবেন না। সবসময় nginx + HTTPS-এর পেছনে।

Related: `backend/docs/DEPLOYMENT_GUIDE.md` (English runbook), `stream-b-template/DEPLOYMENT_GUIDE.md` (shell, CSP, nginx), `backend/docs/BACKUP_DR.md`.
