# Project Controls Intelligence Platform

Project controls workspace aligned with EcoSys / Oracle Unifier / AACE workflows. Runs as a full client + API stack: a React/Vite SPA backed by an Express + TypeScript API with a JSON-file or PostgreSQL project store, JWT/OIDC auth with RBAC, and an audited action reducer. A browser-only `localStorage` fallback exists for offline demos.

## Quick start

### Full stack (recommended)

```bash
npm install
npm install --prefix server
npm run dev
```

- **Frontend:** http://localhost:5173/ (Vite proxies `/api` → backend)
- **API:** http://localhost:3001/api/health

Copy `.env.example` to **both** `.env` (Vite) and `server/.env` (`tsx` / `npm run dev`). The two processes do not share one file — see `CONTRIBUTING.md`. Sign in as `ADMIN_EMAIL` / `ADMIN_PASSWORD` when demo auth is off.

Demo chrome has three independent switches:

- **Vite DEV** (`npm run dev` / `dev:client`) always shows the login demo picker and topbar role switcher (`import.meta.env.DEV`), even when `VITE_DEMO_AUTH=false`.
- **`VITE_DEMO_AUTH=true`** is what sends the `x-pc-role` header.
- **`DEMO_AUTH=true`** (server) is what accepts `POST /auth/token`. When the server reports demo auth on, bootstrap **auto-mints** a cost_controller token if none is stored.

Never enable demo auth in production. Vite's `/api` proxy is hardcoded to `http://localhost:3001`. `dev:client` binds `127.0.0.1` only.

The React app hydrates project state from the API. Connected mutations wait for `POST /api/projects/:id/actions` and then replace local state (there is **no optimistic UI**). The server reducer applies each `ProjectAction` under optimistic **concurrency** (`If-Match` version). If the API is unreachable at bootstrap the client falls back to `localStorage`; the next successful connect **overwrites** those edits from the server.

| Doc | What it covers |
|---|---|
| `CONTRIBUTING.md` | Local setup, client sync, PR checks, troubleshooting |
| `API.md` | HTTP routes, auth, concurrency, period lock, errors |
| `DEPLOYMENT.md` | Production runbook (Compose, health, backups) |
| `SECURITY.md` | Controls and how to report issues |
| `ENTERPRISE-ARCHITECTURE.md` | What is built vs still roadmap |
| `MILESTONE-TRUST.md` | Control-account grain, monthly close, E2E |

### Frontend only (legacy local mode)

```bash
npm run dev:client
```

```bash
npm run build                       # production client build + typecheck
npm test                            # client/engine Vitest
DEMO_AUTH=true npm test --prefix server
```

### API only

```bash
npm run dev:server
```

Default store is the JSON file at `server/data/projects.json` (auto-seeded on first run). Set `DATABASE_URL` to enable the PostgreSQL store (`server/src/db/postgresProjectStore.ts`) for enterprise persistence.

## Architecture

| Layer | Stack | Role |
|-------|-------|------|
| **Client** | React 19 + Vite | SPA; connected dispatch waits for the API then hydrates |
| **API** | Express + TypeScript | REST endpoints, authoritative state mutations |
| **Database** | JSON file store (`server/data/projects.json`) or PostgreSQL (`DATABASE_URL`) | Persists full `ProjectState` per project; Postgres keeps it as a versioned JSONB blob today |
| **Domain logic** | `src/engine/*`, `src/store/projectReducer.ts` | Shared between client fallback and server |

### Key API routes

