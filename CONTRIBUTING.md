# Contributing

## Local setup

```bash
npm install
npm install --prefix server
cp .env.example .env
cp .env.example server/.env   # tsx (`npm run dev`) reads this file, not the repo-root copy
npm run dev                   # client (5173) + API (3001)
```

`loadRootEnvFile()` (`server/src/config/loadEnv.ts`) does **not** always read the repo-root `.env`:

| How you start the API | `import.meta.url` lives in | `.env` loaded |
|---|---|---|
| `npm run dev` / `tsx watch src/index.ts` | `server/src/config/` | **`server/.env`** (`../..` from that file) |
| Bundled `node server/dist/index.js` | `server/dist/` | **repo-root `.env`** |

Vite still loads repo-root `.env` for `VITE_*`. Copying `.env.example` only to the repo root turns the **client** demo picker off (`VITE_DEMO_AUTH=false`) while the **tsx server** never sees `DEMO_AUTH=false` and, in `NODE_ENV=development`, demo auth stays **on**. Put the same file at `server/.env` (or export `DEMO_AUTH` in the shell) so both sides match.

Sign in at the login screen with `ADMIN_EMAIL` / `ADMIN_PASSWORD` (defaults `admin@example.com` / `change-me-strong-password`) when demo auth is off.

For credential-free local demos, set **both** in the file each process actually loads:

```bash
VITE_DEMO_AUTH=true   # client: role switcher + x-pc-role fallback (repo-root `.env`)
DEMO_AUTH=true        # server: accept demo header + POST /api/platform/auth/token (`server/.env` under tsx)
```

Never enable either flag in production (`NODE_ENV=production` hard-disables `DEMO_AUTH` and refuses to boot if it is `true`).

Frontend-only (no API, `localStorage` persistence):

```bash
npm run dev:client
```

## Checks before opening a PR

Run these and keep them green:

```bash
npm run build                       # client typecheck (tsc) + vite build
npm test                            # client/engine unit tests (vitest)
npm run build --prefix server       # server bundle + typecheck
DEMO_AUTH=true npm test --prefix server   # server unit/route tests
npm run test:e2e                    # Playwright (set DEMO_AUTH=true)
```

CI (`.github/workflows/ci.yml`) runs the same client, server, and e2e jobs, plus a dependency audit and a production Docker build. All must pass.

## Conventions

- TypeScript throughout; prefer small, focused modules and pure functions in `src/engine/*` (unit-tested).
- All server state mutations go through dispatched `ProjectAction`s validated server-side; never bypass the reducer.
- Add or update tests with behavior changes. New API routes need at least one route test; new engine logic needs unit tests.
- Don't commit secrets or runtime data (`.env`, `server/data/*` are gitignored).

## Branching & review

Work on a feature branch, open a PR against `master`, ensure CI is green, and get review before merge. Use clear, conventional commit messages.

HTTP surface: `API.md`. Ops: `DEPLOYMENT.md`.

## Client sync (connected vs offline)

`src/store/projectStore.tsx` is the source of truth for how the SPA talks to the API.

| Mode | What dispatch does | Persistence |
|---|---|---|
| Connected (`backendRef === true`) | Queue `POST .../actions`, then `hydrate` the response. **No optimistic local apply.** | Server only. The `localStorage` writer is skipped. |
| Offline (API unreachable at bootstrap) | `baseDispatch` immediately | `project-controls-platform-v2` (`schemaVersion = 2`) |
| Auth required (API up, no session) | Login screen | Nothing written |

Reconnect / password / SSO / demo login all call `connectBackend()`, which **replaces** in-memory state with `GET` of the active project. Offline edits are not merged.

Other constraints:

