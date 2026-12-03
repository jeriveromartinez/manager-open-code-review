# Codebase Structure

**Analysis Date:** 2026-12-03

## Directory Layout

```text
qa-control-center/
├── cmd/                        # Process entry points (one dir per binary)
│   ├── qa/                     # Single image, five roles: serve/worker/migrate/monitor/healthcheck
│   └── reviewbench/            # Offline reviewer benchmark CLI
├── internal/                   # All non-exported application packages
│   ├── api/                    # chi router, JSON handlers, DTOs, SPA fallback
│   ├── auth/                   # GitHub OAuth, sessions, role guards
│   ├── config/                 # Bootstrap config and defaults
│   ├── crypto/                 # AES-256-GCM secret box
│   ├── events/                 # pg NOTIFY publisher + SSE broker
│   ├── github/                 # GitHub App, manifest, webhooks, checks, compare
│   ├── jobs/                   # River queues, workers, schedulers, leadership
│   ├── llmmodels/              # Provider catalog, model listing, health probe
│   ├── monitor/                # Worker polling and alerting
│   ├── publish/                # Idempotent GitHub publication
│   ├── review/                 # Review engine and all analysis passes
│   ├── reviewbench/            # Deterministic paired-reviewer benchmark
│   ├── settings/               # DB-backed settings metadata and validation
│   ├── store/                  # GORM/pgx persistence + embedded migrations
│   ├── syncer/                 # GitHub installation/repository/PR reconciliation
│   ├── testutil/               # Test PostgreSQL container and fake provider
│   ├── web/                    # go:embed SPA handler (dist committed as .gitkeep)
│   └── worker/                 # Worker /healthz and /metrics
├── web/                        # Vue 3 + Pinia + Vite SPA
│   ├── src/
│   │   ├── api.ts              # Typed fetch client and wire types
│   │   ├── router.ts           # Routes, setup/admin guards, 401 redirect
│   │   ├── App.vue, main.ts
│   │   ├── assets/fonts/       # Self-hosted fonts with OFL licenses
│   │   ├── components/         # App shell and reusable UI
│   │   ├── composables/        # Reusable composition functions
│   │   ├── stores/             # Pinia stores (session, prs, live)
│   │   ├── views/              # One screen per route
│   │   └── *.ts                # Pure helpers with co-located tests
│   ├── dist/                   # Generated Vite build (not the embedded copy)
│   └── package.json
├── deploy/                     # Dockerfile, compose, backups, env template
├── docs/                       # Install, backup, E2E, runbook, roadmap, plans/specs
├── .architecture/              # Declared architecture decisions and forbidden deps
├── .planning/codebase/         # Generated codebase maps (this directory)
├── .github/                    # Pull request template (no CI workflows)
├── Makefile                    # web, build, test targets
├── go.mod / go.sum
└── README.md                   # Operator-facing architecture and settings
```

## Directory Purposes

**`cmd/qa`:**
- Purpose: Composition root for the single `qa` binary.
- Contains: `main.go` (`main`, `runServe`, `runWorker`, `runMigrate`,
  `runHealthcheck`), `monitor.go` (`runMonitor`, monitor config/delivery),
  `settings.go` (stored settings + legacy env warnings), co-located tests.
- Key files: `cmd/qa/main.go:40`, `cmd/qa/main.go:74`, `cmd/qa/main.go:267`,
  `cmd/qa/main.go:433`, `cmd/qa/monitor.go:24`.

**`cmd/reviewbench`:**
- Purpose: Thin CLI over `internal/reviewbench`.
- Contains: flag parsing, manifest lock printing, JSON output.
- Key files: `cmd/reviewbench/main.go`.

**`internal/api`:**
- Purpose: HTTP transport for the app process.
- Contains: `router.go` (route table and `Deps`), one file per API resource
  (`agents.go`, `findings.go`, `runs.go`, `prdetail.go`, `qa.go`, `settings.go`,
  `setup.go`, `human_verdicts.go`, `review_rules.go`, `repository_policy.go`,
  `llmmodels.go`, `criteria.go`, `notify.go`, `publicurl.go`, `runlog.go`),
  DTO types that keep the JSON wire format independent of store models.
