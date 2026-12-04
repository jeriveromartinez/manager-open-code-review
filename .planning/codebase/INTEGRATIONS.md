# External Integrations

**Analysis Date:** 2026-12-03

## APIs & External Services

**GitHub (primary integration):**
- GitHub REST API v3 - installations, repositories, pull requests, reviews, comments, checks
  - SDK/Client: `github.com/google/go-github/v93` (`internal/github/`, `internal/publish/`)
  - Base URL: `github_api_url` setting, default `https://api.github.com`; configurable for GitHub Enterprise (`internal/config/config.go`)
  - Auth: GitHub App JWT + installation access tokens via `github.com/bradleyfalzon/ghinstallation/v2`; private key, client secret and webhook secret are AES-256-GCM encrypted with `QA_MASTER_KEY` (`internal/github/app.go`, `internal/crypto/box.go`)
- GitHub GraphQL API - review-thread state and thread resolution
  - Client: custom HTTP client in `internal/github/graphql.go` using an installation token
- GitHub App Manifest flow - creates the App from `/setup`
  - Implementation: `internal/github/manifest.go`; requested permissions `pull_requests:write`, `checks:write`, `contents:read`, `metadata:read`, `statuses:read`, `members:read`, `issues:write`
- GitHub OAuth - user sign-in for the panel
  - Endpoints: `<github_url>/login/oauth/authorize` and `<github_url>/login/oauth/access_token` (`internal/auth/auth.go`)
  - Auth: GitHub App client ID/secret; 7-day `qa_session` HttpOnly cookie
- GitHub Checks API - one check run named `QA Control Center` per head SHA
  - Implementation: `internal/github/checks.go`, `internal/publish/checks.go`
- GitHub Compare API - base/head comparison (`internal/github/compare.go`)
- GitHub webhooks - incoming PR and command events
  - Delivery: `POST /webhooks/github`, HMAC-SHA256 verified against `X-Hub-Signature-256` (`internal/github/webhook.go`)

**LLM inference providers:**
- Closed provider table in `internal/llmmodels/llmmodels.go` (mirrored by `web/src/llmPlatforms.ts`):
  - `openai` - `https://api.openai.com/v1` (OpenAI-compatible)
  - `anthropic` - `https://api.anthropic.com/v1` (Anthropic shape)
  - `opencode` - `https://opencode.ai/inference/openai/v1` (OpenAI-compatible)
  - `opencode-go` - `https://opencode.ai/inference/go/openai/v1` (OpenAI-compatible)
  - `google` - `https://generativelanguage.googleapis.com/v1beta` (Google shape)
  - `openrouter` - `https://openrouter.ai/api/v1`
  - `commandcode` - `https://api.commandcode.ai/provider/v1`
  - `groq` - `https://api.groq.com/openai/v1`
  - `mistral` - `https://api.mistral.ai/v1`
  - `deepseek` - `https://api.deepseek.com`
  - `moonshotai` - `https://api.moonshot.ai/v1`
  - `zai` - `https://api.z.ai/api/paas/v4`
  - `xai` - `https://api.x.ai/v1`
  - `togetherai` - `https://api.together.xyz/v1`
  - `fireworks-ai` - `https://api.fireworks.ai/inference/v1`
  - SDK/Client: direct HTTP model-list and minimal chat probes in `internal/llmmodels`; review execution shells out to `ocr` with the provider endpoint injected per run (`internal/review/ocr_review.go`)
  - Auth: per-profile API key, encrypted with `QA_WORKER_KEY`, never returned by the API

**Alert delivery:**
- Generic outbound webhook - `POST` JSON `{id, severity, code, message, values, timestamp}` to `alert_webhook_url`; empty means log-only (`internal/monitor/notify.go`)

**Tunneling:**
- Cloudflare Tunnel (`cloudflared`) - optional Compose `tunnel` profile for public ingress
  - Auth: `CLOUDFLARE_TUNNEL_TOKEN` environment variable (`deploy/docker-compose.yml`)

## Data Storage

**Databases:**
- PostgreSQL 17
  - Connection: `QA_DATABASE_URL`
  - Client: `pgx` v5 pool shared by GORM, goose and River (`internal/store/store.go`)
  - Schema: 39 embedded goose migrations in `internal/store/migrations/`, plus River's own tables
  - Database name in Compose: `qa_control_center`
- PostgreSQL `LISTEN/NOTIFY` - live event bus on channel `qa_events`, fanned out over SSE (`internal/events/events.go`)

**File Storage:**
- Local filesystem only - review workspaces under `workspace_dir` (default `/tmp/qa`), git clones and bubblewrap temp dirs (`internal/review/`, `internal/config/config.go`)
- Docker named volume `opencode-data` persists OpenCode auth inside the worker
- Docker named volume `backups-data` stores `pg_dump` custom-format archives (`deploy/docker-compose.yml`, `deploy/backup.sh`)