- `switchProject` is a **no-op** while offline.
- `logout` clears `pc-token` / `pc-role` / `pc-user` / `pc-expires-at` only. The v2 project blob and any `pc-saved-filters:*` keys stay.
- ErrorBoundary “Reset local data” removes **only** `project-controls-platform-v2`.
- `If-Match` is sent solely from `dispatchAction`. `activateProject` / `resetProject` do not send it.
- `useProjectRole` reads `currentUser.role`. Unknown/absent values become **`cost_controller`** (so `canEdit` is true). Editing `localStorage['pc-role']` alone does not change that hook.
- `canPerformAction` in `useProjectRole.ts` is unused; server `actionPolicy.ts` is what actually gates POST `/actions`.
- Audit Trail / `/audit/:entryId` read `state.auditLog`. The JSONL chain is only `GET /api/projects/:id/audit`.
- Demo chrome vs headers vs auto-mint are **three switches**: Vite DEV always shows the picker; `VITE_DEMO_AUTH=true` is what sends `x-pc-role`; server `DEMO_AUTH` is what accepts `/token` and auto-mints on bootstrap.

### Offline persistence keys

Only the connected-offline fallback writes the project blob. Auth keys are independent.

| Key | Written by | Cleared by |
|---|---|---|
| `project-controls-platform-v2` | `saveProjectState` (offline dispatch only). Envelope `{ schemaVersion: 2, state }`. | ErrorBoundary “Reset local data”; `clearProjectState` / **Reset demo**. **Not** logout. |
| `pc-token` `pc-role` `pc-user` `pc-expires-at` | `src/api/client.ts` on login / demo `/token` | `logout` only |
| `pc-saved-filters:${scope}` | `useSavedFilters` local fallback | Never on logout. Hook is unused by views today. |

`loadProjectState` **discards** the blob when `schemaVersion !== 2` or `state` is missing, then returns seed. When the version matches, it still **shallow-merges** `parsed` onto `createSeedState()` (nested objects like `settings.fx` / `reportingPeriod` are merged; arrays replace or fall back). A v2 blob with a stale nested shape is not a hard reject.

Do not bump `schemaVersion` without accepting that every offline client will snap back to seed.

## SPA routes

`src/routes/viewPaths.ts` is the workspace map used by the sidebar, command palette, and monthly-close steps. `App.tsx` also special-cases extra paths that are **not** `NavView`s.

| Path | Source | View |
|---|---|---|
| `/` | `main.tsx` | Redirect → `/close` |
| `/close` | extra | Guided monthly close |
| `/dashboard` | viewPaths | Command Center |
| `/portfolio` | viewPaths | Portfolio compare |
| `/basis` `/wbs` `/cost-structure` `/cost-structure/sccs` | viewPaths | Estimate / CBS / ISO 19008 SCCS |
| `/accruals` `/cost-sheet` `/contingency` `/forecast` `/forecast/approval` `/forecast/what-if` | viewPaths | Monthly control cycle + what-if |
| `/vowd/rules-of-credit` `/vowd/evm` `/vowd/predictive` | viewPaths | VOWD |
| `/commitments/long-lead` `/commitments/procurement` `/commitments/forex` | viewPaths | Commitments |
| `/changes` `/risks` `/opportunities` `/decisions` | viewPaths | Change & risk board |
| `/epc/engineering` `/epc/construction` `/epc/commissioning` | viewPaths | EPC |
| `/issues` `/claims` `/actions` `/lessons` | viewPaths | Logs |
| `/reports` `/audit` | viewPaths | Team reports / Audit Trail (`state.auditLog`) |
| `/submissions/*` | viewPaths | Ingestion / review / validation / lineage |
| `/admin/integrations` `/admin/governance` `/admin/engineering-intel` `/admin/model-intel` `/admin/reality` `/admin/strategy` | viewPaths | Platform admin + intel (seed/demo) |
| `/logs` | extra | Cost-control logs |
| `/admin/pmo` `/admin/workflows` | extra | PMO dashboard / workflow admin |
| `/exports` | extra | Export centre |
| `/item/:type/:id` | extra | Raw JSON for `change` \| `risk` \| `wbs` only |
| `/audit/:entryId` | extra | In-state audit drill-down |

