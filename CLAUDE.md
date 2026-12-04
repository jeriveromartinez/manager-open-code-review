<!-- GSD:project-start source:PROJECT.md -->
## Project

**QA Control Center — Estabilización de cobertura**

QA Control Center es un revisor automático de pull requests auto-hospedado: recibe PRs de GitHub vía webhook o polling, los encola en PostgreSQL y los revisa con el motor nativo `ocr`, publicando hallazgos, comentarios y un check run en GitHub. Una misma instancia gestiona repositorios de varias cuentas y organizaciones, con políticas de revisión por equipo y un panel Vue en vivo.

Este milestone no añade producto nuevo: estabiliza el sistema para que OCR revise de forma eficaz **todos** los PRs que se le asignan, a un volumen objetivo de más de 200 PRs/día.

**Core Value:** Todo PR asignado termina en `succeeded` con cobertura completa de sus archivos revisables; ningún archivo requerido queda sin revisar por un fallo operativo del sistema.

### Constraints

- **Compatibilidad de datos**: migraciones compatibles hacia atrás; no romper datos existentes.
- **Deploy**: respetar el despliegue actual en contenedores (`app`, `worker`, `monitor`, `postgres`) y sus volúmenes.
- **API y panel**: el contrato actual no se rompe; cambios aditivos permitidos.
- **Motor OCR**: se permite actualizar o parchear `ocr` como parte del milestone.
- **Alcance de cobertura**: solo son aceptables huecos irrecuperables (binario, borrado, submódulo, sin soporte), nunca huecos por fallo del proveedor o del worker.
- **Observabilidad**: la señal de éxito es la existente (dashboard QA), sin depender de una plataforma nueva.
<!-- GSD:project-end -->

<!-- GSD:stack-start source:codebase/STACK.md -->
## Technology Stack