**Caching:**
- None (no Redis or Memcached)
- LLM prompt caching is delegated to providers that accept `prompt_cache_key`; only OpenAI-compatible providers receive it (`internal/llmmodels.SupportsPromptCache`)

## Authentication & Identity

**Auth Provider:**
- GitHub OAuth (custom implementation)
  - Flow: `/auth/login` → GitHub authorize → `/auth/callback` → GitHub user API → local `users` row (`internal/auth/auth.go`)
  - Sessions: signed-in user resolved from `qa_session` cookie; CSRF state cookie `qa_oauth_state` with 10-minute TTL
  - Roles: global `users.is_admin` plus per-team roles `lead`, `qa`, `developer` (`internal/store/models.go`)

**Service-to-service:**
- GitHub webhooks: HMAC-SHA256 signature verification (`internal/github/webhook.go`)
- Secrets at rest: AES-256-GCM with distinct `QA_MASTER_KEY` (GitHub App credentials) and `QA_WORKER_KEY` (LLM keys, clone tokens) (`internal/crypto/box.go`)

## Monitoring & Observability

**Error Tracking:**
- None detected (no Sentry, OpenTelemetry exporter, or hosted error tracker wired)

**Logs:**
- `log/slog` JSON logs to stdout, collected by the container runtime (`cmd/qa/main.go`, all packages use `slog`)
- Review run logs persisted in PostgreSQL table `review_run_logs` and streamed to the UI over SSE (`run.log`) and `GET /api/review-runs/{id}/logs`
- Worker exposes `GET /healthz` and `GET /metrics` as custom JSON (not Prometheus exposition) on `worker_health_addr`, default `:9090` (`internal/worker/worker.go`)
- `qa monitor` polls those endpoints, tracks transitions, and alerts via log and optional webhook (`internal/monitor/`)

## CI/CD & Deployment

**Hosting:**
- Self-hosted Docker Compose stack (`deploy/docker-compose.yml`): `app`, `worker`, `postgres`; optional profiles `monitor`, `backup`, `tunnel`
- No cloud provider SDK or managed hosting dependency

**CI Pipeline:**
- None - `.github/` contains only `pull_request_template.md`; there are no workflow files, so tests, lint and builds run locally
- Images are built locally by Compose (`deploy/Dockerfile`, targets `app` and `worker`)

**Backup:**
- `backup` Compose profile runs `deploy/backup.sh` daily at 03:00 UTC via `pg_dump --format=custom` with `pg_restore --list` verification and `backup_retention` from `app_settings`
- `deploy/restore.sh` restores from a verified archive

**Integrations:**
- `cloudflare/cloudflared` optional tunnel; ingress expected at `http://app:8080`

## Environment Configuration

**Required env vars:**
- `QA_DATABASE_URL` - PostgreSQL DSN (all processes)
- `QA_WORKER_KEY` - base64 32-byte key (app + worker)
- `QA_MASTER_KEY` - base64 32-byte key (app only)
- `POSTGRES_PASSWORD` - postgres container only; must match the DSN

**Optional env vars:**
- `QA_SETUP_TOKEN` - requires a token on `POST /api/setup/manifest`
- `CLOUDFLARE_TUNNEL_TOKEN` - tunnel profile only
- `TESTCONTAINERS_ALLOW_SKIP` - test-only opt-out when Docker is unavailable

**Secrets location:**
- `deploy/.env` - present and gitignored; not inspected
- At rest in PostgreSQL, encrypted: GitHub App private key/client/webhook secrets (`QA_MASTER_KEY`) and LLM API keys/clone tokens (`QA_WORKER_KEY`)
- Never in argv or logs: run logs redact tokens, API keys and URL-embedded credentials (`internal/publish/redact.go`, `internal/review/` log scrubbing)

## Webhooks & Callbacks

**Incoming:**
- `POST /webhooks/github` - App webhook for `pull_request`, `pull_request_review_comment`, `pull_request_review_thread`, `issue_comment`, `check_suite`, `check_run`, `status`; installation events are delivered implicitly by GitHub (`internal/github/manifest.go`, `internal/github/webhook*.go`)
- `GET /setup/callback` - GitHub App manifest conversion callback
- `GET /auth/callback` - GitHub OAuth callback

**Outgoing:**
- GitHub REST/GraphQL writes: check runs, PR reviews, inline review comments, summary comment edits, thread resolution, review requests (`internal/publish/`, `internal/github/`)
- Generic alert webhook `POST` to `alert_webhook_url` (`internal/monitor/notify.go`)
- HTTPS requests to the selected LLM provider for health probes and review inference
- Git over HTTPS to `git_base_url` (default `https://github.com`) using short-lived installation tokens for read-only clones

---

*Integration audit: 2026-12-03*