- Key files: `internal/api/router.go:72` (`NewRouter`), `internal/api/handlers.go`.

**`internal/auth`:**
- Purpose: GitHub OAuth login, session cookies, role middleware.
- Contains: `auth.go` (login/callback/logout, middleware, `RequireUser`,
  `RequireAdmin`), `notify_test.go`, `publicurl.go` (callback URL detection).
- Key files: `internal/auth/auth.go`.

**`internal/config`:**
- Purpose: Bootstrap configuration read from environment plus defaults.
- Contains: `Config` struct with every runtime setting and default values,
  `Load`, `Default`, `RequireMasterKey`, `LegacyEnvKeys`.
- Key files: `internal/config/config.go`.

**`internal/crypto`:**
- Purpose: Authenticated encryption for secrets at rest.
- Contains: `Box` (AES-256-GCM, random nonce, base64 envelope).
- Key files: `internal/crypto/box.go`.

**`internal/events`:**
- Purpose: Postgres LISTEN/NOTIFY bridge from backend writes to browser SSE.
- Contains: `Publisher`, `Broker`, SSE helpers; events carry only `{type,id}`.
- Key files: `internal/events/events.go`.

**`internal/github`:**
- Purpose: Everything GitHub App and webhook related.
- Contains: `app.go` (credentials encryption, installation clients), `manifest.go`
  (App creation), `webhook.go` plus `webhook_commands.go`, `webhook_comment.go`,
  `webhook_reviews.go`, `webhook_thread.go` (delivery routing), `checks.go`,
  `compare.go` (base/head comparison), `graphql.go`, `convert.go`, `token.go`
  (clone tokens), `review_request.go`, `objection.go`.
- Key files: `internal/github/webhook.go:102`, `internal/github/app.go`,
  `internal/github/checks.go`, `internal/github/compare.go`.

**`internal/jobs`:**
- Purpose: River queue wiring and the only producer API for background work.
- Contains: `jobs.go` (control client, control/publish queues, enqueuers),
  `review.go` (review/llm_health/watchdog queues and workers), `schedule.go`
  (periodic scheduling), `leader.go` (DB leadership watch).
- Key files: `internal/jobs/jobs.go`, `internal/jobs/review.go`.

**`internal/llmmodels`:**
- Purpose: Closed provider catalog and provider probing.
- Contains: `Provider`/`Shape`, `DefaultProviders`, model listing and the
  minimal `ping` health probe.
- Key files: `internal/llmmodels/llmmodels.go`.

**`internal/monitor`:**
- Purpose: Outside-in monitoring of the worker.
- Contains: `monitor.go` (health/metrics contracts, alert codes), `fetch.go`,
  `evaluate.go` (transition rules), `tracker.go` (dedup/renotify), `deliver.go`,
  `notify.go`, `poll.go`.
- Key files: `internal/monitor/monitor.go`, `internal/monitor/evaluate.go`.

**`internal/publish`:**
- Purpose: Deliver a settled review run to GitHub and persist delivery progress.
- Contains: `publish.go` (matrix orchestration), `comment.go`/`comments.go`,
  `checks.go`, `summary.go`, `criteria.go`, `threads.go`, `republish.go`,
  `objection.go`, `human_verdict.go`, `durability.go`, `redact.go`,
  `cigate.go`.
- Key files: `internal/publish/publish.go:53`, `internal/publish/durability.go`.

