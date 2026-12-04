# Technology Stack

**Analysis Date:** 2026-12-03

## Languages

**Primary:**
- Go 1.27.3 - Entire backend, CLI commands, worker, monitor, migrations runner (`go.mod` module `github.com/jeriveromartinez/qa-control-center`)
- TypeScript 6.0.3 (strict, ES2022) - Vue SPA in `web/src/`

**Secondary:**
- Vue Single File Components - UI templates and styles (`web/src/**/*.vue`)
- SQL (PostgreSQL 17 dialect) - 39 embedded goose migrations in `internal/store/migrations/`
- POSIX shell - deployment, backup and restore scripts in `deploy/*.sh`

## Runtime

**Environment:**
- Go single binary `qa` with subcommands `serve`, `worker`, `migrate`, `monitor`, `healthcheck` (`cmd/qa/main.go`)
- Optional benchmark CLI `reviewbench` (`cmd/reviewbench/main.go`)
- Node.js 24 - build stage for the SPA; runtime for the worker image because `ocr` and `opencode` are Node CLIs (`deploy/Dockerfile`)
- PostgreSQL 17 - state, River job queue and `LISTEN/NOTIFY` events (`deploy/docker-compose.yml`)

**Package Manager:**
- Go modules - `go.mod`, `go.sum` (lockfile present)
- npm - `web/package.json`, `web/package-lock.json` (lockfile present)

## Frameworks

**Core backend:**
- `github.com/go-chi/chi/v5` v5.5.0 - HTTP router and API composition (`internal/api/router.go`)
- `gorm.io/gorm` v1.31.2 + `gorm.io/driver/postgres` v1.6.3 - data access on top of a shared pgx pool (`internal/store/store.go`)
- `github.com/jackc/pgx/v5` v5.13.0 - PostgreSQL pool, `LISTEN/NOTIFY`, shared by GORM, goose and River
- `github.com/pressly/goose/v3` v3.30.1 - embedded SQL migrations (`internal/store/store.go`, `internal/store/migrations/`)
- `github.com/riverqueue/river` v0.51.2 - PostgreSQL-backed job queues: `control`, `review`, `publish`, `llm_health` (`internal/jobs/jobs.go`)
- `github.com/google/go-github/v93` v93.0.0 - GitHub REST client (`internal/github/`)
- `github.com/bradleyfalzon/ghinstallation/v2` v2.19.0 - GitHub App JWT and installation tokens (`internal/github/app.go`, `internal/github/token.go`)
- `go.yaml.in/yaml/v3` v3.0.6 - YAML parsing for per-repository review rules
- Standard library `crypto/aes` + `cipher.GCM` - AES-256-GCM secret encryption (`internal/crypto/box.go`)

**Frontend:**
- Vue 3.5.45 - SPA (`web/src/App.vue`, `web/src/main.ts`)
- Vue Router 4.6.5 - routes in `web/src/router.ts`
- Pinia 4.1.0 - stores in `web/src/stores/` (`live.ts`, `prs.ts`, `session.ts`)
- Vite 8.3.8 - dev server and production bundling (`web/vite.config.ts`)
- vue-tsc 3.3.14 - type checking during `npm run build`

**Testing:**
- Go standard `testing` package - `*_test.go` beside every package
- `github.com/testcontainers/testcontainers-go` v0.45.0 + postgres module - real PostgreSQL 17 in tests (`internal/testutil/pg.go`)
- Vitest 5.1.1 - unit tests for the SPA (`web/package.json`, config in `web/vite.config.ts`)
- `@vue/test-utils` 2.6.0 + jsdom 31.0.1 - Vue component tests

**Build/Dev:**
- `Makefile` - `make web` (npm ci + Vite build + copy into `internal/web/dist`), `make build` (Go binary), `make test` (Go + Vitest)
- Multi-stage Docker build (`deploy/Dockerfile`) with targets `app` and `worker`
- Docker Compose v2 (`deploy/docker-compose.yml`)

## Key Dependencies

**Critical:**
- `github.com/riverqueue/river` - every asynchronous flow (sync, review, publish, LLM health) is a River job; losing it stops the pipeline
- `github.com/google/go-github/v93` + `ghinstallation` - all GitHub reads and writes depend on these versions
- `github.com/jackc/pgx/v5` - single pool shared by GORM, goose, River and the event broker
- `@alibaba-group/open-code-review` (`ocr`) 1.14.1 - external review engine invoked by the worker
- `opencode-ai` (`opencode`) 1.19.0 - fallback engine for LLM health probes

**Infrastructure:**
- `github.com/testcontainers/testcontainers-go` - requires Docker for integration tests unless `TESTCONTAINERS_ALLOW_SKIP=1`
- `deploy/backup.sh` / `deploy/restore.sh` - `pg_dump`/`pg_restore` custom-format backups
- `cloudflare/cloudflared:latest` - optional public ingress (`tunnel` profile)
- `bubblewrap` + Go toolchain inside the worker image - sandboxed differential test evidence (`internal/review/differential.go`)

## Configuration

**Environment:**
- Runtime config loaded in `internal/config/config.go`:
  - `QA_DATABASE_URL` - required PostgreSQL connection string
  - `QA_MASTER_KEY` - base64 of exactly 32 bytes; required by `serve`; encrypts GitHub App credentials only
  - `QA_WORKER_KEY` - base64 of exactly 32 bytes; required by `app` and `worker`; encrypts LLM API keys and clone tokens
  - `QA_SETUP_TOKEN` - optional hardening for `/setup`
  - `CLOUDFLARE_TUNNEL_TOKEN` - optional, consumed by the `tunnel` Compose service
  - `POSTGRES_PASSWORD` - consumed only by the `postgres` container; must match `QA_DATABASE_URL`
- All other settings (listen address, reconciliation, review, worker, alerts, backups) are seeded from defaults and overridden by the `app_settings` table; legacy `QA_*` env vars are ignored with a startup warning (`config.LegacyEnvKeys`)
- `deploy/.env` exists and is gitignored; contents are environment-specific and were not inspected

**Build:**
- `web/vite.config.ts` - dev proxy for `/api`, `/auth`, `/setup`, `/webhooks` to `http://localhost:8080`; Vitest `jsdom` + globals
- `web/tsconfig.json` - `strict`, `noUnusedLocals`, `noUnusedParameters`, `noEmit`, `verbatimModuleSyntax`
- `deploy/Dockerfile` - Node 24 build stage, Go 1.27 build stage, `node:24-trixie-slim` worker runtime, `debian:bookworm-slim` app runtime

## Platform Requirements

**Development:**
- Go 1.27+ toolchain
- Node.js 24+ and npm
- Docker (required by testcontainers for database tests; `TESTCONTAINERS_ALLOW_SKIP=1` opts out)
- `git` on PATH for review tests and local worker runs

**Production:**
- Docker Compose v2 on Linux
- PostgreSQL 17 container or compatible server
- Worker container must run with `security_opt: seccomp=unconfined` for bubblewrap user namespaces; `stop_grace_period: 90s` for graceful drain
- Ports: `8080` (app), `9090` (worker health/metrics), optional `127.0.0.1:2000` (cloudflared metrics)
- OpenSSL to generate the two 32-byte keys

---

*Stack analysis: 2026-12-03*
