# Fly.io Cloud Ramp-Down Log

- **Date:** 2026-12-15 (~11:05–11:15 IST)
- **Author:** Pushan Bhattacharyya (via Antigravity)
- **Status:** Cloud hosting ramped down / local-first mode active

---

## Why It Was Done

The Fly.io account (`bhattacharyyapushan2@gmail.com`, org `pushan-bhattacharyya`) was incurring ongoing Pay-As-You-Go CPU, RAM, and volume storage charges:
- **Upcoming Dec 2026 invoice:** \$11.89 (recent 7-day burn: \$3.30 / ~\$0.47 per day)
- **Overdue invoices:** Oct 2026 (\$33.91) and Nov 2026 (\$25.65)
- **Main cost drivers:** `silverwall-ingestor` (\$1.74/7d), `apex-f1-api` (\$0.98/7d), `apex-f1-db` (\$0.60/7d including 1 GB `pg_data` volume), and `apex-f1-ml` (\$0.39/7d RootFS preview).

To stop all recurring CPU, RAM, and storage charges while keeping local development intact, the Fly.io services were ramped down.

---

## What Was Done

### 1. Fly.io Cloud Changes
| App / Resource | Action Taken | Final State |
| :--- | :--- | :--- |
| **`apex-f1-db`** (Legacy Postgres + 1 GB `pg_data` volume) | Destroyed via `flyctl apps destroy apex-f1-db --yes` | **Deleted** (stops CPU, RAM, and volume storage charges) |
| **`apex-f1-ml`** (2 machines, `shared-cpu-1x@1024MB`) | Destroyed via `flyctl apps destroy apex-f1-ml --yes` | **Deleted** |
| **`apex-f1-api`** (2 machines, `shared-cpu-1x@512MB`) | Stopped running machine `68376eeae71e98` | **Suspended** (all machines `stopped`, \$0 CPU/RAM) |
| **`apex-f1-redis`** (Upstash Redis, `BOM`) | Left untouched | **Pay-as-you-go** (\$0 when idle) |

### 2. Local Repository & GitHub Actions Updates
Updated `fly.toml` files so future deploys do not stay running 24/7:
- `apex/fly.toml`: set `auto_start_machines = false`, `min_machines_running = 0`
- `apex/apps/api/fly.toml`: set `auto_start_machines = false`, `min_machines_running = 0`
- `apex/apps/ml/fly.toml`: set `auto_start_machines = false`

Disabled automatic Fly.io deploys in GitHub Actions (switched to manual `workflow_dispatch` only):
- `.github/workflows/deploy-api.yml`
- `.github/workflows/deploy-ml.yml`

---

## Local Development Status

Local development is **unaffected**:
- `apex/.env` and `apex/apps/api/.env` point to `localhost:5432/apex` (Postgres), `localhost:6379` (Redis), and `http://localhost:8000` (ML).
- `apex/apps/web/.env.local` points to `http://localhost:8000`.
- `apex/apps/ml/.env` points `DATABASE_URL` to Neon (`neondb`) and `APEX_API_URL=http://localhost:3000`.
- Use `docker compose up` in `apex/` to run Postgres (TimescaleDB), Redis, API, and ML locally.