**`internal/review`:**
- Purpose: The review engine: trigger, execution, analysis, verification.
- Contains: `run.go` (claim/lease/heartbeat/pipeline), `trigger.go` (debounce,
  eligibility, CI gate, retries), `agent.go` (opencode invocation and config),
  `ocr_review.go`, `chunked.go`, `diffchunks.go`, `plan.go` (coverage plan and
  routing), `findings.go`, `verify.go` (second pass), `requirements.go`
  (linked-issue criteria), `architecture.go` + `architecture_baseline.go` +
  `contracts.go` + `ops_evidence.go` (observational evidence), `consumers.go`,
  `differential.go` (bubblewrap base/head execution), `health.go` +
  `healthsweep.go`, `watchdog.go`, `runlog.go`, `resume.go`, `git.go`,
  `textroute.go`, `output.go`, `procgroup_unix.go`/`procgroup_windows.go`.
- Key files: `internal/review/run.go:287`, `internal/review/trigger.go:71`,
  `internal/review/plan.go`, `internal/review/verify.go`.

**`internal/reviewbench`:**
- Purpose: Offline, deterministic benchmark for comparing reviewers.
- Contains: `manifest.go`, `observation.go`, `match.go`, `severity.go`,
  `seal.go`, `adjudicate.go`, `stats.go`, `report.go`, `README.md`,
  `PROTOCOL.md`, `testdata/v1/`.
- Key files: `internal/reviewbench/README.md`, `internal/reviewbench/report.go`.

**`internal/settings`:**
- Purpose: Metadata and validation for DB-backed settings.
- Contains: key constants, field groups/labels/restart targets, `ApplyStored`
  overlaying stored rows on defaults.
- Key files: `internal/settings/settings.go`, `internal/settings/apply.go`.

**`internal/store`:**
- Purpose: The single persistence layer and schema owner.
- Contains: `store.go` (pool + GORM + goose/River migration), `models.go` (all
  tables and status constants), domain files (`review.go`, `review_rules.go`,
  `rules.go`, `prs.go`, `users.go`, `policy.go`, `cigate.go`, `findings.go`,
  `human_verdicts.go`, `activeruns.go`, `runhistory.go`, `reviewlog.go`,
  `requirements.go`, `architecture.go`, `metrics.go`, `readiness.go`,
  `settings.go`, `validations.go`, `objections.go`, `publish.go`, `qa.go`),
  and `migrations/*.sql`.
- Key files: `internal/store/store.go:34` (`Migrate`), `internal/store/models.go`,
  `internal/store/review.go`.

**`internal/syncer`:**
- Purpose: Keep installations, repositories and open PRs in sync with GitHub.
- Contains: `syncer.go` only (plus tests); interfaces for checks and CI gate.
- Key files: `internal/syncer/syncer.go:63`.

**`internal/testutil`:**
- Purpose: Shared test infrastructure.
- Contains: `pg.go` (PostgreSQL testcontainer, RYUK concerns covered in tests),
  `fakeprovider.go` (fake LLM provider for provider-route tests).
- Key files: `internal/testutil/pg.go`, `internal/testutil/fakeprovider.go`.

**`internal/web`:**
- Purpose: Serve the built SPA from the binary.
- Contains: `embed.go` (`go:embed all:dist`), `dist/.gitkeep`; `dist/` is
  populated by `make web` before the Go build.
- Key files: `internal/web/embed.go`.

**`internal/worker`:**
- Purpose: Worker health and queue metrics.
- Contains: `worker.go` (`GET /healthz`, `GET /metrics`, dependency probes,
  stage/queue stats).
- Key files: `internal/worker/worker.go`.

**`web/src`:**
- Purpose: Operator SPA.
- Contains: `api.ts` wire types and fetch wrapper, `router.ts`, `App.vue`,
  `main.ts`, `views/` (`DashboardView`, `RunsView`, `LeadView`, `ReposView`,
  `TeamsView`, `AgentsView`, `SettingsView`, `PrDetailView`, `LoginView`,
  `SetupView`), `components/` (`AppShell`, `PrCard`, `FilterBar`,
  `FilterDropdown`, `FilterSheet`, `RunLogPanel`, `KpiCard`, `EmptyState`,
  `RoleSwitch`, dot animations), `stores/` (`session`, `prs`, `live`),
  `composables/` (`useListFilters`, `useLiveRefresh`), pure helpers
  (`status.ts`, `qaQueue.ts`, `runPhase.ts`, `tokens.ts`, `dots.ts`,
  `llmPlatforms.ts`, `leadPanel.ts`, `errors.ts`).
