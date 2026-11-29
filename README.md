# FlagPilot — Auto-Rollback Guardrail for Open-Source Flagsmith

Terminal-first progressive rollout controller for free, self-hosted Flagsmith (`2.295.2`). FlagPilot compiles plain-English rollout requests into deterministic staged **% Split** (`PERCENTAGE_SPLIT`) plans gated by explicit human `APPROVE`, monitors simulated or live HTTP/file error signals, and automatically rolls back to `0%` with post-rollback `0/200` SDK verification, Grafana Feature Health webhooks, and a secret-free audit report.

**Demo Video (97s):** [Watch on YouTube](https://youtu.be/1eq4EofEJjw)

![Open-Source Flagsmith 2.295.2](https://img.shields.io/badge/Flagsmith_OSS-2.295.2-6366f1)
![Python 3.11 / 3.13](https://img.shields.io/badge/Python-3.11%20%7C%203.13-3776ab)
![59 Offline Tests + Live Docker CI Smoke Test](https://img.shields.io/badge/Tests-59_Offline_%2B_Live_Docker_CI-16a34a)
![Zero LLM or API Keys Required](https://img.shields.io/badge/LLM_%2F_External_Keys-Zero_Required-0f172a)

![FlagPilot Rollout Report showing 1% to 10% to 50% monotonicity check, 26.32% error-spike rollback to 0%, 0/200 post-rollback verification, and Grafana Feature Health UNHEALTHY/HEALTHY webhooks](docs/assets/rollout-report.png)

---

## Why FlagPilot (The Gap It Closes)

Open-source self-hosted Flagsmith gives you feature flags, segments, and Feature Health webhooks, but automated incident remediation during progressive delivery is missing from the free tier:

| Capability | Flagsmith OSS (Self-Hosted) | Flagsmith Paid / Beta | FlagPilot on Flagsmith OSS |
| --- | --- | --- | --- |
| `% Split` segment bucketing (`PERCENTAGE_SPLIT`) | Included | Included | Orchestrated deterministically stage by stage |
| Change Requests & Scheduled Flags | Not included in OSS | Paid tiers | Deterministic local `plan.json` + `plan.md` + TTY `APPROVE` gate |
| Staged pipeline progression | Manual edits in UI/API | Release Pipelines (Beta / Paid) can abort waiting stages | Automated multi-stage CLI loop (`1% -> 10% -> 50% -> 100%`) |
| Telemetry-driven auto-rollback | Manual (`Feature Health` alerts only; rollbacks remain manual) | Alerts only; rollbacks remain manual | Automatic rollback to `0%` (`--rollback-to-zero`) or previous safe stage on breach or signal failure |
| Post-rollback zero-exposure proof | Not built in | Not built in | Persistent-identity `0/200` SDK verification tick + monotonicity check + `reports/rollout.html` + `audit.log` |

FlagPilot closes the loop directly against pinned self-hosted Flagsmith `2.295.2` with no enterprise license and no external SaaS dependencies.

---

## How It Works (Architecture & Safety Guarantees)

```text
Plain-English Request
  │
  ▼
Offline Plan (planner.py) ──> plan.json + plan.md (zero Flagsmith calls)
  │
  ▼
Interactive APPROVE Gate (apply.py) ──> rejects non-TTY & any input != "APPROVE"
  │
  ▼
Staged % Split Ramp (fsapi.py -> Flagsmith 2.295.2 PUT segment + PATCH __future__ override)
  │
  ▼
Signal Check (controller.py + simulator.py over persistent user_000..user_199)
  ├── --signal-url <url>     (OBSERVED HTTP GET telemetry)
  ├── --signal-file <path>   (OBSERVED local JSON/float telemetry)
  └── Built-in Simulator     (SYNTHETIC DATA traffic & seeded fault spike)
  │
  ├──[<= threshold]──> Advance next stage / Complete -> Feature Health HEALTHY webhook
  ├──[> threshold & on_breach="pause" without --rollback-to-zero]──> Pause at stage
  └──[> threshold (or signal failure) & rollback / --rollback-to-zero]──> Auto-Rollback to 0%
        │
        ├──> SDK 0/200 Verification Tick (confirms zero exposed persistent users)
        ├──> Grafana Feature Health UNHEALTHY Webhook (fail-safe Alertmanager POST)
        └──> Secret-Free UTC audit.log + Static reports/rollout.html (inline CSS + SVG)
```

### Core Safety Invariants

- **Offline dry-plan (zero API calls):** `flagpilot plan` parses plain English using deterministic rules into `plan.json` and `plan.md` with zero network requests and zero API keys required. An optional `--use-llm` adapter (`GEMINI_API_KEY` / `OPENAI_API_KEY` via `FLAGPILOT_LLM_PROVIDER`) falls back cleanly to the deterministic parser on any error and still enforces schema validation + `APPROVE`.
- **Mandatory interactive `APPROVE` with no bypass flag:** `ApprovedFlagsmithWriter` (`src/flagpilot/apply.py`) gates every write (`apply`, `run`, `rollback`), refuses non-interactive stdin (`NonInteractiveError`), and omits `--auto-approve`, `--yes`, and `-y`. `flagpilot run` takes one upfront policy `APPROVE` so emergency rollback triggers immediately during an incident (`--step-approve` restores per-stage prompts).
- **Precedence on breach (`pause` vs. `--rollback-to-zero`):** Plans created with `"pause if errors exceed ..."` set `on_breach="pause"` and pause at the failing stage without rolling back; passing `--rollback-to-zero` overrides `on_breach="pause"` and rolls back directly to `0%`. External `--signal-url` / `--signal-file` errors, timeouts, or out-of-range payloads fail closed and trigger rollback.
- **Monotonic user retention verification:** Flagsmith `% Split` hashes persistent identities (`user_000`..`user_199` persisted in `scratch/synthetic_identities.json`). Every step-up records `retained_from_previous_stage` (`1% ⊆ 10% ⊆ 50% ⊆ 100%`), and every `0%` rollback runs a `0/200` SDK verification tick.
- **Secret-free JSONL audit log & static HTML report:** API keys and webhook URLs are scrubbed to `[REDACTED]` in exceptions/logs and never written to `audit.log`, `reports/last_run.json`, or `reports/rollout.html` (which contains zero `<script>` tags).

<details>
<summary>Repository Layout & Module Boundaries</summary>

- `src/flagpilot/planner.py` — Offline rule-based parser, plan validator, optional LLM adapter, `plan.json` / `plan.md` generator (imports neither `requests` nor `flagsmith`).
- `src/flagpilot/bootstrap.py` — Zero-UI Flagsmith initializer + `/health/liveness/` waiter writing local gitignored `.env`.
- `src/flagpilot/apply.py` — Mandatory TTY exact-`APPROVE` write boundary (`ApprovedFlagsmithWriter`).
- `src/flagpilot/fsapi.py` — Flagsmith Management REST client (`2.295.2`), pagination handling, non-FlagPilot override preservation, and fail-safe Grafana Feature Health webhook client.
- `src/flagpilot/simulator.py` — `FlagsmithSDKEvaluator` (`Flagsmith` Python SDK wrapper), `OfflineFakeEvaluator`, persistent identity loader, and `SYNTHETIC DATA` traffic simulator.
- `src/flagpilot/controller.py` — Rollout state machine, `HttpSignalProvider`, `FileSignalProvider`, monotonicity checks, post-rollback verification, Rich UI, and UTC `audit.log` writer.
- `src/flagpilot/report.py` — Static self-contained HTML + inline SVG report generator (`reports/rollout.html`).
- `src/flagpilot/cli.py` — `argparse` CLI entrypoint (`flagpilot`).
- `examples/checkout_service.py` — Lightweight Flagsmith-backed HTTP canary target (`/checkout` & `/health-rate`) for closed-loop `--signal-url` testing.
- `docs/ARCHITECTURE.md` & `docs/SELF_HOSTING.md` — Detailed design notes and self-hosting verification guide.

</details>

---

## Step-by-Step Guide (Quickstart & Walkthrough)

### Prerequisites

- **Docker Desktop** (or Docker Engine + Compose v2) with ports **`8000`** and **`8001`** free
- **Python `3.11+`**
- **Git**

### Step 1 — Clone & Install

**Windows PowerShell:**
```powershell
git clone https://github.com/hoursgotviral-dev/FLAGPILOT.git
cd FLAGPILOT
python -m venv .venv
.venv\Scripts\pip.exe install -e ".[dev]"
```

**macOS / Linux (`bash`):**
```bash
git clone https://github.com/hoursgotviral-dev/FLAGPILOT.git
cd FLAGPILOT
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
```
*(Task shortcuts also exist: `.\tasks.ps1 install` on Windows, `make install` on macOS/Linux.)*

### Step 2 — Boot & Bootstrap Self-Hosted Flagsmith

Start the pinned Flagsmith `2.295.2` + Postgres `15.5` Compose stack (`docker-compose.yml`), then run FlagPilot's idempotent bootstrapper:

```powershell
# Windows PowerShell
docker compose up -d
.venv\Scripts\flagpilot.exe bootstrap
```

```bash
# macOS / Linux (bash)
docker compose up -d
.venv/bin/flagpilot bootstrap
```

> **Cold-Start Note:** On a fresh Postgres volume, Flagsmith's initial `migrate-db` container takes **~2 to 3 minutes**. `flagpilot bootstrap` automatically polls `http://localhost:8000/health/liveness/` for up to **300 seconds** (printing progress every 15s) before provisioning without UI clicks:
> - Initial superuser (`admin@flagpilot.example`)
> - Organisation (`FlagPilot Local`), Project (`FlagPilot Demo`), Environment (`Development`)
> - Demo feature `checkout_v2` (`default_enabled: false`) + `0%` `PERCENTAGE_SPLIT` segment `flagpilot-checkout_v2-rollout`
> - `"Grafana"` Feature Health webhook provider + gitignored `.env` (`FLAGSMITH_ADMIN_KEY`, `FLAGSMITH_SERVER_KEY`, `FLAGSMITH_HEALTH_WEBHOOK_URL`, etc.)

### Step 3 — Run the End-to-End Demo

Run the scripted interactive walkthrough (type exact **`APPROVE`** when prompted).

**Windows PowerShell:**
```powershell
.\tasks.ps1 demo
```

**macOS / Linux (`bash`):**
```bash
bash scripts/demo   # or: make demo
```

<details>
<summary>Exact Manual CLI Commands Executed by the Demo (Cross-Platform Walkthrough)</summary>

```bash
# 1. Generate deterministic dry plan (offline, zero Flagsmith calls)
.venv/bin/flagpilot plan "roll out checkout_v2 to 10% in Development, pause if errors exceed 2%"

# 2. Apply initial target (prompts for APPROVE)
.venv/bin/flagpilot apply plan.json

# 3. Execute staged rollout with seeded error spike at >=25% exposure (prompts for 1 upfront APPROVE)
# Expects exit code 1 because error spike triggers auto-rollback to 0%
.venv/bin/flagpilot run \
  --feature checkout_v2 \
  --env Development \
  --stages 1 10 50 100 \
  --max-error-rate 0.02 \
  --baseline-error-rate 0.005 \
  --spike-rate 0.25 \
  --spike-threshold-pct 25 \
  --seed 42 \
  --interval 0 \
  --rollback-to-zero

# 4. Confirm clean 0% reset & send HEALTHY webhook (prompts for APPROVE)
.venv/bin/flagpilot rollback \
  --feature checkout_v2 \
  --env Development \
  --old-percentage 0 \
  --reason "demo cleanup"

# 5. Render static HTML report from audit.log + reports/last_run.json
.venv/bin/flagpilot report --input reports/last_run.json --audit-log audit.log --out reports/rollout.html
```
*(On Windows PowerShell, replace `.venv/bin/flagpilot` with `.venv\Scripts\flagpilot.exe`.)*

</details>

**What happens step by step:**
1. **`plan`** writes `plan.json` and `plan.md` offline without calling Flagsmith.
2. **`apply`** prints `plan.md`, requires exact `APPROVE`, and sets `flagpilot-checkout_v2-rollout` to `10%`.
3. **`run`** asks for **one upfront `APPROVE`** for the full schedule (`1% -> 10% -> 50% -> 100%`) and rollback policy, then:
   - Ramps `1%` -> `10%` -> `50%`, checking monotonic retention of persistent `user_000`..`user_199` identities.
   - At `50%`, hits a seeded `25%` error spike (`> 2%` threshold).
   - **Auto-rolls back immediately to `0%`**, disables the segment override, runs a **`0/200` SDK verification tick**, and sends an **`UNHEALTHY`** (`firing`) Feature Health webhook to Flagsmith.
4. **`rollback`** confirms a clean `0%` reset (`demo cleanup`) and emits a **`HEALTHY`** (`resolved`) webhook.
5. **`report`** renders `reports/rollout.html`.

> **Simulated Exposure Notice:** The default `tasks.ps1 demo` / `scripts/demo` run uses `TrafficSimulator` over live Flagsmith SDK evaluations and clearly labels traffic metrics **`SYNTHETIC DATA`**. Use `--signal-url` or `--signal-file` below to monitor real HTTP or file error telemetry labelled **`OBSERVED`**.

### Step 4 — Inspect the Outputs

- **Flagsmith UI (`http://localhost:8000`):**
  - **Login credentials created by `bootstrap`:**
    - Email: `admin@flagpilot.example`
    - Password: `FlagPilotLocalDev!2026` *(or your `FLAGPILOT_ADMIN_PASSWORD` override)*
  - **Where to look:** Select organization **`FlagPilot Local`** -> project **`FlagPilot Demo`** -> **`Features` -> `checkout_v2`** (`Development` environment and Feature Health status/events).
  - *Tip:* Because `demo` finishes with a `demo cleanup` `rollback` that sends `HEALTHY`, if you want to leave `checkout_v2` visibly marked **`Unhealthy`** in the UI, run `.\tasks.ps1 demo-run` (`make demo-run`) on its own and inspect the UI right after it rolls back.
- **Static HTML Report (`reports/rollout.html`):** Open directly in any browser to inspect the 3×3 Plan Summary, inline SVG error-rate chart, Monotonicity Check table, `0/200` post-rollback verification badge, `UNHEALTHY -> HEALTHY` Feature Health timeline, and UTC audit table (`approve_run`, `advance`, `rollback`, `post_rollback_verification`, `feature_health`).
- **Audit Log & Run JSON:** Inspect `audit.log` (UTC JSONL, secret-free) and `reports/last_run.json`.

---

## Production Reuse Guide (Using Your Own Service & Flagsmith Instance)

### 1. Closed-Loop HTTP Telemetry (`--signal-url`)

Run the Flagsmith-backed canary service (`examples/checkout_service.py`) in one terminal so `flagpilot run` polls live HTTP 200/500 rates from a real server on `http://127.0.0.1:8085`:

**Terminal 1 — Start live checkout canary service:**
```powershell
.\tasks.ps1 demo-service          # macOS / Linux: make demo-service
```
*(Optional service flags: `--host`, `--port` [default `8085`], `--feature` [default `checkout_v2`], `--fault-rate` [default `0.50`; use `0.15` to let `1%` and `10%` pass before spiking at `50%`], `--users` [default `200`], `--self-drive` / `--no-self-drive`, `--window-size`.)*

**Terminal 2 — Run FlagPilot against `/health-rate` (type `APPROVE` once upfront):**
```powershell
# Windows PowerShell
.venv\Scripts\flagpilot.exe run --feature checkout_v2 --env Development --stages 1 10 50 100 --signal-url http://127.0.0.1:8085/health-rate --rollback-to-zero
```

```bash
# macOS / Linux (bash)
.venv/bin/flagpilot run --feature checkout_v2 --env Development --stages 1 10 50 100 --signal-url http://127.0.0.1:8085/health-rate --rollback-to-zero
```

- `GET /checkout?user=<id>` evaluates `checkout_v2` against Flagsmith for persistent identity `<id>` (refreshing the environment document cleanly) and returns HTTP `200` when disabled or HTTP `500` deterministically at `--fault-rate` when enabled.
- `GET /health-rate` returns HTTP `200` JSON:
  ```json
  {"error_rate": 0.05, "requests": 200, "errors": 10, "exposed": 20}
  ```
- **Custom health endpoints:** `HttpSignalProvider` works with any HTTP `GET` endpoint returning HTTP `2xx` with JSON `{"error_rate": <float in [0.0, 1.0]>}` or a plain float string in `[0.0, 1.0]`. HTTP errors, timeouts (`--signal-timeout`, default `5.0s`), malformed payloads, or out-of-range values fail closed and trigger rollback.

### 2. File-Based Signals (`--signal-file`)

For Cron/Prometheus sidecars writing a local metrics file, pass `--signal-file` (mutually exclusive with `--signal-url`):

```bash
# ./metrics/error_rate.json contains {"error_rate": 0.012} or plain float 0.012
.venv/bin/flagpilot run --feature checkout_v2 --env Development \
  --signal-file ./metrics/error_rate.json --rollback-to-zero
```

Both `--signal-url` and `--signal-file` label observed error rates as **`OBSERVED`** and evaluate every stage directly against `max_error_rate` (bypassing synthetic `min_samples` gating even at `1%`).

### 3. Connecting to an Existing Self-Hosted Flagsmith Instance

Create `.env` (never commit `.env` — it is gitignored; see [.env.example](.env.example)) instead of running `flagpilot bootstrap`:

```dotenv
# Required
FLAGSMITH_API_URL=https://flagsmith.internal.example/api/v1
FLAGSMITH_ADMIN_KEY=replace-with-your-flagsmith-admin-key
FLAGSMITH_SERVER_KEY=ser.replace-with-your-server-key

# Optional overrides & integrations
FLAGSMITH_CLIENT_KEY=
FLAGSMITH_ENVIRONMENT_KEY=
FLAGSMITH_PROJECT_ID=
FLAGSMITH_HEALTH_WEBHOOK_URL=
FLAGPILOT_ADMIN_PASSWORD=
FLAGPILOT_LLM_PROVIDER=
GEMINI_API_KEY=
OPENAI_API_KEY=
FLAGPILOT_LLM_MODEL=
```

---

## CLI Command Reference

Global flag: `--plain` (disable Rich panels/tables for deterministic plain-text logs). No subcommand accepts `--auto-approve`, `--yes`, or `-y`.

| Subcommand | Purpose | Key Flags | Prompts for `APPROVE`? |
| --- | --- | --- | --- |
| `bootstrap` | Wait for Flagsmith liveness and idempotently provision local org, project, env, `checkout_v2`, `% Split` segment, Feature Health webhook, and `.env` | `--base-url`, `--env-file`, `--org-name`, `--project-name`, `--env-name`, `--feature-name`, `--segment-name`, `--wait-only` | No (dev setup / liveness wait only) |
| `plan` | Deterministically parse a rollout request (or explicit flags) offline into `plan.json` + `plan.md` | `"<request>"`, `--feature`, `--env`, `--stages`, `--min-samples`, `--max-error-rate`, `--project-id`, `--segment-name`, `--out-dir`, `--out`, `--md-out`, `--plain`, `--use-llm` | No (offline dry plan) |
| `apply` | Print `plan.md` diff/risks and apply target percentage to Flagsmith | `plan_file` / `--plan`, `--percentage`, `--audit-log` | Yes (exact `APPROVE` every run) |
| `run` | Execute staged rollout (`--stages`), check monotonicity & error thresholds, auto-roll back, verify `0/200`, notify Feature Health, render report | `--plan` or `--feature` + `--env`, `--stages`, `--min-samples`, `--max-error-rate`, `--interval`, `--rollback-to-zero`, `--step-approve`, `--signal-url`, `--signal-file`, `--signal-timeout`, `--offline-evaluator`, `--sample-count`, `--baseline-error-rate`, `--spike-rate`, `--spike-threshold-pct`, `--seed`, `--identities-file`, `--run-out`, `--report-out`, `--audit-log`, `--plain` | Yes (1 upfront `APPROVE`; `--step-approve` prompts per stage & rollback) |
| `rollback` | Roll back rollout segment to `0%`, disable segment override, log `audit.log`, send `HEALTHY` webhook | `--plan` or `--feature` + `--env`, `--old-percentage`, `--reason`, `--project-id`, `--segment-name`, `--audit-log` | Yes (exact `APPROVE`) |
| `report` | Generate static `reports/rollout.html` from `reports/last_run.json` + `audit.log` | `--input`, `--audit-log`, `--out` | No (offline report render) |

---

## How Flagsmith Is Used

FlagPilot runs against pinned `docker.flagsmith.com/flagsmith/flagsmith:2.295.2` + `postgres:15.5-alpine` ([docker-compose.yml](docker-compose.yml)):

- **Zero-UI bootstrap & health checks (`bootstrap.py`):** Polls `GET /health/liveness/` and `GET /version/`, initializes superuser/login (`/api/v1/auth/users/`, `/api/v1/auth/login/`), fetches/creates org & Master API key (`/api/v1/organisations/`, `/api/v1/organisations/{org_id}/master-api-keys/`), resolves/creates project & environment + server SDK key (`/api/v1/environments/{client_key}/api-keys/`).
- **Management REST API (`fsapi.py`):** Authenticates via `Authorization: Api-Key <FLAGSMITH_ADMIN_KEY>` over `requests` (following DRF `next` pagination across features and segments).
- **`PERCENTAGE_SPLIT` segments (`fsapi.py`):** Creates and updates segments (`POST`/`PUT /api/v1/projects/{project_id}/segments/`) with `operator: "PERCENTAGE_SPLIT"`, `property: null`, `value: "<percent>"`.
- **v1 & v2 compatible segment overrides (`fsapi.py`):** Reads and patches `GET`/`PATCH /api/__future__/environments/{env_key}/features/{feature_id}/` so `environment_default.enabled` stays `false` and existing non-FlagPilot segment overrides are merged and preserved on update/disable.
- **Server-Side Python SDK evaluation (`simulator.py`):** Uses `Flagsmith(environment_key=..., api_url=..., enable_local_evaluation=True)`, calls `update_environment()` before each stage round, and evaluates persistent identifiers (`get_identity_flags(identifier=...)`) for deterministic bucketing.
- **Grafana Feature Health webhooks (`bootstrap.py`, `fsapi.py`):** Provisions a `"Grafana"` provider via `/api/v1/projects/{project_id}/feature-health/providers/` and fail-safely POSTs Alertmanager JSON (`status: "firing"` -> `Unhealthy` on breach rollback; `status: "resolved"` -> `Healthy` on clean completion or manual reset).

---

## Testing, CI & Troubleshooting

### Run Tests & Lint Locally

```powershell
# Windows PowerShell
.\tasks.ps1 test                             # Runs 59 offline tests (skips 1 @pytest.mark.live test)
.\tasks.ps1 lint                             # ruff check src tests
.venv\Scripts\ruff.exe check examples        # Match full CI lint coverage (src + tests + examples)
.\tasks.ps1 smoke                            # Waits for /health/liveness/ then runs live Flagsmith smoke test
```

```bash
# macOS / Linux (bash)
make test                                    # .venv/bin/pytest -v (59 offline tests; skips live test)
make lint                                    # .venv/bin/ruff check src tests
.venv/bin/ruff check examples                # Match full CI lint coverage (src + tests + examples)
make smoke                                   # wait-only + FLAGPILOT_LIVE_TEST=1 pytest -m live -v
```

### GitHub Actions CI ([.github/workflows/ci.yml](.github/workflows/ci.yml))

Every push (`main`, `feat/*`, `fix/*`, `ci/*`) and pull request to `main` executes two jobs:
1. **`lint-and-test`** (`ubuntu-latest`, Python `3.11` & `3.13`): `pip install -e ".[dev]"`, `ruff check src tests`, `ruff check examples`, and `pytest -v`.
2. **`live-smoke`** (`ubuntu-latest`, Python `3.11`): starts Flagsmith `2.295.2` via `docker compose up -d`, waits via `flagpilot bootstrap --wait-only`, runs `flagpilot bootstrap`, executes `FLAGPILOT_LIVE_TEST=1 pytest -m live -v`, and cleans up with `docker compose down -v` (`if: always()`).

### Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `bootstrap` / `smoke` waits or fails after fresh `docker compose up -d` | Initial Postgres schema migration in `migrate-db` takes ~2–3 minutes on first boot | Run `.venv\Scripts\flagpilot.exe bootstrap --wait-only` (waits up to `300s`); inspect `docker compose ps` and `docker compose logs migrate-db`. |
| Port `8000` or `8001` already allocated on `docker compose up -d` | Another local Flagsmith stack or service is bound to `8000` / `8001` | Run `docker ps`, stop conflicting containers (`docker compose down -v` in old checkouts), then re-run `docker compose up -d`. |
| Logged into `http://localhost:8000` but `checkout_v2` is missing or shows `Healthy` | Browser is viewing another organization, or final `demo-rollback` cleanup reset status back to `Healthy` | Switch org selector to `FlagPilot Local` -> `FlagPilot Demo` -> `Development`. To inspect `Unhealthy` state directly, run `.\tasks.ps1 demo-run` (`make demo-run`) without cleanup. |
| Clean teardown between runs | — | `docker compose down` (keeps DB volume) or `docker compose down -v` (wipes Postgres volume cleanly). |
