# Ampera Project Delivery — Backend (poc-backend)

FastAPI service for the Ampera AI-powered project-delivery platform, backed by MongoDB.
Design: [`docs/specs/2026-10-23-foundation-design.md`](docs/specs/2026-10-23-foundation-design.md)

## Prerequisites

- Python 3.12 and [uv](https://docs.astral.sh/uv/)
- Docker (for the local test database)
- A MongoDB database: Atlas in real use (must be a replica set — Atlas always is — because
  user deletion and the last-Super-Admin check use transactions)

## Configuration

Copy `.env.example` to `.env`:

| Variable | Meaning |
|---|---|
| `MONGODB_URI` | Atlas connection string (`mongodb+srv://…`). In Atlas → Network Access, allow the IP of the machine running the API. |
| `MONGODB_DB` | Database name (default `ampera`). |
| `LLM_PROVIDER` | `groq` (default), `gemini` or `mock`. `mock` is for tests/offline demos and is refused when `ENVIRONMENT=production`; runs made with it are labelled "Mock provider" in the UI. |
| `GROQ_API_KEY` | Groq API key (server-side only; never logged or sent to the browser). Required when `LLM_PROVIDER=groq`. |
| `GROQ_MODEL` | Default `openai/gpt-oss-120b`. Must be a Groq model that supports `response_format: json_schema`. |
| `GROQ_MAX_INPUT_TOKENS` | Default `8000`, Groq's free-tier tokens-per-minute limit, which also caps a single request. Larger prompts fail with `TOO_LARGE` instead of an opaque HTTP 413. Raise it on a paid tier; leave empty to disable the check. |
| `GEMINI_API_KEY` | Google AI Studio API key (server-side only; sent in a header, never logged). Required when `LLM_PROVIDER=gemini`. |
| `GEMINI_MODEL` | Default `gemini-2.5-flash`. Any Gemini model that supports JSON-schema structured output. |
| `PLATFORM_DAILY_RUN_LIMIT` | Agent runs per user per rolling 24 h (default 50; a Super Admin can override per user). |
| `AGENT_TIMEOUT_S` | Per-attempt agent timeout in seconds (default 180). |
| `APP_ORIGIN` | Origin of the web app, e.g. `http://localhost:3000`. Mutating requests from other origins are rejected. |
| `ENVIRONMENT` | `development`, `test` or `production` (default when unset). Cookies are `Secure` and reset links are never logged outside development/test. |
| `TRUSTED_PROXY_IPS` | Comma-separated IPs of reverse proxies allowed to set `X-Forwarded-For`. **Set this to the Next.js server's IP when it runs on a different host**, otherwise every user shares one IP for login throttling. |

## Run

```bash
uv sync
uv run python -m app.cli init-db          # creates indexes (also runs on API startup)
uv run python -m app.cli create-superadmin --email you@example.com --name "Your Name"
uv run uvicorn app.main:app --reload --port 8000   # API
uv run python -m app.worker                         # agent worker (separate terminal)
```

AI agents run in the **worker**, not the API: if runs stay "Queued", the worker isn't running.
Several workers can run at once; jobs are leased in MongoDB, retried with backoff (max 3
attempts), time out after `AGENT_TIMEOUT_S`, and are picked up again if a worker crashes.

## Agentic delivery workflow

Design: [`docs/specs/2026-10-24-agentic-core-design.md`](docs/specs/2026-10-24-agentic-core-design.md)

A project starts from one sentence (`POST /api/v1/projects/intake`). Each project then has a
**LangGraph delivery graph** (`app/modules/delivery/`), run by the worker as `graph_step` jobs
and checkpointed to MongoDB (`graph_checkpoints`, `graph_checkpoint_writes`):

```
START → orchestrator ⇄ requirements | architecture | plan | budget | code | gate (interrupt) → END
```

- The **Project Orchestrator Agent** (`agents/orchestrator/`) turns the idea and the current state
  into a versioned plan (`plans`): which stages run, their inputs, approvals, questions, and the
  project brief (saved as a specification revision). A deterministic policy validates every plan;
  after one failed repair a safe default plan is used and labelled.
- A pure **router** (`delivery/routing.py`) picks the next node from the plan and fresh facts.
- **Gates** pause the graph for the user: orchestrator questions, requirements questions,
  approvals, loop budget (3 automatic re-runs per stage), quota, a busy stage.
- Approvals, answers, edits, preferences and chat messages call `delivery.notify`, which resumes
  the paused graph (one graph job per project; duplicates are no-ops).
- Each stage has its own **agent chat** (`/projects/{id}/conversations/{intake|requirements|
  architecture}/messages`); chat runs reply, record answers, revise drafts or propose change sets.
- Thread state for the UI: `GET /projects/{id}/delivery` (`delivery_threads`); live updates arrive
  on the existing SSE stream as `graph` and `message` events.

`create-superadmin` prompts for the password twice; no default accounts exist.

## Plan and budget (C2)

Design: [`docs/specs/2026-10-27-c2-plan-budget-design.md`](docs/specs/2026-10-27-c2-plan-budget-design.md)

- After architecture approval the **Planning Agent** writes milestones and tasks (role, effort in days,
  dependencies, requirement and component links). Code validates them (every MUST requirement covered,
  no dependency cycles, known roles) and computes the schedule: Monday–Friday, one task per person per
  role at a time (`team_size` in Preferences, default 1), from `start_date` (default: the day it runs).
- After plan approval the **Budget Agent** adds only non-labour costs and a contingency %. Code computes
  labour as `effort_days × hours_per_day × hourly_rate[role]` with `Decimal`, and every total.
- **Rate card:** the Super Admin sets hourly rates per role and hours per working day at
  `GET/PUT /api/v1/admin/rate-card`; a project can override them (`/api/v1/projects/{id}/rate-card`).
  The default is seeded on startup, by `init-db`, or on first read. **The seeded rates are placeholders**
  (USD, 8 h/day): replace them with real rates before relying on budgets.
- You can adjust the schedule on the timeline (drag a task later, resize it, or set exact values):
  `POST /api/v1/projects/{id}/plan/edits` stores "start no earlier than" dates and effort, then
  recomputes the schedule in code and saves a new revision for approval.
- A rate change reprices the budget without an LLM call; a team-size or start-date change reschedules the
  plan without one. Requirements or architecture changes mark the plan, then the budget, stale.

## Scaffold script (C3)

Design: [`docs/specs/2026-10-28-c3-scaffold-design.md`](docs/specs/2026-10-28-c3-scaffold-design.md)

- After the plan (and budget) are approved, the **Development Agent** (`agents/code/`, stage `code`)
  returns a file manifest. Code checks it (relative paths only, no `..`/`.git`, no `.env`/keys, size
  limits), adds `PLAN.md` from the approved plan, and renders **one bash script** that only writes files.
- **Validation** is static: `bash -n` and `shellcheck -S warning` read the script and every shell file
  from stdin. **The platform never executes generated code.** Findings block approval; a missing
  shellcheck fails closed (`VALIDATOR_UNAVAILABLE`). `shellcheck-py` (a normal dependency) ships the binary.
- **Repair** sends only the failing files and their findings back to the agent, at most 2 rounds.
- Download: `GET /api/v1/projects/{id}/artifacts/code/revisions/{n}/script` (owner only; rendered from the
  stored manifest; `X-Content-SHA256`). The script refuses a non-empty target directory.
- Architecture or plan changes mark the scaffold stale; rate changes do not.

## Test

Tests use a throwaway local MongoDB replica set (`mongo:9.0` — 8.x refuses to start on Linux kernels ≥ 6.19) and never touch Atlas: they ignore `MONGODB_URI` and refuse to run unless `TEST_MONGODB_URI` (default `mongodb://localhost:27018`) is local and `TEST_MONGODB_DB` (default `ampera_test`) ends in `_test`.

```bash
docker compose -f compose.test.yml up -d --wait
uv run pytest
uv run ruff check .
```

## Deploy (Azure Container Apps)

[`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml): every PR/push runs ruff + pytest; a push to
`main` builds the [`Dockerfile`](Dockerfile) (multi-stage, non-root), pushes it to Azure Container Registry
and deploys one image twice:

- **API** → Container App `poc-backend-api` (external ingress, port 8080, scales 0–1).
- **Worker** → Container App `poc-backend-worker` (no ingress, min = max = 1 replica, command
  `python -m app.worker`; scaling to zero would stop it polling MongoDB).

Then it curls `/api/v1/health`. Env vars, secrets, scale and registry access live on the apps; the
pipeline only ships the new image.

Clients: web sets `BACKEND_URL=<API URL>` on the Next.js host (it proxies `/api/*`); mobile builds with
`--dart-define=API_URL=<API URL>`. Set `APP_ORIGIN` to the web app's public URL or browser writes get 403
(until the web app exists, use the API URL so `/docs` works).

Local check: `docker build -t poc-backend .` then
`docker run --env-file .env -e PORT=8080 -p 8080:8080 poc-backend` (worker: append `python -m app.worker`).

### One-time Azure setup (portal)

All in one region and resource group (e.g. Central India, `poc-rg`):

1. **Database:** Azure DocumentDB (free tier) or MongoDB Atlas. Networking must allow Azure services
   (Container Apps has no fixed outbound IP).
2. **Container registry** (Basic), e.g. `pocacrgm`.
3. **Container App `poc-backend-api`** in a new Consumption environment, quickstart image, ingress
   external, target port **8080**. Secrets `mongodb-uri`, `groq-api-key`, `gemini-api-key`; env vars
   `ENVIRONMENT=production`, `APP_ORIGIN`, `MONGODB_DB=ampera`, `LLM_PROVIDER=groq` and
   `MONGODB_URI` / `GROQ_API_KEY` / `GEMINI_API_KEY` referencing the secrets. 0.5 CPU / 1 Gi, scale 0–1.
4. **Container App `poc-backend-worker`**: same environment, secrets and env vars, ingress **off**,
   0.25 CPU / 0.5 Gi, scale 1–1. (The pipeline sets its command.)
5. **Registry pull, for each app:** Identity → System assigned On; registry → Access control (IAM) →
   **AcrPull** for the app's identity; app → Registries → add the registry with the system identity.
6. **Deploy identity for GitHub:** Managed Identities → create `poc-github-deployer` → Federated
   credentials → GitHub Actions (this repo, branch `main`) → Azure role assignments: **Contributor** on
   the resource group, **AcrPush** on the registry. GitHub's token subject includes the owner and repo
   IDs: `repo:<owner>@<owner-id>/<repo>@<repo-id>:ref:refs/heads/main`. If login fails with
   `AADSTS700213`, copy the "subject claim" printed by the `azure/login` step into the credential.

GitHub → Settings → Secrets and variables → Actions → **Variables**:

| Variable | Example |
|---|---|
| `AZURE_CLIENT_ID` | `poc-github-deployer` → Overview → Client ID |
| `AZURE_TENANT_ID` | Microsoft Entra ID → Overview → Tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Subscriptions → Subscription ID |
| `AZURE_RG` | `poc-rg` |
| `AZURE_ACR_NAME` | `pocacrgm` (no `.azurecr.io`) |

**First super admin** (empty database): `poc-backend-api` → Monitoring → Console → `/bin/sh` →
`python -m app.cli create-superadmin --email you@example.com` (prompts for the password).

## Known limitations (Foundation release)

- **Password reset email:** no email provider is configured. In `development` the reset link is
  written to the server log; in other environments the request is accepted but nothing is sent.
- **Agents available:** Project Orchestrator, Requirements, Architecture, Planning, Budget and
  Development (scaffold script with static validation and repair). Nothing generated is run or
  tested beyond `bash -n` and shellcheck: whether `npm install` etc. succeed is not checked.
- **Checkpointer:** the official `MongoDBSaver` uses a synchronous client in a thread pool (one
  extra MongoDB connection pool per worker).
- **Login throttling** is per email + IP (`login_attempts`, auto-deleted after 24 h by a TTL index).
  Expired sessions and reset tokens are also removed by TTL indexes (MongoDB checks about once a
  minute; the API also checks expiry on every request).