- Key files: `web/src/api.ts`, `web/src/router.ts`, `web/src/stores/live.ts`,
  `web/src/views/PrDetailView.vue`.

**`deploy`:**
- Purpose: Self-hosting artifacts.
- Contains: `Dockerfile` (web → go build → worker/app targets), `docker-compose.yml`
  (postgres, app, worker, optional monitor/backup/tunnel profiles),
  `.env.example`, `backup.sh`, `backup-pull.sh`, `restore.sh`.
- Key files: `deploy/Dockerfile`, `deploy/docker-compose.yml`, `deploy/.env.example`.

**`docs`:**
- Purpose: Operator and design documentation.
- Contains: `install.md`, `backup.md`, `e2e.md`, `phase6-runbook.md`,
  `roadmap.md`, and `docs/superpowers/{plans,specs,notes}/` with dated design
  documents per phase.
- Key files: `docs/install.md`, `docs/backup.md`.

**`.architecture`:**
- Purpose: Declared architecture baseline used by the review engine.
- Contains: `baseline.json` (decisions, forbidden dependency directions,
  exceptions) and `README.md` (schema and trust rules).
- Key files: `.architecture/baseline.json`.

**`.planning/codebase`:**
- Purpose: Generated maps consumed by GSD planning/execution commands.
- Contains: `ARCHITECTURE.md`, `STRUCTURE.md` (and other focus docs when mapped).
- Key files: `.planning/codebase/ARCHITECTURE.md`.

## Key File Locations

**Entry Points:**
- `cmd/qa/main.go`: subcommand dispatch and all app/worker/migrate wiring.
- `cmd/qa/monitor.go`: monitor process.
- `cmd/reviewbench/main.go`: benchmark CLI.
- `web/src/main.ts`: SPA bootstrap.
- `internal/web/embed.go`: embedded SPA handler.

**Configuration:**
- `internal/config/config.go`: environment bootstrap and defaults.
- `internal/settings/settings.go`: DB-backed settings keys and metadata.
- `internal/settings/apply.go`: stored-over-default merge and validation.
- `cmd/qa/settings.go`: startup settings load and legacy env warnings.
- `deploy/docker-compose.yml`, `deploy/Dockerfile`, `deploy/.env.example`:
  deployment configuration (do not read `.env` contents).
- `Makefile`: `web`, `build`, `test` targets.
- `.architecture/baseline.json`: architecture rules enforced during review.

**Core Logic:**
- `internal/review/run.go`: review run state machine and pipeline.
- `internal/review/trigger.go`: debounce, eligibility, enqueue, CI gate.
- `internal/review/plan.go`: change plan and route selection.
- `internal/review/verify.go`: second-pass verification.
- `internal/publish/publish.go`: GitHub delivery matrix.
- `internal/jobs/jobs.go`, `internal/jobs/review.go`: queues and workers.
- `internal/store/review.go`: run/lease/outcome persistence.
- `internal/api/router.go`: complete HTTP route table.

**Database:**
- `internal/store/migrations/00001_init.sql` … `00042_review_rules.sql`:
  sequential goose migrations (numbers are not contiguous: 34, 37, 39 are absent).
- `internal/store/store.go`: migration runner and pool/GORM setup.

**Frontend:**
- `web/src/api.ts`: all API calls and wire types.
- `web/src/router.ts`: routes and guards.
- `web/src/stores/live.ts`: SSE connection and resync behavior.
- `web/src/stores/prs.ts`: QA queue state and filters.
- `web/src/styles.css`: global design tokens/styles.

**Testing:**
- Go tests are co-located next to source (`internal/.../*_test.go`, 156 files).
- Vue tests are co-located (`web/src/**/*.test.ts`, 31 files).
- Shared DB test harness: `internal/testutil/pg.go`.
- Review corpus/E2E: `internal/review/e2e_test.go`,
  `internal/review/corpus_eval_test.go`.