## Languages
- Go 1.27.3 - Entire backend, CLI commands, worker, monitor, migrations runner (`go.mod` module `github.com/jeriveromartinez/qa-control-center`)
- TypeScript 6.0.3 (strict, ES2022) - Vue SPA in `web/src/`
- Vue Single File Components - UI templates and styles (`web/src/**/*.vue`)
- SQL (PostgreSQL 17 dialect) - 39 embedded goose migrations in `internal/store/migrations/`
- POSIX shell - deployment, backup and restore scripts in `deploy/*.sh`
## Runtime
- Go single binary `qa` with subcommands `serve`, `worker`, `migrate`, `monitor`, `healthcheck` (`cmd/qa/main.go`)
- Optional benchmark CLI `reviewbench` (`cmd/reviewbench/main.go`)
- Node.js 24 - build stage for the SPA; runtime for the worker image because `ocr` and `opencode` are Node CLIs (`deploy/Dockerfile`)
- PostgreSQL 17 - state, River job queue and `LISTEN/NOTIFY` events (`deploy/docker-compose.yml`)
- Go modules - `go.mod`, `go.sum` (lockfile present)
- npm - `web/package.json`, `web/package-lock.json` (lockfile present)
## Frameworks
- `github.com/go-chi/chi/v5` v5.5.0 - HTTP router and API composition (`internal/api/router.go`)
- `gorm.io/gorm` v1.31.2 + `gorm.io/driver/postgres` v1.6.3 - data access on top of a shared pgx pool (`internal/store/store.go`)
- `github.com/jackc/pgx/v5` v5.13.0 - PostgreSQL pool, `LISTEN/NOTIFY`, shared by GORM, goose and River
- `github.com/pressly/goose/v3` v3.30.1 - embedded SQL migrations (`internal/store/store.go`, `internal/store/migrations/`)
- `github.com/riverqueue/river` v0.51.2 - PostgreSQL-backed job queues: `control`, `review`, `publish`, `llm_health` (`internal/jobs/jobs.go`)
- `github.com/google/go-github/v93` v93.0.0 - GitHub REST client (`internal/github/`)
- `github.com/bradleyfalzon/ghinstallation/v2` v2.19.0 - GitHub App JWT and installation tokens (`internal/github/app.go`, `internal/github/token.go`)
- `go.yaml.in/yaml/v3` v3.0.6 - YAML parsing for per-repository review rules
- Standard library `crypto/aes` + `cipher.GCM` - AES-256-GCM secret encryption (`internal/crypto/box.go`)
- Vue 3.5.45 - SPA (`web/src/App.vue`, `web/src/main.ts`)
- Vue Router 4.6.5 - routes in `web/src/router.ts`
- Pinia 4.1.0 - stores in `web/src/stores/` (`live.ts`, `prs.ts`, `session.ts`)
- Vite 8.3.8 - dev server and production bundling (`web/vite.config.ts`)
- vue-tsc 3.3.14 - type checking during `npm run build`
- Go standard `testing` package - `*_test.go` beside every package
- `github.com/testcontainers/testcontainers-go` v0.45.0 + postgres module - real PostgreSQL 17 in tests (`internal/testutil/pg.go`)
- Vitest 5.1.1 - unit tests for the SPA (`web/package.json`, config in `web/vite.config.ts`)
- `@vue/test-utils` 2.6.0 + jsdom 31.0.1 - Vue component tests
- `Makefile` - `make web` (npm ci + Vite build + copy into `internal/web/dist`), `make build` (Go binary), `make test` (Go + Vitest)
- Multi-stage Docker build (`deploy/Dockerfile`) with targets `app` and `worker`
- Docker Compose v2 (`deploy/docker-compose.yml`)
## Key Dependencies
- `github.com/riverqueue/river` - every asynchronous flow (sync, review, publish, LLM health) is a River job; losing it stops the pipeline
- `github.com/google/go-github/v93` + `ghinstallation` - all GitHub reads and writes depend on these versions
- `github.com/jackc/pgx/v5` - single pool shared by GORM, goose, River and the event broker
- `@alibaba-group/open-code-review` (`ocr`) 1.14.1 - external review engine invoked by the worker
- `opencode-ai` (`opencode`) 1.19.0 - fallback engine for LLM health probes
- `github.com/testcontainers/testcontainers-go` - requires Docker for integration tests unless `TESTCONTAINERS_ALLOW_SKIP=1`
- `deploy/backup.sh` / `deploy/restore.sh` - `pg_dump`/`pg_restore` custom-format backups
- `cloudflare/cloudflared:latest` - optional public ingress (`tunnel` profile)
- `bubblewrap` + Go toolchain inside the worker image - sandboxed differential test evidence (`internal/review/differential.go`)
## Configuration
- Runtime config loaded in `internal/config/config.go`:
- All other settings (listen address, reconciliation, review, worker, alerts, backups) are seeded from defaults and overridden by the `app_settings` table; legacy `QA_*` env vars are ignored with a startup warning (`config.LegacyEnvKeys`)
- `deploy/.env` exists and is gitignored; contents are environment-specific and were not inspected
- `web/vite.config.ts` - dev proxy for `/api`, `/auth`, `/setup`, `/webhooks` to `http://localhost:8080`; Vitest `jsdom` + globals
- `web/tsconfig.json` - `strict`, `noUnusedLocals`, `noUnusedParameters`, `noEmit`, `verbatimModuleSyntax`
- `deploy/Dockerfile` - Node 24 build stage, Go 1.27 build stage, `node:24-trixie-slim` worker runtime, `debian:bookworm-slim` app runtime
## Platform Requirements
- Go 1.27+ toolchain
- Node.js 24+ and npm
- Docker (required by testcontainers for database tests; `TESTCONTAINERS_ALLOW_SKIP=1` opts out)
- `git` on PATH for review tests and local worker runs
- Docker Compose v2 on Linux
- PostgreSQL 17 container or compatible server
- Worker container must run with `security_opt: seccomp=unconfined` for bubblewrap user namespaces; `stop_grace_period: 90s` for graceful drain
- Ports: `8080` (app), `9090` (worker health/metrics), optional `127.0.0.1:2000` (cloudflared metrics)
- OpenSSL to generate the two 32-byte keys
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