Full catalogue, auth, and error codes: **`API.md`**.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/health` | Status + DB probe (`ok`, not a `ready` field) |
| GET | `/api/health/live` | Process liveness |
| GET | `/api/health/ready` | Readiness (503 if Postgres unreachable) |
| GET | `/api/platform/auth/config` | `{ demoAuthEnabled, oidcEnabled }` |
| POST | `/api/platform/auth/login` | Password → session JWT |
| GET | `/api/projects` | List projects (membership-filtered in prod) |
| GET | `/api/projects/active` | Active project `{ state, version }` |
| GET | `/api/projects/:id` | Project state by id |
| POST | `/api/projects/:id/activate` | Switch active project |
| POST | `/api/projects/:id/actions` | Apply `ProjectAction` (server runs reducer; send `If-Match`) |
| POST | `/api/projects/:id/reset` | Reset project to seed data (admin) |
| GET | `/api/projects/:id/compute/forecast` | Server-side forecast totals |
| GET | `/api/projects/:id/compute/evm` | Server-side EVM summary |
| GET | `/api/projects/:id/audit` | Append-only audit chain + integrity |
| GET | `/api/projects/:id/exports/close-pack.pdf` | Monthly close pack PDF |


## Modules

Navigation is designed for **oil & gas capital project controls** (AACE TCM monthly close cycle), not a copy of EcoSys/Unifier menus. See `src/data/navigationModel.ts` for rationale per group.

| Group | Purpose | Modules |
|-------|---------|---------|
| **Programme overview** | Owner / PMO health | Command Center, Portfolio Compare |
| **Estimate & baseline** | MCE → CCE at sanction | BoE, WBS, Cost Structure (CBS · TECOP/NTR), ISO 19008 SCCS |
| **Monthly control cycle** | Period close sequence | Accruals, Cost Sheet, Contingency, Forecast Engine, Forecast Approval. `/close` stepper is 8 derived UI gates — see `MILESTONE-TRUST.md` |
| **VOWD & performance** | Physical progress → EV | Rules of Credit, EVM, Predictive |
| **Commitments & delivery** | PO · LLI · FX together | Long-Lead, Procurement, FX & Hedging |
| **Change & risk board** | Linked governance | Change Register, Risks, Opportunities, Decisions |
| **Forecast analytics** | Scenario / Monte Carlo | What-if |
| **EPC execution** | Discipline workspaces | Engineering, Construction, Commissioning |
| **Project logs** | Supporting registers | Issues, Actions, Lessons, Cost-control logs (`/logs`) |
| **Reporting & traceability** | Stakeholder packs | Team Reports, Audit Trail, Export centre (`/exports`) |
| **Contractor submissions** | Early variation capture | Ingestion, Review, Validation, Lineage |
| **Platform admin** | Integrations & intel | Connectors, Governance, intel modules, PMO (`/admin/pmo`), Workflow admin (`/admin/workflows`) |

### Improvements over legacy PMIS (EcoSys / Unifier)

| Legacy flaw | Our approach |
|-------------|--------------|
| Budget change vs forecast variance conflated | **Change mechanism** types: budget / scope / forecast change / forecast variance |
| VOWD (RoC) separated from cost close | **VOWD & performance** group before month-end financial close |
| Commitments, LLI, FX in separate silos | **Commitments & delivery** single exposure view |
| Risk register disconnected from change board | **Change & risk board** combined |
| Contractor variations captured late | **Contractor submissions** positioned in control cycle |

## Forecast engine

Deterministic EAC per WBS row (`src/engine/forecast.ts`):

- **Best case** — `eacBase` + forecast-only approved changes (budget-affecting approved COs are already in `currentBudget`)
- **Most likely** — best case + pending changes × probability + **equal share** of net risk + equal share of FX stress
- **Worst case** — best case + full pending changes + equal share of open-risk **amounts** (no probability) + **2×** FX share

Net risk is open-threat exposure minus open-opportunity savings (closed/rejected items excluded). FX stress and that net (or worst-case) amount are split **equally across non-reserve control accounts** (`parentId === null`). Project totals (`totalForecastSnapshot`) sum those control accounts only. Detail rows get `riskExposure = 0`; each non-reserve row's snapshot still receives the same `fxShare` figure, but detail snapshots are not rolled into project EAC.

**Contingency engine** — CN.00 / MR.00 reserve WBS rows with auto-draw rules linked to approved changes in the Change Register. Reserve cost types are excluded from the FX/risk split and keep EAC = actuals + remaining budget.

**FX module** — multi-currency POs, treasury rate table, hedge % per commitment, unhedged exposure rolled into forecast when enabled. A missing USD rate silently treats the foreign amount as USD (`convertToUsd`).

**Period loading** — FTC remaining across open periods uses `src/engine/loading.ts` (`manual` | `linear` | `front_end` | `back_end`), not `forecast.ts`. Front-end weight is `1.4 - t*0.8`; back-end is `0.6 + t*0.8`; linear is equal.

**Accruals** — period-end unbilled cost from subcontracts (earned − invoiced), PO commitment gaps, pending invoices, and manual/timesheet adjustments. WBS rollup shows posted actuals + open accruals = economic actuals.

`accruedCostForWbs` rolls **the queried account and its descendants only** (`WBS` or `WBS.*`) for `reviewed`/`posted` entries. It does **not** pull ancestor bookings. PO accruals are booked on `P.04`; attributing that parent line to every child used to double-count it across sibling subtrees (`src/engine/accruals.ts`). `incurredForRow` is different: open (not posted/reversed) accruals on that **exact** WBS + `actualsToDate`.

Cost sheet EAC and approved changes sync from registers.

Monte Carlo (N=2000, `Math.random()` triangular draws) in **Cost & forecast → What-if** reports P10/P50/P90, histogram, tornado, and CDF (`src/engine/scenario.ts`). Not a seeded RNG.

## Ingestion posting

Contractor extractions post through `APPLY_APPROVED_EXTRACTIONS` (`src/engine/ingestionPosting.ts`):

- Dual-approved, not-yet-applied values only (`cost` | `forecast` | `change`)
- Cost/forecast: **last** approved value per WBS in queue order (absolute contractor-report semantics)
- Change: every approved value, additive, with its own ledger row (`CHG-ING-{valueId}`)
- Effects on the owning control account: cost → set `commitments`; forecast → set `eac`; change → increment `eac`
- Unmapped WBS is skipped (`skippedUnmapped`); empty/locked apply is a silent no-op

`SET_VALUES` is **not** period-locked. If a posted value loses approval or its financial fields change, `applyValuesUpdate` reverses the active posting (restore prior commitments/EAC, or subtract an increment) then persists the sanitized list.

`LOCK_REPORTING_PERIOD` is rejected on the **server** (400) while approved extractions are still pending apply. The client reducer swallows that guard offline.

## Progress & cost structure

**Rules of credit** — configurable step templates (engineering drawings, piping install, equipment setting, rotating procurement). Assignments on deliverables, work fronts, and WBS rows drive earned % in phase workspaces and EVM earned value.

**Long-lead items** — dedicated register with lead time, criticality, required vs forecast on-site dates, PO linkage, and expediting milestone context.

**Cost structure** — CBS hierarchy with direct/indirect nature, TECOP/NTR categories, burden rules, and loaded-budget view tied to cost sheet control accounts.

**ISO 19008 SCCS** — workspace at `/cost-structure/sccs`. Cost rows and extracted values get a composite `PBS.SAB.COR` (e.g. `AAC.KD.BP`):

- **PBS** from longest-prefix WBS match (`defaultWbsPbsRules`)
- **SAB** from phase, or extraction category if no phase
- **COR** from CBS prefix
- `source: 'manual'` assignments are never overwritten by mapping
- Rollups and CSV export use **control accounts only** (`parentId === null`), same grain as EVM/forecast

Reference tables: `src/data/sccs.ts` (facets) + `src/data/sccsMappings.ts` (rules). Engine: `src/engine/sccs.ts`. The tables are a representative ISO 19008 subset, not the full annex.

## Governance & reporting

**Portfolio compare** — side-by-side BAC, EAC, CPI/SPI, open changes/risks, and forecast approval status across seeded portfolio projects (active project syncs from live state). Server policy in `portfolioService.ts` is hardcoded (CPI warn 0.92, $5M open-change cap) and is not a configurable portfolio API.

**Forecast approval** — draft monthly package from forecast engine → submit → approve/reject with workflow trail; approved packages lock reporting context. Server-enforced in `workflowEngine.ts`.

**Change register workflow** — raise change requests in-app, submit for approval, approve/reject with step-by-step approval history per CO. Also server-enforced.

**Team reports** — CSV packs by audience (cost summary, change register, forecast status, EVM snapshot, audit activity) for team consumption. Close-pack JSON omits the `forecast_movement` template even though it exists in `teamReportTemplates`.

**Audit trail** — two surfaces:

1. In-app `state.auditLog` (capped at 100, part of the project blob) — what Audit Trail and `/audit/:entryId` render
2. Append-only JSONL at `GET /api/projects/:id/audit` (`server/data/audit`) — SHA-256 of each record plus `prevHash`. Not HMAC-keyed today despite `AUDIT_HMAC_SECRET` in `.env.example`. The SPA does not fetch this endpoint.

**UI shell** — dark sidebar + light canvas. Tokens live in `src/design-tokens.css` (`data-accent` on `<html>`: `signal-blue` \| `petrol` \| `amber` \| `navy-coral`); layout restyle in `src/design-overrides.css`. One `AppSidebar` drives navigation and monthly-close progress (`evaluateMonthlyClose`). HTML mocks in `design-handoff/` are design reference, not runtime code.

## WBS CSV format

```csv
wbs,parentWbs,description,costType,phase,discipline,originalBudget,currency
A.01,,Process Area A,CAPEX,Engineering,Mechanical,84000000,USD
```

## Scope limits (v1)

- Active project is single-project at a time; portfolio compare shows seeded benchmark projects alongside the live one
- Persistence is either JSON file or PostgreSQL (set `DATABASE_URL`); project state is stored as a versioned JSONB blob in Postgres today — splitting cost sheet / registers into relational tables is the next enterprise step
- Baseline snapshots and audit log are written to the filesystem under `server/data/baselines` and `server/data/audit`; migrating both into Postgres tables is tracked as a follow-up for enterprise-grade versioning
- Auth: password login at `POST /api/platform/auth/login`, optional OIDC **token exchange** at `POST /api/platform/auth/oidc` (`OIDC_ISSUER` + `OIDC_CLIENT_ID`). Demo `/auth/token` and `x-pc-role` are gated behind `DEMO_AUTH` (forced off in production). Under `npm run dev`, `DEMO_AUTH` is read from **`server/.env`**; the repo-root copy only feeds Vite. With no `DEMO_AUTH` set, the server enables demo auth in `NODE_ENV=development` only. Per-project RBAC: `server/src/auth`.
- Item detail (`/item/:type/:id`) only resolves `change`, `risk`, and `wbs`. Offline `switchProject` is a no-op; logout keeps the `project-controls-platform-v2` blob.
- Period lock silently no-ops `SET_COST_SHEET`, `SYNC_COMMITMENTS`, and `APPLY_APPROVED_EXTRACTIONS` only. `SET_VALUES` still mutates extractions (and can reverse postings).
- Integrations use simulated handshake/sync (configure endpoints, no live OAuth)
- No P6/SAP/EcoSys live API feeds
- Monte Carlo is AACE-aligned but not a substitute for specialist risk consultancy tools (`src/engine/scenario.ts` uses `Math.random()`, not a seeded RNG)

## Reset demo data

Use **Reset demo** in the top bar to restore seeded state and clear saved local data.