Unknown paths fall through to the Command Center (`activeView === 'dashboard'`). Add a `NavView` + `viewPaths` entry **and** a lazy import in `App.tsx` for new workspaces.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Demo picker still visible with `VITE_DEMO_AUTH=false` | Vite **DEV** chrome is on (`import.meta.env.DEV`) | `App.tsx` sets `clientDemoAuth = VITE_DEMO_AUTH === 'true' \|\| import.meta.env.DEV`. `npm run dev` / `dev:client` always show the login demo picker and topbar role switcher. A production `vite build` hides them unless `VITE_DEMO_AUTH=true`. Switching role calls `POST /auth/token` — **404** if server `DEMO_AUTH` is off. |
| Signed in as cost_controller with no login click | Auto `/token` mint | When `GET /auth/config` reports `demoAuthEnabled`, bootstrap calls `signIn(pc-role \|\| cost_controller)` if `pc-token` is missing (`projectStore.tsx`). |
| Login screen, demo picker missing **in a production client build** | `VITE_DEMO_AUTH=false` and `import.meta.env.DEV` is false | Sign in with bootstrap admin, **or** set `VITE_DEMO_AUTH=true` (repo-root) **and** `DEMO_AUTH=true` (`server/.env` under tsx) and restart both processes. |
| Client demo off, `/token` still works | tsx did not load repo-root `.env` | Copy `.env` to `server/.env`, or export `DEMO_AUTH=false` in the shell. |
| `401` / demo `/token` returns 404 | Server demo auth off | `DEMO_AUTH=true` is a **server** env var. `VITE_*` only affects the client. |
| Client talks to the wrong port | Harness set `PORT` | Vite uses `PORT` (default 5173). The API uses `API_PORT` then `PORT` (default 3001). If something injects `PORT`, set `API_PORT=3001` so the API does not collide. |
| Cannot open the SPA from another machine | Vite binds loopback | `npm run dev:client` is `vite --host 127.0.0.1`. Playwright `baseURL` is `http://127.0.0.1:5173`. Use SSH tunnel or drop `--host 127.0.0.1` only for local LAN demos. |
| `/api` 502 in Vite even though API_PORT is set | Proxy target is hardcoded | `vite.config.ts` always proxies `/api` → `http://localhost:3001`, not `API_PORT`. Keep the API on 3001 or change the proxy. |
| `JWT_SECRET must be at least 16 characters` | Short secret in `.env` | Use `openssl rand -hex 32`. In production the server also refuses to boot with no secret. Unset `JWT_SECRET` in **dev** falls back to a source-committed secret (`jwt.ts`) — do not rely on that outside local toys. |
| `JWT_ISSUER` / `SESSION_TTL_SEC` in `.env` ignored | Captured at **import time** | `JWT_ISSUER` (`jwt.ts`), `SESSION_TTL_SEC` (`auth.ts`), `DATABASE_PATH`, `USERS_PATH`, and `BCRYPT_ROUNDS` are read when the module first loads — **before** `loadRootEnvFile()`. Export them in the shell (or Compose) so they exist before Node starts. `JWT_SECRET` is read later in `getJwtSecret()` and does pick up the file. |
| Server tests / e2e hang on login | Demo auth off in that process | `DEMO_AUTH=true npm test --prefix server` and `DEMO_AUTH=true npm run test:e2e` (CI already sets this). Playwright has **no login spec** — it hits routes directly and needs demo auth. |
| `409` after an edit | Another write incremented `version` | Expected. The UI reloads server state; re-apply the change. Send `If-Match` on `POST .../actions`. Omitting `If-Match` **skips** the version check. |
| Edits feel laggy / flash after save | Connected dispatch is not optimistic | Wait for the POST. Do not add a second local `baseDispatch` unless you also handle 409 rollback. |
| Offline edits vanished after login | `connectBackend` hydrates from the API | There is no merge. Copy values out before reconnecting, or stay on `npm run dev:client`. |
| Cost sheet / commitments / apply-extractions “do nothing” | Period is locked | Reducer returns prior state with no error for those three types. `SET_VALUES` still runs. |
| Cannot lock the period (API 400) | Approved extractions not yet applied | Server `validateProjectAction` rejects `LOCK_REPORTING_PERIOD` while `pendingApplyCount > 0`. Offline, the reducer swallows the throw (silent no-op). |
| Extraction apply did nothing | Locked, empty batch, or unmapped WBS | Last cost/forecast per WBS wins; unmapped rows increment `skippedUnmapped` and are skipped. |
| `SET_VALUES` undid a posted extraction | Dual approval lost or financial fields changed | `applyValuesUpdate` reverses the active posting, then persists values. Not blocked by period lock. |
| Production-like `npm start` dies immediately | Missing `DATABASE_URL` | JSON file store is **dev-only**. Production fail-fast requires Postgres. |
| Empty UI after a crash loop | Corrupt `localStorage` project blob | Error boundary “Reset local data” only clears `project-controls-platform-v2`. Auth keys (`pc-token`, `pc-role`, …) stay. Or **Reset demo** in the top bar. |
| Webhook `401` locally | No `WEBHOOK_SECRET` **and** you sent a bad signature | Dev allows unsigned webhooks only when **no** secret is configured. If a secret is set, `x-webhook-signature` must be HMAC-SHA256 of the raw body. |
| SSO button missing though OIDC is on | Client URL not set | Server OIDC is `OIDC_ISSUER` + `OIDC_CLIENT_ID`. The login button also needs `VITE_OIDC_LOGIN_URL`. `OIDC_CLIENT_SECRET` is unused (token-exchange verifies the ID token against JWKS). |
| `/close` step stuck with no blocker about owner | `preparedBy` empty | Baseline `done` requires `scope` + `methodology` + `preparedBy` + ≥1 control account, but the blocker list omits the owner. Fill Basis of Estimate “prepared by”. |
| Change step complete while draft COs remain | Only board-queue statuses block | `submitted` / `under_review` are the gate. `draft`, `pending`, and `withdrawn` do not keep the step open. |
| Reports step green with no export | Approved forecast short-circuits it | `generatedTeamReports.length > 0` **or** any package `approved`. Generate a pack only if you need the artifact. |
| Sidebar still blocked after fixing a step | Sequential UI gate | Later steps stay `blocked` until every prior step is `complete`. This does not reject reducer actions. |
| `checklistKeys` / `monthlyClose.status` missing | Never persisted | Close progress is derived (`evaluateMonthlyClose`). Config statuses in `workflowConfig.ts` and `checklistKeys` on the step objects are unused. |