## Naming Patterns
- One package per directory, lowercase, no underscores: `store`, `reviewbench`, `llmmodels`, `testutil`.
- Package comments appear on the first file that needs one, e.g. `internal/api/router.go`, `internal/testutil/pg.go`.
- Exported identifiers use PascalCase with uppercase initialisms: `PRView`, `HeadSHA`, `ReviewRun`, `LLMProfile`, `QASummary`, `RunPhaseRecovering` in `internal/store/models.go`.
- Unexported identifiers use camelCase: `prDTO`, `severityCountsDTO`, `lockPullRequest`, `syncExisting` in `internal/api/handlers.go` and `internal/store/prs.go`.
- Methods use verb-first names: `UpsertInstallation`, `ListTeams`, `RecordHumanVerdict`, `ReconcileQueuedRuns`, `EnqueuePending`, `ApplyAutoTriage`.
- Constructors are `NewX` / `Open` / `Load`: `NewRouter`, `NewBox`, `NewPGPublisher`, `Open` in `internal/store/store.go`, `Load` in `internal/config/config.go`.
- Interfaces are named for the capability or role: `HealthEnqueuer`, `ReviewRetrier`, `FindingsPublisher`, `Enqueuer` in `internal/api/router.go` and `internal/jobs/jobs.go`.
- Receivers are one letter and consistent per type: `s` for `*server`, `r` for request/runner, `s` for `*Store`, `a` for `*Auth`, `f` for test fixtures.
- Constants use PascalCase and are grouped in `const` blocks with comments: `internal/store/models.go`. String values are stable external identifiers (`queued`, `changes_requested`, `head_moved`), not display prose.
- Function names read as `TestSubjectBehaviour`, no underscores: `TestPRsEndpointFiltersByTeam`, `TestPolicyRefusesUnhealthyProfile`, `TestAgentCreateEnqueuesHealth`.
- Helpers use `newXFixture`, `assertX`, `wantX`, `mustX`: `newAPIFixture` in `internal/api/api_test.go`, `assertStatus` in `internal/api/api_test.go`, `mustCreateRunTest` in `internal/review/run_test.go`.
- Components and views are PascalCase `.vue`: `web/src/components/PrCard.vue`, `web/src/views/DashboardView.vue`.
- Plain TypeScript modules are camelCase: `qaQueue.ts`, `runPhase.ts`, `llmPlatforms.ts`, `leadPanel.ts`.
- Pinia stores are `useXStore` in `web/src/stores/` (`usePrsStore`, `useSessionStore`, `useLiveStore`).
- Composables are `useX` in `web/src/composables/` (`useListFilters`, `useLiveRefresh`).
- Types and string unions are PascalCase: `QAStatus`, `PRView`, `ReviewCoverage`, `BucketFilter` in `web/src/api.ts` and `web/src/stores/prs.ts`.
- Payload fields keep the backend's snake_case (`author_login`, `qa_status`, `open_findings`, `head_sha`) so no mapping layer is needed: `web/src/api.ts`.
- BEM-style blocks with `block__element--modifier`: `.pr-card__link`, `.shell__bar`, `.badge--bad`, `.tile--alert` in `web/src/styles.css` and scoped blocks.
- Design tokens are CSS custom properties with kebab-case names: `--font-display`, `--surface-2`, `--accent-soft`, `--space-4`, `--radius-md` in `web/src/styles.css`.
## Code Style
- gofmt layout (tabs, standard spacing). There is no `golangci-lint`, `.editorconfig`, or lint config in the repository.
- Imports are grouped into three blocks separated by blank lines: standard library, third-party, then the module path `github.com/jeriveromartinez/qa-control-center/...`. See `internal/store/store.go`, `cmd/qa/main.go`, `internal/api/router.go`.
- `gofmt`/`go vet` are not wired into `Makefile` or CI; run them manually.
- No ESLint, Prettier, or Biome configuration exists.
- The established style is single quotes, no semicolons, two-space indentation, trailing commas in multiline literals and parameter lists. Follow the surrounding file; examples: `web/src/stores/prs.ts`, `web/src/router.ts`, `web/src/composables/useLiveRefresh.ts`.
- TypeScript is strict with `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`, `isolatedModules`, and `verbatimModuleSyntax` (`web/tsconfig.json`). Type-only imports must use `import type`.
- Explicit return types are used on exported and non-trivial functions: `function refresh({ silent = false } = {}): Promise<void>` in `web/src/stores/prs.ts`; `export function formatTokens(value: number): string` in `web/src/tokens.ts`.
- `<script setup lang="ts">` first, `<template>` second, optional `<style scoped>` last. Examples: `web/src/components/PrCard.vue`, `web/src/components/FilterSheet.vue`, `web/src/views/RunsView.vue`.
- Global theme and shared classes live in `web/src/styles.css`; component-local layout lives in `<style scoped>`. There are 15 scoped blocks, including `web/src/components/PrCard.vue` and `web/src/views/AgentsView.vue`.
- Props use type-only `defineProps<{...}>()`; optional defaults use `withDefaults`; emits use type-literal syntax: `defineEmits<{ close: []; clear: [] }>()` in `web/src/components/FilterSheet.vue`.
- Prefer the Composition API with `ref`/`computed`; no Options API usage.
- HTTP DTOs are unexported structs with explicit snake_case `json` tags, kept separate from store models: `prResponse`, `reviewRequestResponse`, `severityCountsResponse` in `internal/api/handlers.go`.
- Conversion helpers are named `<type>DTO`: `prDTO`, `statsDTO`, `severityCountsDTO` in `internal/api/handlers.go`.
- Times crossing the wire are formatted `time.RFC3339` in UTC: `v.StatusSince.UTC().Format(time.RFC3339)` in `internal/api/handlers.go`; nullable times go through `formatTimePtr`.
- Responses are written only through `writeJSON` and `writeAPIError` in `internal/api/handlers.go`.
## Import Organization
- None. All imports are relative; `web/tsconfig.json` defines no `paths`.
## Error Handling
- Wrap with lowercase, action-plus-object context and `%w`: `fmt.Errorf("load pull request %d: %w", id, err)` in `internal/store/prs.go`; `fmt.Errorf("create pgx pool: %w", err)` in `internal/store/store.go`.
- Exported sentinel errors live in the owning package and are matched with `errors.Is` / `errors.As`: `ErrNotFound`, `ErrNoReviewConfig`, `ErrRunLeaseLost` in `internal/store/review.go` and `internal/store/prs.go`; `ErrUnknownProvider` in `internal/llmmodels/llmmodels.go`.
- Typed errors carry retry metadata and are detected with `errors.As`: `ProfileCapacityError`, `CloneTokenStaleError` in `internal/review/run.go`, handled in `internal/jobs/review.go`.
- HTTP handlers map failures to short, low-case messages and status codes via `writeAPIError` (`"list teams"`, `"unauthorized"`, `"forbidden"`), and use `errors.Is(err, gorm.ErrRecordNotFound)` / `store.ErrNotFound` for 404s: `internal/api/handlers.go`, `internal/api/findings.go`.
- Do not swallow errors. `_ =` is reserved for response encoding and non-fatal logging (`_ = json.NewEncoder(w).Encode(value)` in `internal/api/handlers.go`), and non-fatal side effects are logged with `slog.Warn` and intentionally continued (`internal/api/notify.go`, `internal/api/findings.go`).
- `panic` is used only for impossible programmer errors: marshaling flat structs (`internal/review/attempts.go`) and embedding the SPA (`internal/web/embed.go`).
- `ApiError` carries `status` and parsed `payload`; thrown from the single `request<T>` helper in `web/src/api.ts`.
- Status checks use helpers that tolerate any error-like object: `isForbidden`, `isConflict`, `hasStatus` in `web/src/errors.ts`. This is deliberate so test doubles and replaced modules still work.
- Catch blocks coerce unknown errors and fall back to a Spanish user-facing message: `err instanceof Error ? err.message : 'No se pudieron cargar los PRs'` in `web/src/stores/prs.ts`.
- Swallowing is allowed only with an explanatory comment: the 401 path in `web/src/stores/session.ts` and the setup-status fallback in `web/src/router.ts`.
## Logging
- Structured key/value pairs, never interpolated strings: `slog.Error("health check: database unavailable", "error", err)` in `internal/api/handlers.go`.
- Message text is lowercase, no trailing period; keys are snake_case (`run_id`, `profile_id`, `installation_id`, `finding_id`).
- `slog.Info` for state transitions and reconciliations, `slog.Warn` for recoverable side-effect failures, `slog.Error` for failed operations, `slog.Debug` for leader/election details (`internal/jobs/leader.go`).
- Frontend has no logging framework; failures surface as `error` refs and inline UI messages in stores and views.
## Comments
- Comments explain why and record constraints, not what the next line does: the settings lock rationale in `internal/api/router.go`, the cursor rule in `internal/store/models.go`, the scroll-lock follow-up in `web/src/components/FilterSheet.vue`.
- Issue references are common and expected for non-obvious behavior: `(#123)`, `(#138)`, `(#144)`, `(#228)` in `internal/store/models.go` and `internal/review/run.go`.
- Exported Go symbols get doc comments that start with the symbol name and end with a period: `// ListInstallations returns every installation known to the instance.` in `internal/store/prs.go`.
- Test files mark logical sections with separators such as `// --- fake GitHub API ---` in `internal/review/e2e_test.go`.
- Go code and comments: English.
- Frontend identifiers, most code comments, and test descriptions: English.
- User-visible UI copy and several API type comments: Spanish (`web/src/api.ts`, `web/src/views/RunsView.vue`, `web/src/components/PrCard.vue`). Match the screen's existing language when editing UI text.
- Commit messages and PR bodies: English per the repository template `.github/pull_request_template.md`.
- Single-line `/** ... */` comments document exported helpers and payload fields: `formatTokens` in `web/src/tokens.ts`, `PRView` and `ReviewCoverage` in `web/src/api.ts`.
- No generated docs tooling is configured.
## Function Design
- `context.Context` is the first parameter on I/O, store, and worker APIs: every method in `internal/store/*.go` and `internal/jobs/*.go`.
- Return `(value, error)`; avoid out-parameters except helpers that intentionally mutate (`loadPullRequest`, `decodeNullable` in `internal/api/repository_policy.go`).
- Narrow interfaces are declared by the consumer, not the provider: `HealthEnqueuer`, `ReviewRetrier`, `FindingsPublisher` in `internal/api/router.go`.
- Dependency bundles are plain structs (`api.Deps`, `review.Runner`, `syncer.Syncer`) rather than functional options.
- Large orchestrators are decomposed into verb-named helpers in the same file: `execute`, `resumePublication`, `heartbeat`, `requeueInterrupted` in `internal/review/run.go`. Files can be large (`internal/store/review.go` 2962 lines, `internal/review/run.go` 2196 lines), so place new helpers beside the flow they support.
- Keep pure logic in plain modules (`qaQueue.ts`, `runPhase.ts`, `status.ts`, `leadPanel.ts`, `dots.ts`) and test it without mounting Vue.
- Components receive data through typed props and expose actions through typed emits; they do not reach into stores when a prop suffices (`web/src/components/PrCard.vue`).
- Shared server state lives in Pinia setup stores; components call store actions (`refresh`, `load`, `setBucket`).
- `testing.T` is first; call `t.Helper()` immediately (`newFixture`, `newAPIFixture`, `assertStatus`).
- Fixture structs bundle `t`, `ctx`, store, and sequence counters: `fixture` in `internal/store/prs_test.go`, `apiFixture` in `internal/api/api_test.go`, `runTestFixture` in `internal/review/run_test.go`.
## Module Design
- Store methods are the only data-access surface; API and workers receive a `*store.Store` (`internal/store/store.go`).
- Package `main` only wires commands and dependencies (`cmd/qa/main.go`); business logic stays under `internal/`.
- `internal/web` embeds the built SPA and exposes `Handler()` (`internal/web/embed.go`).
- None on either side. Import the concrete file/module directly.
- Global session middleware plus route-level guards `auth.RequireUser` and `auth.RequireAdmin` in `internal/api/router.go`; finer checks (team lead / QA scope) happen inside handlers (`authorizedPR`, `canActOnPR` in `internal/api/findings.go`).
- The frontend hides admin routes in `web/src/router.ts` but the backend remains the authority; never rely on the route guard alone.
## Test Selectors and Accessibility (Frontend)
- Components expose stable `data-*` hooks for tests: `data-cta` and `data-wait` in `web/src/components/PrCard.vue`, `data-open-blockers` in the same file.
- Role, label, and text queries are preferred where they match the user experience; `aria-*` attributes are part of the component contract (34 occurrences across `web/src/components/`).
- Avoid `data-testid`; the repository uses semantic `data-*` names tied to the feature.
## Configuration Conventions
- Environment variables use the `QA_` prefix and are parsed centrally in `internal/config/config.go`; commands call `config.Load(os.Getenv)`.
- Tests inject a `getenv` function instead of mutating process state where possible (`internal/config/config_test.go`); environment-driven fakes use `t.Setenv` in `internal/review/*_test.go`.
- Secrets are encrypted at rest via `internal/crypto/box.go` and never returned by API DTOs; fields such as sealed keys stay out of `*Response` structs.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

