<!-- refreshed: 2026-12-03 -->
# Architecture

**Analysis Date:** 2026-12-03

## System Overview

QA Control Center is a self-hosted automated pull-request reviewer. A single Go
binary (`qa`, built from `cmd/qa`) exposes five roles — `serve`, `worker`,
`migrate`, `monitor`, `healthcheck` — deployed as separate containers against
one PostgreSQL database. The reviewer runs an external OCR engine and an
isolated OpenCode agent, verifies findings with a second pass, publishes
results back to GitHub as review comments, inline comments and a check run, and
serves a Vue SPA embedded in the binary.

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                    Delivery / transport layer                              │
│  HTTP API + SPA      GitHub webhooks        SSE live events      CLI        │
│  `internal/api`      `internal/github`      `internal/events`    `cmd/qa`   │
│  `internal/web`                                                             │
└───────────────┬──────────────────────┬──────────────────────┬──────────────┘
                │                      │                      │
                ▼                      ▼                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                   Control plane (`qa serve`)                                │
│  `internal/syncer`   `internal/review.Trigger`   `internal/publish.Worker`  │
│  `internal/jobs` (control, publish, review queues, leadership, reconcile)   │
└───────────────┬──────────────────────────────────────────────┬──────────────┘
                │ River jobs in PostgreSQL                     │ LISTEN/NOTIFY
                ▼                                              ▼