- Benchmark fixtures: `internal/reviewbench/testdata/v1/`.

## Naming Conventions

**Files:**
- Go packages use short lowercase names matching the directory (`store`, `api`,
  `review`, `reviewbench`, `llmmodels`).
- Go source files use `snake_case` for multi-word concepts:
  `review_request.go`, `human_verdicts.go`, `ops_evidence.go`,
  `architecture_baseline.go`, `webhook_commands.go`.
- Tests are `*_test.go` and co-located; internal tests sometimes use the
  `_internal_test.go` suffix (`differential_internal_test.go`).
- SQL migrations are zero-padded and sequential: `00042_review_rules.sql`.
- Vue single-file components use `PascalCase.vue` (`PrDetailView.vue`,
  `FilterBar.vue`).
- Vue tests are `*.test.ts` next to the unit (`router.test.ts`,
  `FilterBar.test.ts`).
- Stores/composables use `camelCase` (`useListFilters.ts`, `live.test.ts`).

**Functions/Methods:**
- Exported Go identifiers use `PascalCase`; unexported use `camelCase`.
- Constructor style: `NewX` (`NewRouter`, `NewEnqueuer`, `NewControlClient`,
  `NewReviewClient`, `NewPGPublisher`, `NewBroker`, `NewBox`).
- Handler methods are named after the resource and verb: `s.getSettings`,
  `s.putSettings`, `s.withdrawFinding`, `s.createRepoRule`.
- Store methods are verb-first domain operations: `ClaimReviewRun`,
  `CompleteReviewRun`, `RequeueReviewRun`, `RefreshPR`, `SetPRMergeBase`.
- TypeScript functions/variables use `camelCase`; types and interfaces use
  `PascalCase` (`PRView`, `QASummary`, `ReviewEvent`).

**Variables/Constants:**
- Go constants use `camelCase` for unexported (`controlQueue`, `reviewQueue`,
  `logPhaseClaim`) and `PascalCase` for exported (`ReviewDrainTimeout`,
  `WatchdogInterval`, `DefaultHealthSweepInterval`).
- Status vocabularies are string constants grouped in `internal/store/models.go`
  (`RunQueued`, `RunSucceeded`, `FindingOpen`, `PublishStepCheck`).
- TypeScript union types mirror wire values in lowercase snake_case
  (`'ready_for_human'`, `'changes_requested'`).

**Types:**
- Go row structs live in `internal/store/models.go` and map GORM columns with
  explicit `gorm:"column:..."` tags.
- API DTOs are unexported structs in `internal/api` (`prResponse`,
  `reviewRunDTO`, `findingActionBody`) to keep the wire format decoupled.
- TypeScript wire types are exported from `web/src/api.ts` and use snake_case
  fields matching the JSON.

## Where to Add New Code

**New API endpoint:**
- Primary code: new or existing resource file in `internal/api/` (for example
  `internal/api/review_rules.go`), with a DTO and handler method on `*server`.
- Route registration: `internal/api/router.go` inside the correct authorization
  group (`RequireUser` or `RequireAdmin`); keep static segments before `{id}`.
- Tests: `internal/api/<resource>_test.go`.
- Frontend: add the call and type to `web/src/api.ts`; consume from the relevant
  store or view.

**New persistence query / model:**
- Primary code: domain file in `internal/store/` (for example `prs.go`,
  `review.go`, `rules.go`), or a new `<domain>.go` if the area is new.
- Schema: add the next migration `internal/store/migrations/000NN_description.sql`.
- Constants/row structs: `internal/store/models.go`.
- Tests: `internal/store/<domain>_test.go`; integration tests use
  `internal/testutil/pg.go`.

**New review pipeline phase:**
- Primary code: a focused new file in `internal/review/` (for example
  `internal/review/my_phase.go`) with a typed result.