## System Overview
```text
```
## Component Responsibilities
| Component | Responsibility | File |
|-----------|----------------|------|
| `cmd/qa` | Composition root; subcommand dispatch and process wiring | `cmd/qa/main.go` |
| `cmd/qa` (monitor) | Outside-in worker monitoring and alert delivery | `cmd/qa/monitor.go` |
| `cmd/reviewbench` | Offline benchmark CLI (no network, no provider) | `cmd/reviewbench/main.go` |
| `internal/config` | Environment-only bootstrap config and defaults | `internal/config/config.go` |
| `internal/settings` | DB-backed settings: keys, groups, validation, apply-on-top-of-defaults | `internal/settings/settings.go`, `internal/settings/apply.go` |
| `internal/api` | chi HTTP router, authenticated JSON API, DTO mapping, SPA fallback | `internal/api/router.go`, `internal/api/handlers.go` |
| `internal/auth` | GitHub OAuth login, session cookies, role guards | `internal/auth/auth.go` |
| `internal/github` | GitHub App credentials, manifest setup, installation clients, webhook dispatch, checks, review requests, compare | `internal/github/app.go`, `internal/github/webhook.go` |
| `internal/syncer` | Reconciles installations, repositories and open PRs from GitHub | `internal/syncer/syncer.go` |
| `internal/review` | Review engine: trigger/debounce, run pipeline, agent, OCR, planning, verification, findings | `internal/review/run.go`, `internal/review/trigger.go` |
| `internal/reviewbench` | Deterministic paired-reviewer benchmark library | `internal/reviewbench/README.md` |
| `internal/publish` | Idempotent, resumable publication of run results to GitHub | `internal/publish/publish.go` |
| `internal/jobs` | River queues, workers, schedulers, leadership, enqueuers | `internal/jobs/jobs.go`, `internal/jobs/review.go` |
| `internal/store` | Single persistence layer: models, queries, migrations, leases, locks | `internal/store/store.go`, `internal/store/models.go` |
| `internal/events` | `pg_notify` publisher and in-process broker for SSE | `internal/events/events.go` |
| `internal/monitor` | Polling, transition detection and webhook/log alerting | `internal/monitor/monitor.go` |
| `internal/worker` | Worker `/healthz` and `/metrics` HTTP surface | `internal/worker/worker.go` |
| `internal/crypto` | AES-256-GCM sealing of secrets at rest | `internal/crypto/box.go` |
| `internal/llmmodels` | Provider catalog, model listing and minimal health probe | `internal/llmmodels/llmmodels.go` |
| `internal/web` | `go:embed` SPA handler with cache rules and history fallback | `internal/web/embed.go` |
| `internal/testutil` | Shared PostgreSQL test container and fake provider helpers | `internal/testutil/pg.go`, `internal/testutil/fakeprovider.go` |
## Pattern Overview
- **One binary, several roles.** `main.go` dispatches to `runServe`, `runWorker`,
- **Control plane vs execution plane.** `qa serve` owns GitHub writes, webhooks,
- **Ports defined by consumers.** Small interfaces live next to the code that
- **Database as source of truth.** Run state, leases, findings, publish progress,
- **Idempotency by design.** River job uniqueness, run leases, publish step
- **Secrets split by process.** `QA_MASTER_KEY` (GitHub App private key) is only
- **Configuration precedence.** Environment supplies only bootstrap essentials;
## Layers
- Purpose: Parse the subcommand, load config, open the store, build dependencies, start and stop cleanly.
- Location: `cmd/qa/main.go`, `cmd/qa/monitor.go`, `cmd/qa/settings.go`, `cmd/reviewbench/main.go`
- Contains: process wiring, signal handling, startup probes (`checkBinary`), shutdown drains.
- Depends on: every internal package.
- Used by: the container entrypoint in `deploy/Dockerfile`.
- Purpose: Authenticate, validate input, map DTOs, enqueue work, stream events, serve static assets.
- Location: `internal/api`, `internal/github/webhook*.go`, `internal/auth`, `internal/web`, `internal/worker`
- Contains: chi routes in `internal/api/router.go:72`, one file per API resource
- Depends on: `store`, `auth`, `github`, `events`, `jobs`, narrow interfaces.
- Used by: browsers, GitHub, container health checks.
- Purpose: Reconcile GitHub state, decide when a review is due, publish results.
- Location: `internal/syncer`, `internal/review/trigger.go`, `internal/publish`, `internal/jobs/jobs.go`
- Contains: installation sync, debounced trigger, CI gate, clone-token refresh,
- Depends on: `store`, `github`, `events`, `jobs`, `publish`.
- Used by: `runServe` and webhook handlers.
- Purpose: Execute one claimed review run end to end and persist a terminal outcome.
- Location: `internal/review` (81 Go files), `internal/jobs/review.go`
- Contains: run claim/lease/heartbeat, git checkout, diff inventory, review plan,
- Depends on: `store`, `crypto`, `events`, `llmmodels`, external binaries.
- Used by: `runWorker` through River workers in `internal/jobs/review.go`.
- Purpose: Own schema, transactions, locking, state transitions and queries.
- Location: `internal/store` (56 Go files plus `internal/store/migrations/*.sql` and `internal/store/store.go` migrations embed)
- Contains: `models.go` (all rows/constants), domain query files (`review.go`,
- Depends on: GORM, pgx, goose, River driver only.
- Used by: every other layer. It must not import `internal/review`
- Purpose: Crypto, events, configuration, provider catalog, monitoring, test helpers.
- Location: `internal/crypto`, `internal/events`, `internal/config`,
- Depends on: standard library, pgx, HTTP.
- Used by: all planes.
- Purpose: Operator panel: QA queue, PR detail, runs, repos, teams, agents,
- Location: `web/src`
- Contains: `api.ts` (typed fetch client and wire types), `router.ts` (routes and
- Depends on: the backend JSON API and `/api/events` SSE.
- Used by: `internal/web` after `make web` copies `web/dist` into
## Data Flow
### Setup (GitHub App creation)
### Pull-request review trigger
### Review execution (worker)
### Publication (control plane)
### Live panel updates
- Durable state: PostgreSQL via `internal/store`; schema is embedded and applied
- Queue state: River tables, with per-job uniqueness and queue-specific
- In-flight coordination: run leases (`LeaseOwner`, heartbeat), advisory locks
- Browser state: Pinia stores in `web/src/stores/`; `live.ts` owns one SSE
## Key Abstractions
- Purpose: The only gateway to PostgreSQL; holds `DB *gorm.DB` and `Pool *pgxpool.Pool`.
- Examples: `internal/store/store.go`, `internal/store/review.go`, `internal/store/models.go`
- Pattern: Repository per domain file, exported sentinel errors (`ErrRunNotActive`,
- Purpose: One claimed run from clone to terminal state.
- Examples: `internal/review/run.go:146`, `internal/review/run.go:170`
- Pattern: Pipeline object with injected `Store`, `Box`, `Events`, `Jobs`,
- Purpose: Decide whether a PR head deserves a run and enqueue it once.
- Examples: `internal/review/trigger.go:52`, `internal/review/trigger.go:71`,
- Pattern: Debounce job + per-PR comparisons + repair/reconcile loops.
- Purpose: Deliver a settled run to GitHub exactly once per artifact.
- Examples: `internal/publish/publish.go`, `internal/publish/comments.go`,
- Pattern: Marker-based upsert, per-step progress, run-current re-check before
- Purpose: The only way producers submit work.
- Examples: `internal/jobs/jobs.go` (`NewControlClient`, `NewEnqueuer`),
- Pattern: River client per process role; typed args with `Kind()` and
- Purpose: Decouple writers from browser fan-out.
- Examples: `internal/events/events.go`
- Pattern: Postgres LISTEN/NOTIFY, ID-only payloads, drop-on-full subscriber
- Purpose: Seal/unseal secrets at rest.
- Examples: `internal/crypto/box.go`
- Pattern: AES-256-GCM, random nonce, base64 `nonce||ciphertext`.
- Purpose: Single typed boundary between SPA and backend.
- Examples: `web/src/api.ts`, `web/src/stores/*.ts`
- Pattern: `fetch` wrapper with unauthorized handler, snake_case wire types,
## Entry Points
- Location: `cmd/qa/main.go:74`
- Triggers: container `app` (`deploy/docker-compose.yml`), `make build`/`bin/qa serve`
- Responsibilities: migrate, load settings, build crypto boxes, start event
- Location: `cmd/qa/main.go:267`
- Triggers: container `worker`, `bin/qa worker`
- Responsibilities: validate `ocr`/`opencode` binaries, start review River
- Location: `cmd/qa/main.go:433`
- Triggers: explicit operational command
- Responsibilities: apply embedded goose and River migrations.
- Location: `cmd/qa/monitor.go:24`
- Triggers: optional compose profile `monitor`
- Responsibilities: poll worker `/healthz` and `/metrics`, evaluate transitions,
- Location: `cmd/qa/main.go` (subcommand dispatch; helper in `cmd/qa/healthcheck_test.go` covers behavior)
- Triggers: Docker healthcheck for `app`
- Responsibilities: HTTP probe of the local `/healthz`, exit 0/1.
- Location: `cmd/reviewbench/main.go`
- Triggers: manual offline benchmark run
- Responsibilities: load manifest/observations, seal, adjudicate, report,
- Location: `web/src/main.ts`, `web/src/App.vue`, `web/src/router.ts`
- Triggers: browser loading the embedded `index.html`
- Responsibilities: mount Vue with Pinia and router, wrap routed views in
## Architectural Constraints
- **Threading:** Each process is a Go process with goroutines for the HTTP
- **Global state:** `slog.SetDefault` in `cmd/qa/main.go:41` is the only
- **Database ownership:** `internal/store` must not import `internal/review`
- **Process secret boundary:** `serve` loads `QA_MASTER_KEY`; `worker` loads
- **Single-writer coordination:** run state transitions require the lease owner;
- **External contributions:** fork PRs are reviewed read-only from the base
- **Offline benchmark:** `internal/reviewbench` uses only the standard library
- **Platform:** worker image is `node:24-trixie-slim` with `git`, `ocr` 1.14.x,
## Anti-Patterns
### Business logic in HTTP handlers
### Store depending on the review engine
### Sending data in live events
### Adding configuration as environment variables
### Growing `review.Runner.execute` with unrelated phases
## Error Handling
- Run outcomes are explicit: `runOutcome` helpers produce `succeeded`,
- Race-aware writes return `ErrRunNotActive` / `ErrRunLeaseLost`; callers treat
- `ProfileCapacityError` and `CloneTokenStaleError` drive `river.JobSnooze` in
- Publication errors are retried by the queue; progress is persisted so a retry
- Terminal writes after shutdown use `context.WithoutCancel` with a bounded
- HTTP handlers log and return status codes; they do not panic. Notification
- Logging is structured JSON via `log/slog`; user-facing messages in the panel
## Cross-Cutting Concerns
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