`loadRootEnvFile()` does not override variables already in the environment. Changes to `.env` need a server restart; Vite picks up `VITE_*` on client restart.

## Architecture notes for contributors

- Shared domain lives in `src/engine/*` and `src/store/projectReducer.ts` — imported by both the SPA fallback and the server.
- Financial totals use **control accounts only** (`parentId === null`). See `MILESTONE-TRUST.md`.
- Accrual WBS rollup is descendant-only; do not “fix” it to match parent codes bidirectionally (`src/engine/accruals.ts`). `incurredForRow` uses **open** accruals on that exact WBS only (no descendant rollup, excludes `posted`/`reversed`) — it is not a second name for `accruedCostForWbs`.
- Forecast EAC allocates FX stress and **net** (open-threat − open-opportunity) exposure **equally** across non-reserve control accounts (`src/engine/forecast.ts`). Period loading curves (`linear` / `front_end` / `back_end`) live in `src/engine/loading.ts`, not `forecast.ts`.
- `workflowEngine.ts` asserts **forecast** and **change** transitions only. Monthly-close progress in the sidebar is `monthlyCloseProgress.ts` (UI, sequential, derived). Baseline/monthly-close rows in `workflowConfig.ts` are not server-enforced and those monthly-close statuses are not stored on the project blob. Completion predicates: `MILESTONE-TRUST.md`.
- New views: add a `NavView` + path in `src/routes/viewPaths.ts` and `src/data/navigationModel.ts`, lazy-load from `App.tsx`. Extra routes that are **not** in `viewPaths`: `/logs`, `/admin/pmo`, `/admin/workflows`, `/exports`, `/close`, `/item/:type/:id` (change/risk/wbs only).
- Saved filters: `useSavedFilters` POSTs without `shared: true` and falls back to `localStorage` key `pc-saved-filters:${scope}` when the API fails. No view currently imports the hook.
- `src/api/client.ts` wraps health, auth, projects, compute, close-pack, filters, portfolio, workflows. It has **no** helpers for audit, baselines, export-jobs, user admin, roles, or integrations — use `API.md` / curl. `If-Match` is sent only from `dispatchAction`.
- Design tokens: `src/design-tokens.css` + `src/design-overrides.css`. Accent is `data-accent` on `<html>`. Do not duplicate sidebar markup — use `AppSidebar`.
