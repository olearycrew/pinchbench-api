# AGENTS.md

## Purpose
PinchBench API is the backend at https://api.pinchbench.com. It receives benchmark results from the skill runner, stores them in Cloudflare D1, and serves leaderboard/submission data to the frontend.

## System Architecture
- pinchbench-skill (github.com/olearycrew/pinchbench-skill): runs benchmarks, uploads results to this API
- pinchbench-api (this repo, api.pinchbench.com): stores all data, serves public API and admin UI
- pinchbench-leaderboard (pinchbench.com): Next.js frontend that reads from this API

## Tech Stack
- TypeScript, Hono web framework
- Cloudflare Workers (runtime) + Cloudflare D1 (SQLite database, binding: prod_pinchbench)
- Cloudflare Access (Zero Trust) for admin auth
- Deployed via Wrangler
- Bun as package manager

## Key Files
- `src/index.ts` — app entry point, middleware, CORS, cron handler
- `src/routes/` — one file per route group, each exports a `register*Routes(app)` function
  - `results.ts` — POST /api/results (benchmark submission intake)
  - `leaderboard.ts` — GET /api/leaderboard, /api/models, /api/stats
  - `submissions.ts` — GET /api/submissions, /api/submissions/:id, /api/me/submissions, /api/model-submissions
  - `register.ts` — POST /api/register (token issuance)
  - `admin.ts` — /admin/* routes (protected)
  - `benchmarkVersions.ts`, `providers.ts`
- `src/utils/` — shared helpers (adminAuth, security, query, models)
- `src/types.ts` — all TypeScript types including Bindings
- `src/templates/adminHtml.ts` — inline HTML/JS admin dashboard (~28KB)
- `schema.sql` — DB schema source of truth
- `migrations/` — date-prefixed SQL migration files

## Public API Endpoints
- `POST /api/register` — issues a new API token
- `POST /api/results` — submit benchmark results (requires `X-PinchBench-Token` header)
- `GET /api/leaderboard` — best scores by model (`?version=`, `?verified=`, `?provider=`, `?limit=`)
- `GET /api/submissions` — paginated list (`?model=`, `?verified=`, `?sort=`, `?version=`)
- `GET /api/submissions/:id` — full submission detail with task breakdown, rank, percentile
- `GET /api/model-submissions` — all runs for a model (`?model=`)
- `GET /api/me/submissions` — authenticated user's own submissions
- `GET /api/models`, `/api/stats`, `/api/providers`, `/api/providers/:provider/models`
- `GET /api/benchmark_versions`, `/api/benchmark_versions/latest`

## Admin Section (/admin/*)
Protected by Cloudflare Access JWT middleware (`src/utils/adminAuth.ts`). Used by the system owner to manage the platform.
- `GET /admin` — HTML dashboard (`src/templates/adminHtml.ts`)
- `GET/PUT /admin/api/versions/:id` — manage benchmark versions (toggle current/hidden)
- `GET/DELETE /admin/api/submissions/:id` — view and delete submissions
- `GET /admin/api/tokens` — view tokens with submission counts
- `POST /admin/api/tokens/:id/confirm|unconfirm` — manually claim/revoke tokens
- Dev bypass: set `CF_ACCESS_BYPASS=true` (done automatically via `npm run dev`)

## Auth Patterns
- Public API: `X-PinchBench-Token` header → `getAuthToken(c)` → `hashToken()` → lookup in `tokens` table (tokens stored as SHA-256 hashes only)
- Admin: Cloudflare Access JWT in `CF-Access-JWT-Assertion` header → `adminAuthMiddleware` → `getAdminUser(c)`

## Database Patterns
- Always use parameterized queries: `.prepare().bind(...).run()/.first()/.all()` — never string interpolate
- `tasks`, `usage_summary`, `metadata` columns are JSON strings: `JSON.stringify()` on write, `JSON.parse()` on read
- Schema changes: update `schema.sql` AND add a new migration file in `migrations/` with date prefix
- Benchmark version filtering: always use `resolveBenchmarkVersions(c)` + `appendBenchmarkVersionFilter()` from `src/utils/query.ts`

## Adding Routes
Add a new file in `src/routes/`, export a `register*Routes(app)` function, import and call it in `src/index.ts`. New Cloudflare bindings must be added to both `wrangler.jsonc` and `src/types.ts` `Bindings` type, then run `npm run cf-typegen`.

## Local Dev
- `npm run dev` — starts local dev server with `CF_ACCESS_BYPASS=true`
- D1 is configured with `remote: true` — local dev reads from the PRODUCTION database, be careful with writes