┌──────────────────────────────────────────────┐   ┌──────────────────────────┐
│        Execution plane (`qa worker`)         │   │  State / persistence     │
│  `internal/review.Runner` pipeline           │   │  `internal/store`        │
│  opencode agent, OCR, git, bubblewrap        │   │  GORM + pgx + goose      │
│  `internal/jobs` (review, llm_health queues) │   │  River tables            │
└──────────────────────────────────────────────┘   └──────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  External systems: GitHub App API, OCR binary, opencode binary, LLM        │
│  providers, bubblewrap sandbox, optional alert webhook                     │
└────────────────────────────────────────────────────────────────────────────┘
```

The same PostgreSQL database is the integration point between processes: River
job tables carry work, `app_settings` carries runtime configuration, and
`pg_notify('qa_events', ...)` carries live-update signals to the app's SSE
broker.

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

**Overall:** Layered modular monolith split into two runtime planes by process,
with a queue as the boundary and a single persistence package.

**Key Characteristics:**
- **One binary, several roles.** `main.go` dispatches to `runServe`, `runWorker`,
  `runMigrate`, `runMonitor` and `runHealthcheck`. Each role constructs its own
  dependency graph; there is no global container.
- **Control plane vs execution plane.** `qa serve` owns GitHub writes, webhooks,
  scheduling, triggering and publication. `qa worker` owns cloning, agent
  execution and review persistence. They communicate only through River jobs and
  the `store`.
- **Ports defined by consumers.** Small interfaces live next to the code that
  needs them (`api.Deps`, `api.HealthEnqueuer`, `syncer.CIGateEvaluator`,
  `jobs.ReviewRunner`, `review.Enqueuer`). This keeps the store free of upward
  dependencies.
- **Database as source of truth.** Run state, leases, findings, publish progress,
  settings and queue state all live in PostgreSQL. Live events carry identifiers
  only; clients refetch through the filtered API (`internal/events/events.go`).
- **Idempotency by design.** River job uniqueness, run leases, publish step
  cursors, marker-based comments and compare-and-set writes let retries and
  redeliveries converge without duplicating effects (`internal/publish/publish.go`).
- **Secrets split by process.** `QA_MASTER_KEY` (GitHub App private key) is only
  loaded by `serve`; `QA_WORKER_KEY` (LLM API keys, clone tokens) is shared by
  `app` and `worker`. The worker never receives the master key — see
  `cmd/qa/main.go:267` and `deploy/docker-compose.yml`.
- **Configuration precedence.** Environment supplies only bootstrap essentials;
  the panel writes `app_settings`, which overrides defaults at startup
  (`cmd/qa/settings.go`, `internal/settings/apply.go`).

## Layers

**Entry / composition:**
- Purpose: Parse the subcommand, load config, open the store, build dependencies, start and stop cleanly.
- Location: `cmd/qa/main.go`, `cmd/qa/monitor.go`, `cmd/qa/settings.go`, `cmd/reviewbench/main.go`
- Contains: process wiring, signal handling, startup probes (`checkBinary`), shutdown drains.
- Depends on: every internal package.
- Used by: the container entrypoint in `deploy/Dockerfile`.

**Transport (HTTP / webhook / SPA):**
- Purpose: Authenticate, validate input, map DTOs, enqueue work, stream events, serve static assets.
- Location: `internal/api`, `internal/github/webhook*.go`, `internal/auth`, `internal/web`, `internal/worker`
- Contains: chi routes in `internal/api/router.go:72`, one file per API resource
  (`agents.go`, `runs.go`, `findings.go`, `prdetail.go`, `settings.go`, ...),
  webhook handlers split by delivery type, SSE handler `api.(*server).events`.
- Depends on: `store`, `auth`, `github`, `events`, `jobs`, narrow interfaces.
- Used by: browsers, GitHub, container health checks.

**Control plane / orchestration:**
- Purpose: Reconcile GitHub state, decide when a review is due, publish results.
- Location: `internal/syncer`, `internal/review/trigger.go`, `internal/publish`, `internal/jobs/jobs.go`
- Contains: installation sync, debounced trigger, CI gate, clone-token refresh,
  queue reconciliation, publication matrix.
- Depends on: `store`, `github`, `events`, `jobs`, `publish`.
- Used by: `runServe` and webhook handlers.

**Execution plane / review engine:**
- Purpose: Execute one claimed review run end to end and persist a terminal outcome.
- Location: `internal/review` (81 Go files), `internal/jobs/review.go`
- Contains: run claim/lease/heartbeat, git checkout, diff inventory, review plan,
  OCR and native provider routes, chunking, fallback profiles, finding
  verification, requirements/criteria, architecture evidence and baseline,
  consumer impact, differential evidence, watchdog and health sweeps.
- Depends on: `store`, `crypto`, `events`, `llmmodels`, external binaries.
- Used by: `runWorker` through River workers in `internal/jobs/review.go`.

**Persistence:**
- Purpose: Own schema, transactions, locking, state transitions and queries.
- Location: `internal/store` (56 Go files plus `internal/store/migrations/*.sql` and `internal/store/store.go` migrations embed)
- Contains: `models.go` (all rows/constants), domain query files (`review.go`,
  `prs.go`, `users.go`, `rules.go`, `policy.go`, `cigate.go`, ...), advisory
  locks, leases, readiness.
- Depends on: GORM, pgx, goose, River driver only.
- Used by: every other layer. It must not import `internal/review`
  (enforced by `ARCH-001` in `.architecture/baseline.json`).

**Platform / cross-cutting:**
- Purpose: Crypto, events, configuration, provider catalog, monitoring, test helpers.
- Location: `internal/crypto`, `internal/events`, `internal/config`,
  `internal/settings`, `internal/llmmodels`, `internal/monitor`,
  `internal/worker`, `internal/testutil`
- Depends on: standard library, pgx, HTTP.
- Used by: all planes.

**Frontend:**
- Purpose: Operator panel: QA queue, PR detail, runs, repos, teams, agents,
  settings, setup.
- Location: `web/src`
- Contains: `api.ts` (typed fetch client and wire types), `router.ts` (routes and
  guards), `stores/` (Pinia: session, PRs, live SSE), `views/` (route screens),
  `components/` (shell and reusable UI), `composables/` (filters, live refresh),
  pure helpers (`status.ts`, `qaQueue.ts`, `runPhase.ts`, `dots.ts`).
- Depends on: the backend JSON API and `/api/events` SSE.
- Used by: `internal/web` after `make web` copies `web/dist` into
  `internal/web/dist` and the Go build embeds it.

## Data Flow

### Setup (GitHub App creation)

1. `GET /api/setup/status` and `POST /api/setup/manifest` are served by
   `internal/api/setup.go` through routes in `internal/api/router.go`.
2. The manifest round-trips through GitHub; `internal/github/manifest.go`
   converts the callback into `AppCredentials`.
3. `github.SaveCredentials` seals the client secret, webhook secret and private
   key with `internal/crypto` and writes the single `app_config` row
   (`internal/github/app.go:18`).
4. The public URL is detected from the request (`internal/api/publicurl.go`) and
   stored in `app_settings`; the SPA moves from `/setup` to the dashboard.

### Pull-request review trigger

1. GitHub posts to `POST /webhooks/github` (`internal/api/router.go:98`).
2. `github.WebhookHandler.ServeHTTP` verifies the HMAC signature, parses the
   event and dispatches to `handleInstallation`, `handleInstallationRepositories`,
   `handlePullRequest` or `handleCheckEvent` in `internal/github/webhook.go:102`.
3. Handlers persist PR/installation state and call `ReviewStarter` methods
   (`OnPullRequest`, `OnChecksUpdated`, `OnPullRequestIneligible`) implemented by
   `review.Trigger` (`internal/review/trigger.go:71`).
4. `review.Trigger` debounces the head by enqueuing `ReviewTriggerArgs` on the
   `control` queue; when it fires, `enqueueForHead` creates a `review_run` row and
   enqueues `ReviewRunArgs` on the `review` queue (`internal/jobs/jobs.go`).
5. In polling mode, `jobs.Reconcile` runs every `reconcile_interval`,
   `syncer.SyncInstallation` re-reads installations/repos/PRs from GitHub and
   re-drives the same trigger and CI gate (`internal/syncer/syncer.go:63`).

### Review execution (worker)

1. `reviewRunWorker.Work` calls `Runner.Run` (`internal/jobs/review.go`,
   `internal/review/run.go:287`).
2. `Runner.Run` claims the queued row with a lease; an unclaimed run only owes
   publication and returns through `resumePublication`.
3. `execute` (`internal/review/run.go:675`) runs the pipeline:
   - read review config, policy and known findings;
   - decrypt the read-only clone token;
   - shallow clone `refs/pull/<n>/head`, resolve HEAD and merge-base, refuse a
     moved head or retarget (`head_moved`, `comparison_moved`);
   - compute the incremental range from the previous succeeded run;
   - build the change inventory, architecture signals, contract comparison,
     trusted `.architecture/baseline.json`, consumer snapshot and review plan;
   - carve the verifier and persistence time/token reserves;
   - execute the review routes (native provider path in `ocr_review.go`, chunked
     path in `chunked.go`, fallback profiles and text route);
   - run the second-pass verifier (`verify.go`), reconcile findings
     (`findings.go`), evaluate linked-issue criteria (`requirements.go`), and
     record architecture/ops evidence (`architecture.go`, `ops_evidence.go`);
   - heartbeat the lease and write phase/log rows throughout.
4. `CompleteReviewRun` persists the terminal state (status, findings, tokens,
   coverage, architecture, verdict) under the lease owner.
5. Correlated failure signals are typed errors: `ProfileCapacityError` and
   `CloneTokenStaleError` make the River job snooze instead of consuming an
   attempt (`internal/jobs/review.go`).

### Publication (control plane)

1. A terminal run enqueues `PublishReviewArgs` on the `publish` queue.
2. `publish.Worker.Publish` (`internal/publish/publish.go:53`) takes a
   per-PR advisory lock, loads the run/PR/repo/policy, checks the comparison is
   still current, and applies an idempotent matrix: inline review, summary
   comment, thread resolutions, check run and commit status.
3. Each delivered step is recorded in `publish_state`; a retry resumes only the
   missing steps. Check annotations use a durable cursor because the Checks API
   appends on update.
4. `publish.Worker` publishes `run.updated` / `pr.updated` events.

### Live panel updates

1. Backend writes call `events.Publisher.Publish`, which runs
   `SELECT pg_notify('qa_events', ...)` (`internal/events/events.go`).
2. `events.Broker.Run` holds a dedicated `LISTEN` connection, reconnects on
   failure and fans events out to subscribers.
3. `GET /api/events` (`internal/api/router.go:122`) streams Server-Sent Events.
4. The browser `live` Pinia store dispatches events to subscribers; each view
   refetches the affected resource through the normal filtered API. The event
   payload is only `{type,id}`.

**State Management:**
- Durable state: PostgreSQL via `internal/store`; schema is embedded and applied
  by goose plus River's migrator in `Store.Migrate` (`internal/store/store.go:34`).
- Queue state: River tables, with per-job uniqueness and queue-specific
  concurrency (`internal/jobs/jobs.go`).
- In-flight coordination: run leases (`LeaseOwner`, heartbeat), advisory locks
  for publication and sync, River leadership for periodic jobs
  (`internal/jobs/leader.go`, `internal/jobs/schedule.go`).
- Browser state: Pinia stores in `web/src/stores/`; `live.ts` owns one SSE
  connection per tab and emits a synthetic `resync` after reconnects.

## Key Abstractions

**`store.Store`:**
- Purpose: The only gateway to PostgreSQL; holds `DB *gorm.DB` and `Pool *pgxpool.Pool`.
- Examples: `internal/store/store.go`, `internal/store/review.go`, `internal/store/models.go`
- Pattern: Repository per domain file, exported sentinel errors (`ErrRunNotActive`,
  `ErrRunLeaseLost`, `ErrNoReviewConfig`), transactional state machines.

**`review.Runner` / `runOutcome`:**
- Purpose: One claimed run from clone to terminal state.
- Examples: `internal/review/run.go:146`, `internal/review/run.go:170`
- Pattern: Pipeline object with injected `Store`, `Box`, `Events`, `Jobs`,
  optional overrides for verification/differential/criteria; typed outcome
  helpers (`failed`, `inconclusive`, `superseded`).

**`review.Trigger`:**
- Purpose: Decide whether a PR head deserves a run and enqueue it once.
- Examples: `internal/review/trigger.go:52`, `internal/review/trigger.go:71`,
  `internal/review/trigger.go:398`
- Pattern: Debounce job + per-PR comparisons + repair/reconcile loops.

**`publish.Worker`:**
- Purpose: Deliver a settled run to GitHub exactly once per artifact.
- Examples: `internal/publish/publish.go`, `internal/publish/comments.go`,
  `internal/publish/checks.go`, `internal/publish/durability.go`
- Pattern: Marker-based upsert, per-step progress, run-current re-check before
  each shared write.

**`jobs.Enqueuer` and queue clients:**
- Purpose: The only way producers submit work.
- Examples: `internal/jobs/jobs.go` (`NewControlClient`, `NewEnqueuer`),
  `internal/jobs/review.go` (`NewReviewClient`)
- Pattern: River client per process role; typed args with `Kind()` and
  `InsertOpts()`; enqueuer wraps clients behind small interfaces.

**`events.Publisher` / `events.Broker`:**
- Purpose: Decouple writers from browser fan-out.
- Examples: `internal/events/events.go`
- Pattern: Postgres LISTEN/NOTIFY, ID-only payloads, drop-on-full subscriber
  buffers.

**`crypto.Box`:**
- Purpose: Seal/unseal secrets at rest.
- Examples: `internal/crypto/box.go`
- Pattern: AES-256-GCM, random nonce, base64 `nonce||ciphertext`.

**Frontend API client:**
- Purpose: Single typed boundary between SPA and backend.
- Examples: `web/src/api.ts`, `web/src/stores/*.ts`
- Pattern: `fetch` wrapper with unauthorized handler, snake_case wire types,
  Pinia stores for shared state.

## Entry Points

**`qa serve`:**
- Location: `cmd/qa/main.go:74`
- Triggers: container `app` (`deploy/docker-compose.yml`), `make build`/`bin/qa serve`
- Responsibilities: migrate, load settings, build crypto boxes, start event
  broker, control River client, reconcile scheduler, webhook handler, auth,
  publication worker, HTTP server, SPA fallback.

**`qa worker`:**
- Location: `cmd/qa/main.go:267`
- Triggers: container `worker`, `bin/qa worker`
- Responsibilities: validate `ocr`/`opencode` binaries, start review River
  client, watchdog/health sweeps, run-log pruning, health/metrics server.

**`qa migrate`:**
- Location: `cmd/qa/main.go:433`
- Triggers: explicit operational command
- Responsibilities: apply embedded goose and River migrations.

**`qa monitor`:**
- Location: `cmd/qa/monitor.go:24`
- Triggers: optional compose profile `monitor`
- Responsibilities: poll worker `/healthz` and `/metrics`, evaluate transitions,
  deliver log/webhook alerts, persist alert deliveries.

**`qa healthcheck`:**
- Location: `cmd/qa/main.go` (subcommand dispatch; helper in `cmd/qa/healthcheck_test.go` covers behavior)
- Triggers: Docker healthcheck for `app`
- Responsibilities: HTTP probe of the local `/healthz`, exit 0/1.

**`reviewbench`:**
- Location: `cmd/reviewbench/main.go`
- Triggers: manual offline benchmark run
- Responsibilities: load manifest/observations, seal, adjudicate, report,
  reveal; standard library only.

**SPA entry:**
- Location: `web/src/main.ts`, `web/src/App.vue`, `web/src/router.ts`
- Triggers: browser loading the embedded `index.html`
- Responsibilities: mount Vue with Pinia and router, wrap routed views in
  `AppShell` except bare layouts, guard setup/admin routes, redirect on 401.

## Architectural Constraints

- **Threading:** Each process is a Go process with goroutines for the HTTP
  server, River workers, the event broker, schedulers (reconcile, watchdog,
  health sweep), log pruning and the worker health server. Review work is
  bounded by `review_concurrency`; publication uses two workers
  (`internal/jobs/jobs.go`).
- **Global state:** `slog.SetDefault` in `cmd/qa/main.go:41` is the only
  process-wide global. `api.server.settingsMu` serialises settings saves per
  process and documents that the deployment assumes one app instance
  (`internal/api/router.go:62`).
- **Database ownership:** `internal/store` must not import `internal/review`
  (`.architecture/baseline.json`, rule `ARCH-001`). Other forbidden directions
  are intended to be declared there; the review engine enforces only imports
  added by a change.
- **Process secret boundary:** `serve` loads `QA_MASTER_KEY`; `worker` loads
  only `QA_WORKER_KEY`. The worker must never gain GitHub write credentials;
  it clones with a read-only token and publishes nothing.
- **Single-writer coordination:** run state transitions require the lease owner;
  publication takes `LockPublishPR`; periodic River jobs run only on the DB
  leader, while each process also schedules its own sweep explicitly.
- **External contributions:** fork PRs are reviewed read-only from the base
  repository's pull ref and never execute their code; differential evidence is
  limited to trusted, maintainer-approved cases and requires bubblewrap
  (`internal/review/differential.go`).
- **Offline benchmark:** `internal/reviewbench` uses only the standard library
  and must not call providers, GitHub, OCR or the network.
- **Platform:** worker image is `node:24-trixie-slim` with `git`, `ocr` 1.14.x,
  `opencode` 1.19.x, Go toolchain and bubblewrap; app image is
  `debian:bookworm-slim` with `ca-certificates` and `git` (`deploy/Dockerfile`).

## Anti-Patterns

### Business logic in HTTP handlers

**What happens:** Adding review or publication decisions directly to
`internal/api/*.go` instead of delegating to `review`, `publish` or `store`.
**Why it's wrong:** The app process must not execute reviews and handlers are
kept to validation/DTO mapping; duplicating a rule here bypasses the lease and
idempotency guarantees.
**Do this instead:** Add a narrow interface to `api.Deps` and implement it in the
owning package, as `HealthEnqueuer`, `ReviewRetrier` and `FindingsPublisher` do
in `internal/api/router.go`.

### Store depending on the review engine

**What happens:** Importing `internal/review` from `internal/store` to reuse a
rule or type.
**Why it's wrong:** It inverts the dependency direction and is rejected by the
repository's declared architecture rule `ARCH-001`.
**Do this instead:** Move the shared type to `internal/store` (for example the
status constants in `internal/store/models.go`) and let `review` depend on it.

### Sending data in live events

**What happens:** Publishing the changed row inside the SSE event.
**Why it's wrong:** Different viewers see different rows (team/admin scoping),
and events can be dropped when a subscriber buffer is full
(`internal/events/events.go`).
**Do this instead:** Publish only `{type,id}` and have the client refetch through
the filtered API, as every view does via `web/src/stores/live.ts`.

### Adding configuration as environment variables

**What happens:** Reading a new setting with `os.Getenv` in a handler or package.
**Why it's wrong:** The database is the source of truth after startup; legacy
env keys are explicitly ignored and warned about (`cmd/qa/settings.go`).
**Do this instead:** Add a key to `internal/settings/settings.go`, a default in
`internal/config/config.go`, and read it from the loaded `config.Config`.

### Growing `review.Runner.execute` with unrelated phases

**What happens:** Inlining a new analysis or delivery concern into the already
large pipeline in `internal/review/run.go`.
**Why it's wrong:** It makes the run's budget, lease and terminal-state flow
harder to reason about; the file is already ~2,200 lines.
**Do this instead:** Add a focused file in `internal/review` with a typed result
and call it from `execute`, following `requirements.go`, `architecture.go`,
`consumers.go` or `differential.go`.

## Error Handling

**Strategy:** Errors are wrapped with `fmt.Errorf("context: %w", err)` and
classified at the boundary that owns the outcome. Persistence exposes sentinel
errors for expected races (`internal/store/review.go`); expected business
conditions become typed errors consumed by River workers; unexpected errors
bubble to the process entry point, which logs and exits non-zero.

**Patterns:**
- Run outcomes are explicit: `runOutcome` helpers produce `succeeded`,
  `inconclusive`, `failed` or `superseded` with a stable code
  (`internal/review/run.go:170`).
- Race-aware writes return `ErrRunNotActive` / `ErrRunLeaseLost`; callers treat
  them as no-ops rather than failures (`internal/store/review.go`).
- `ProfileCapacityError` and `CloneTokenStaleError` drive `river.JobSnooze` in
  `internal/jobs/review.go`.
- Publication errors are retried by the queue; progress is persisted so a retry
  resumes (`internal/publish/durability.go`).
- Terminal writes after shutdown use `context.WithoutCancel` with a bounded
  timeout so a cancelled job cannot leave a run "running"
  (`terminalContext` in `internal/review/run.go:74`).
- HTTP handlers log and return status codes; they do not panic. Notification
  failures are logged, never allowed to fail the persisted write
  (`internal/api/notify.go`).
- Logging is structured JSON via `log/slog`; user-facing messages in the panel
  and logs are Spanish, code identifiers and comments are predominantly English
  (some legacy Spanish comments remain in `internal/web` and `deploy`).

## Cross-Cutting Concerns

**Logging:** `log/slog` JSON handler created in `cmd/qa/main.go` and set as
default. Packages accept a logger where needed (`internal/worker`,
`internal/monitor`) and use `slog.Warn/Error` for non-fatal paths.

**Validation:** HTTP bodies are decoded into local DTO structs with explicit
validation in each handler. Settings validation lives in
`internal/settings/apply.go` and is applied both on save and on startup.
Review policy validation lives in `internal/store/policy.go`.

**Authentication:** GitHub OAuth in `internal/auth/auth.go`; session tokens are
stored only as SHA-256 hashes (`store.Session`). `auth.Middleware` resolves the
session globally; `auth.RequireUser` and `auth.RequireAdmin` guard API groups in
`internal/api/router.go`; finer team/repo lead checks run inside handlers.

**Authorization:** Team leads may manage their own teams and repository
overrides; admins manage installations, settings, profiles and global sync.
Fork/external PRs are gated by policy and may escalate to a human review request
(`internal/review/trigger.go:requestForkReview`).

**Encryption:** Two AES-256-GCM keys. `QA_MASTER_KEY` seals GitHub App
credentials; `QA_WORKER_KEY` seals LLM API keys, clone tokens and other
worker-visible secrets. Decryption happens at the point of use and plaintext is
never returned by the API (`internal/api/prdetail.go` deliberately omits clone
tokens).

**Observability:** App `/healthz`; worker `/healthz` and `/metrics`; run logs
persisted per run and streamed through `GET /api/review-runs/{id}/logs`;
phase transitions stored on `review_runs`; monitor alerts with stable codes
(`internal/monitor/monitor.go`).

---

*Architecture analysis: 2026-12-03*