- Wiring: call it from `Runner.execute` in `internal/review/run.go` at the
  correct phase and respect the existing time/token reserves.
- Persistence: add columns/JSON to `internal/store/models.go` and a migration.
- Tests: `internal/review/my_phase_test.go`; use `internal/review/testdata/`
  for fixtures.

**New background job:**
- Queue/args/InsertOpts: `internal/jobs/jobs.go` (control/publish) or
  `internal/jobs/review.go` (review/health/watchdog).
- Enqueue interface: define a narrow interface in the consumer package and
  implement it in `internal/jobs`.
- Wiring: register the worker in the correct client (`NewControlClient` or
  `NewReviewClient`) and add the enqueuer method.
- Tests: `internal/jobs/*_test.go`.

**New setting:**
- Default: `internal/config/config.go`.
- Key/group/validation: `internal/settings/settings.go` and
  `internal/settings/apply.go`.
- Startup application: `cmd/qa/settings.go` and the process that reads it.
- UI: `web/src/views/SettingsView.vue` and `web/src/api.ts`.

**New provider/platform:**
- Backend: `internal/llmmodels/llmmodels.go` (`DefaultProviders`).
- Frontend: `web/src/llmPlatforms.ts` (must stay in sync).
- Tests: `internal/llmmodels/llmmodels_test.go`, `web/src/llmPlatforms.test.ts`.

**New Vue screen:**
- View: `web/src/views/<Name>View.vue`.
- Route: `web/src/router.ts` with the correct `meta` flags (`admin`,
  `layout: 'bare'`, `flushContainer`).
- Shared state: `web/src/stores/<name>.ts` if multiple components need it.
- API: `web/src/api.ts`.
- Tests: co-located `<Name>View.test.ts`.

**New reusable component:**
- Implementation: `web/src/components/<Name>.vue` (PascalCase).
- Tests: `web/src/components/<Name>.test.ts`.
- Styling: reuse tokens/utilities in `web/src/styles.css` before adding new CSS.

**Utilities:**
- Go shared helpers: prefer the package that owns the concern; only truly
  cross-package test helpers go in `internal/testutil`.
- Frontend pure helpers: `web/src/<helper>.ts` with a co-located test, as
  `status.ts`, `qaQueue.ts` and `runPhase.ts` do.

**Architecture rules/documentation:**
- Engine behavior docs: `README.md` and `docs/`.
- Architecture decisions enforced in review: `.architecture/baseline.json`
  plus a decision document under `docs/` if referenced.
- Process plans/specs: `docs/superpowers/specs/` and `docs/superpowers/plans/`
  using the existing dated naming.

## Special Directories

**`internal/web/dist`:**
- Purpose: Build output embedded into the Go binary.
- Generated: Yes, by `make web` (copies `web/dist`), except `.gitkeep`.
- Committed: Only `.gitkeep`; the built assets are not committed.

**`web/dist`:**
- Purpose: Vite output for the SPA.
- Generated: Yes, by `npm --prefix web run build`.
- Committed: No (covered by `web/.gitignore`).

**`web/node_modules`:**
- Purpose: Installed frontend dependencies.
- Generated: Yes, by `npm ci`.
- Committed: No.

**`docs/superpowers`:**
- Purpose: Dated design specs, implementation plans and spike notes that explain
  why the system evolved the way it did.
- Generated: No.
- Committed: Yes.

**`.worktrees`:**
- Purpose: Local git worktrees used for parallel branch work.
- Generated: Yes, by `git worktree add`.
- Committed: No (must stay gitignored).

**`.planning`:**
- Purpose: GSD workflow artifacts, including this codebase map.
- Generated: Yes, by GSD commands.
- Committed: Yes, unless the project chooses to ignore it.

**`deploy/.env`:**
- Purpose: Local deployment secrets and connection strings.
- Generated/Committed: Local only, never committed; use `deploy/.env.example`
  as the template and never read or quote `.env` contents.

---

*Structure analysis: 2026-12-03*
