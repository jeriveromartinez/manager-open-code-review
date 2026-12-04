# Codebase Concerns

**Analysis Date:** 2026-12-03

## Tech Debt

**Oversized review pipeline function:**
- Issue: `Runner.execute` is a single function of roughly 1,050 lines (`internal/review/run.go:675` through the next function at `internal/review/run.go:1726`). It holds dozens of mutable locals (candidates, attempts, budgets, sessions, reuse state, architecture verdicts) in one scope. `Runner.Run` is another ~250-line control-flow function (`internal/review/run.go:287-537`).
- Files: `internal/review/run.go`
- Impact: Any change to budgeting, fallback, resume, or classification risks an unrelated regression because the state machine is implicit in local variables. Reviewing a diff to this function is hard, and tests must assert through many side effects.
- Fix approach: Extract the attempt loop, the fallback selection, the chunked pass, and the terminal classification into named methods with small input/output structs. Keep `execute` as orchestration only. Low-risk first split: move the `defer` attempt-finish block (`internal/review/run.go:1217-1233`) and candidate selection into helpers.

**God store file mixing five domains:**
- Issue: `internal/store/review.go` is 2,962 lines and contains LLM profiles, QA policies, review runs, leases/attempts, findings/audit, and review artifacts. `SaveQAPolicy` alone spans ~210 lines (`internal/store/review.go:741-954`); `CompleteReviewRun` spans ~150 lines (`internal/store/review.go:2007-2158`).
- Files: `internal/store/review.go`, `internal/store/models.go` (947 lines)
- Impact: The package boundary no longer communicates ownership; schema changes touch a file every feature also touches, producing constant merge conflicts.
- Fix approach: Split by aggregate (`profiles.go`, `policies.go`, `runs.go`, `findings.go`, `artifacts.go`) within the same package first; then consider sub-packages only if the architecture baseline allows it.

**Large, monolithic SPA views:**
- Issue: `web/src/views/AgentsView.vue` (1,988 lines), `ReposView.vue` (1,908), `PrDetailView.vue` (1,866), `TeamsView.vue` (1,091), `LeadView.vue` (925). Each mixes data loading, form state, policy parsing, and presentation.
- Files: `web/src/views/AgentsView.vue`, `web/src/views/ReposView.vue`, `web/src/views/PrDetailView.vue`, `web/src/views/TeamsView.vue`, `web/src/views/LeadView.vue`
- Impact: Slow `vue-tsc` feedback, difficult test setup (the view tests are 1,200+ lines), and duplicated reload/error handling across views.
- Fix approach: Extract policy editors, profile forms, and detail tabs into `web/src/components/` with props/emits; move fetch orchestration into composables next to `web/src/composables/useListFilters.ts`.

**Hand-maintained API contract on the frontend:**
- Issue: `web/src/api.ts` (915 lines) re-declares every server DTO by hand. There is no generated client or shared schema.
- Files: `web/src/api.ts`, `internal/api/*.go` (DTOs are assembled ad hoc in `handlers.go`, `prdetail.go`, `agents.go`, `runs.go`)
- Impact: A renamed JSON field on the server silently produces `undefined` in the UI; TypeScript cannot catch it. This has a direct precedent risk with the large `prDetailResponse` and policy payloads.
- Fix approach: Either generate TypeScript from Go structs (e.g., a small `go:generate` emitting types) or add contract tests that assert required keys for each endpoint, as `web/src/api.test.ts` only covers a subset.

**No lint/format configuration in the repository:**
- Issue: There is no `.golangci.yml`, `staticcheck` config, ESLint, Prettier, Biome, or `.editorconfig`. Conventions are enforced only by README/PR review. `go vet ./...` currently passes (verified in this analysis), but vet is a narrow subset.
- Files: repository root, `web/package.json` (no `lint` or `format` script), `Makefile` (only `web`, `build`, `test`)
- Impact: Unused code, shadowed variables, unchecked errors, and inconsistent Vue/TS formatting can land without detection.
- Fix approach: Add `golangci-lint` with `errcheck`, `staticcheck`, `ineffassign`, and a minimal ESLint/Prettier setup; add `lint` and `format` targets to `Makefile`.

**Test-infra environment coupling:**
- Issue: Database tests start a PostgreSQL testcontainer and fail (not skip) when Docker is unavailable (`internal/testutil/pg.go:113-148`). Some tests are OS/binary-conditional. The suite is the quality gate but is not uniformly runnable on the primary Windows workstation.
- Files: `internal/testutil/pg.go:29-32,113-148`, `internal/review/run_test.go:1538`, `internal/review/differential_test.go:414-424`, `internal/review/tokenbank_test.go:27`, `internal/review/ocr_verify_contract_test.go:19`
- Impact: Local full-suite runs require Docker plus a Linux container for shell-based fakes; silent gaps appear when contributors use `TESTCONTAINERS_ALLOW_SKIP=1`.
- Fix approach: Keep the fail-by-default behavior but provide a documented single container command (already partly in `docs/e2e.md`) and a `make test-linux` target. Avoid personal paths in messages (see below).

**Committed personal path in test diagnostics:**
- Issue: The Docker-unavailable message hardcodes `/Users/julio/.kiri/run/docker.sock` (`internal/testutil/pg.go:142`). It is machine-specific but shipped as product text.
- Files: `internal/testutil/pg.go:139-142`
- Impact: Leaks a developer's local path in a shared repo and is useless to other operators; it also contradicts the repository's current kiri-context workflow.
- Fix approach: Use a generic hint (`set DOCKER_HOST`, `docker context use <name>`) and read an optional env var instead of a literal path.

**Stale documentation contradicting the supported local workflow:**
- Issue: `docs/e2e.md:16` tells Windows developers to run tests through WSL with `DOCKER_HOST=tcp://127.0.0.1:2375`, while the project's documented/current workflow uses the Docker `kiri` context and `docker --context kiri` (see the same file's token-bank section). Historical reports under `.superpowers/` also reference WSL and a TCP socket that does not exist on this machine.
- Files: `docs/e2e.md:7-30`, `docs/e2e.md:44-61`
- Impact: A new contributor follows the first command and gets a connection failure; they then have to discover the working path from a later section.
- Fix approach: Replace the WSL command with the `docker --context kiri` form, and keep one canonical command per platform.

## Known Bugs

No reproducible functional defect was confirmed by static inspection in this pass; `go vet ./...` is clean. The items below are defect-like behaviors with concrete triggers, separated from pure maintainability debt.

**SSE stream reconnects forever after session expiry:**
- Symptoms: The browser keeps opening `/api/events` roughly every few seconds after the session cookie expires or is revoked. The endpoint answers 401 (`auth.RequireUser`, `internal/api/router.go:103`), but `EventSource` retries on any error and `openEventStream` never closes the source.
- Files: `web/src/api.ts` (`openEventStream` at the end of the file), `internal/events/events.go:181-232`, `internal/api/router.go:101-103`
- Trigger: Leave the panel open until the 7-day session expires (`sessionTTL` in `internal/auth/auth.go:29`), or delete the session row.
- Workaround: Reload the page; the app then redirects to login.
- Fix approach: On `onerror`, probe the session (e.g., `GET /api/me`) after a bounded number of failures and close the stream + redirect when it returns 401. Also add a reconnect backoff.

**GitHub App credential cache prevents rotation without a restart:**
- Symptoms: After changing the private key, client secret, or webhook secret in the database (the only way once configured), the running app keeps using the old cached `App` and webhook signature fails or GitHub calls 401 until the process restarts.
- Files: `internal/github/app.go:127-181` (`storeAppProvider` caches on first load and never invalidates), `internal/api/setup.go:51-54` (setup is rejected with 409 once configured, so there is no supported rotation path)
- Trigger: Any credential rotation or accidental re-setup attempt.
- Workaround: Restart the `app` container after writing new ciphertext.
- Fix approach: Add an admin endpoint that re-seals and updates credentials and drops the cache; or invalidate the cache on a settings/version token.

**Differential sandbox availability is cached at first use:**
- Symptoms: If `bubblewrap` is installed or the kernel allows user namespaces after the worker has already started, executable base–head evidence stays disabled (`inconclusive: isolation`) for the process lifetime.
- Files: `internal/review/differential.go:566-583`
- Trigger: Start the worker before the sandbox is usable, then fix the environment without restarting.
- Workaround: Restart the worker.
- Fix approach: Re-probe on a TTL (e.g., once per run or every few minutes) instead of `sync.Once`.

**Slow SSE consumers silently lose events:**
- Symptoms: A client whose channel buffer is full misses updates until the connection drops (only a disconnect triggers `RESYNC`). The UI can show stale PR/run state while the stream is technically healthy.
- Files: `internal/events/events.go:24-34,137-154`, `web/src/stores/live.ts:25-35`
- Trigger: A burst of events (many runs/PRs) with a slow render or throttled tab.
- Workaround: Manual refresh; a network blip forces a resync.
- Fix approach: Count dropped events per subscriber and emit a resync signal, or coalesce event types instead of dropping.

**Operator threshold silently rewritten at startup:**
- Symptoms: A stored `review_stale_after`/`review_timeout` pair saved by an older release is raised at boot (with only a log warning), changing watchdog behavior without the admin re-saving.
- Files: `cmd/qa/settings.go:41-46`, `internal/settings/apply.go:44-53`, README section on `review_stale_after`
- Trigger: Upgrade from a release with a laxer pair rule.
- Workaround: Re-save the intended values in the panel.
- Fix approach: Surface the adjustment in `GET /api/settings` as a pending warning and require an explicit save, rather than silently applying it.

## Security Considerations

**Open setup window, public GitHub App, and first-user-admin bootstrap:**
- Risk: `POST /api/setup/manifest` and `GET /setup/callback` are public while no App is configured. The manifest is created with `Public: true` (`internal/github/manifest.go:48`), and sign-in accepts any GitHub account that completes OAuth (no installation-membership or allowlist check in `internal/auth/auth.go:124-182`). The first user in the table becomes admin (`internal/store/users.go:49-86`). The setup wizard derives the public URL from `Host`/`X-Forwarded-Host` (`internal/auth/publicurl.go:16-32`), and the setup callback has no state binding.
- Files: `internal/api/setup.go:38-131`, `internal/auth/auth.go:124-182`, `internal/auth/publicurl.go:16-32`, `internal/store/users.go:49-86`, `internal/github/manifest.go:33-64`
- Current mitigation: Optional `QA_SETUP_TOKEN` (only when the operator sets it), team-scoped PR visibility (`internal/store/prs.go:513-524`), admin gates on installation/repo/settings routes.
- Recommendations: Require a setup secret by default (or bind setup to loopback), validate `Host` against a configured allowlist, add a one-time nonce to the setup callback, and restrict first-admin claim to the operator (setup token holder) or an explicit `QA_ADMIN_LOGIN`. Restrict sign-in to users with access to at least one installation, and scope `/api/teams` and `/api/users` to what the caller needs.

**Worker secrets inherited by processes that parse untrusted PR content:**
- Risk: `reviewEnv` (`internal/review/ocr_review.go:939-974`) strips provider credentials but forwards everything else from `os.Environ()`, including `QA_DATABASE_URL`, `QA_WORKER_KEY`, and `POSTGRES_PASSWORD`. `childEnv` (`internal/review/agent.go:183-204`) copies the parent environment with the same gap. These child processes consume attacker-controlled diffs. The differential executor gets this right with an explicit allowlist (`internal/review/differential.go:1035-1072`).
- Files: `internal/review/ocr_review.go:936-974`, `internal/review/agent.go:181-204`, `deploy/docker-compose.yml` (worker environment)
- Current mitigation: The worker never receives `QA_MASTER_KEY`; child HOME/XDG dirs are isolated; provider keys are passed explicitly.
- Recommendations: Forward only `PATH`, locale, and the explicit provider variables needed. Strip all `QA_*`, `POSTGRES_*`, and DSN-like variables in both helpers, mirroring `differentialCommonEnvironment`.

**Clone token left on disk in orphaned workspaces:**
- Risk: `Clone` writes the remote URL with the token embedded (`internal/review/git.go:33-53,231-256`) and removes the remote only on the success path. Cleanup is a deferred `os.RemoveAll(workDir)` (`internal/review/run.go:711-712`), which does not run on SIGKILL/OOM. `runStateDir` is documented to survive lost workers (`internal/review/resume.go:247-253`). A killed worker can leave `/tmp/qa/run-N/.git/config` containing a valid read-only installation token (one-hour lifetime), and the state directory contains OCR session data.
- Files: `internal/review/git.go:231-256`, `internal/review/run.go:711-712`, `internal/review/resume.go:247-262`
- Current mitigation: Tokens are read-only, scoped to one repository, and expire in one hour; the terminal path clears `clone_token_enc` in the database (`internal/store/review.go:1405,1830,1875,2074`).
- Recommendations: Pass credentials per git command via `-c http.extraHeader=...` instead of embedding them in the remote; remove the remote on every exit path; sweep `WorkspaceDir` for `run-*`/`run-*-state` at worker startup; create workspaces with `0700`.

**No HTTP timeouts or request-body limits on most routes:**
- Risk: The main server sets only `ReadHeaderTimeout` (`cmd/qa/main.go:213-217`); there is no `ReadTimeout`, `IdleTimeout`, or `MaxHeaderBytes`, and `http.Server` has no default body cap. Only the webhook uses `http.MaxBytesReader` (`internal/github/webhook.go:103-115`). `POST /api/setup/manifest` decodes the body with no limit while unauthenticated (`internal/api/setup.go:57-64`).
- Files: `cmd/qa/main.go:213-217`, `internal/api/setup.go:61`, other handlers using `json.NewDecoder(r.Body)` in `internal/api/*.go`
- Current mitigation: Deployment usually sits behind a Cloudflare tunnel that applies some limits.
- Recommendations: Set `ReadTimeout`, `IdleTimeout`, and `MaxHeaderBytes`; wrap every JSON handler in `http.MaxBytesReader`; exempt only `/api/events` from any write deadline.

**`alert_webhook_url` is marked secret in the UI but stored in plaintext:**
- Risk: The field is `Secret: true` (`internal/settings/settings.go:216-220`), so the panel masks it, but `SaveSettings` writes it verbatim to `app_settings.value` (`internal/store/settings.go:36-53`). Alert URLs commonly embed bearer tokens (Slack/Teams). It is also included in plaintext backups (`deploy/backup.sh`).
- Files: `internal/settings/settings.go:216-220`, `internal/store/settings.go:36-53`, `deploy/backup.sh:45`, `internal/api/settings.go:18-25`
- Current mitigation: Only admins can read `/api/settings`; the database is not exposed publicly.
- Recommendations: Encrypt this (and any future secret-shaped setting) with `crypto.Box` under `QA_WORKER_KEY`/`QA_MASTER_KEY`, store a ciphertext column or a `*_enc` key, and mask on read.

**Worker container runs with `seccomp=unconfined`:**
- Risk: `deploy/docker-compose.yml` disables Docker's seccomp profile for the whole worker so bubblewrap can create user namespaces. That broadens the kernel attack surface for the process that handles untrusted PR content, not just the `bwrap` child.
- Files: `deploy/docker-compose.yml` (worker `security_opt`), `deploy/Dockerfile` (worker target)
- Current mitigation: The container runs as UID 10001, drops no capabilities explicitly but has no added caps, and bubblewrap itself uses `--cap-drop ALL`/`--unshare-all` for the test child.
- Recommendations: Ship a narrow custom seccomp profile that allows `clone`/`clone3` with `CLONE_NEWUSER` and the namespace flags but leaves the rest of the default profile intact; keep `no-new-privileges`.

**Any GitHub user can create a panel session:**
- Risk: OAuth callback has no membership check; a signed-in user with no team can still call `/api/teams` and `/api/users`, which are not scoped (`internal/api/handlers.go:472-496`; `internal/store/users.go:386-425`). They cannot read team PRs, but they can enumerate team names, member logins, avatars, and admin flags.
- Files: `internal/auth/auth.go:124-182`, `internal/api/handlers.go:472-496`, `internal/api/router.go:101-174`
- Current mitigation: PR/repo/stats queries are team-scoped; admin routes are gated.
- Recommendations: Decide explicitly whether sign-in is open; if not, check installation/org membership before creating the first session, and scope team/user listings to shared teams (or admin only).

**Checked and sound (for reference):**
- GitHub webhook HMAC is constant-time and the body is capped at 25 MiB (`internal/github/webhook.go:31-45,102-130`).
- Session tokens are stored as SHA-256 hashes (`internal/store/users.go:88-135`); cookies are `HttpOnly`, `SameSite=Lax`, and `Secure` on HTTPS (`internal/auth/auth.go:61-83`).
- Secrets are sealed with AES-256-GCM (`internal/crypto/box.go`); clone tokens are cleared on terminal runs; `CloneTokenEnc` is deliberately omitted from API DTOs (`internal/api/prdetail.go:14`).
- Untrusted PR text is fenced as `DATA` and the reviewer's tools are denied (`internal/review/context.go:493-611`, `internal/review/agent.go:264-305`).
- The frontend has no `v-html`, `innerHTML` (outside a test cleanup), or `localStorage` token storage.

## Performance Bottlenecks

**Visibility check loads every visible PR per detail/log request:**
- Problem: `visiblePRView` calls `ListVisiblePullRequests` (a query with a lateral join, four correlated count subqueries, and open-finding subqueries) and then scans the slice for the requested ID. Every PR-detail load and every run-log page does this.
- Files: `internal/api/prdetail.go:175-189`, `internal/api/runlog.go:79-119`, `internal/store/prs.go:542-648`
- Cause: Visibility is implemented as "list everything, then search", not as a scoped existence check.
- Improvement path: Add `PRVisibleTo(ctx, user, prID)` using `EXISTS (SELECT 1 FROM team_members ...)` and call it from both handlers; keep `ListVisiblePullRequests` for the list endpoint only.

**`GET /api/prs` is unpaginated and query-heavy:**
- Problem: It returns every visible PR ordered by `updated_at DESC`, each with four correlated `findings` counts, an active-run subquery, and a lateral review-request lookup. There is no `limit`/cursor.
- Files: `internal/store/prs.go:542-648`, `internal/api/handlers.go:382-394`, `web/src/api.ts` (`prs`)
- Cause: The dashboard was built for small installations; filtering happens client-side (`web/src/composables/useListFilters.ts`).
- Improvement path: Add keyset pagination (the run-history endpoint already models it in `internal/store/runhistory.go:85-133`), push filters to SQL, and pre-aggregate open findings in one grouped query.

**SSE costs one goroutine and one 64-slot channel per connected client, uncapped:**
- Problem: `ServeSSE` subscribes every browser connection to a process-wide fan-out; there is no per-user or global connection cap, and each connection holds a goroutine for its lifetime (pings every 25 s).
- Files: `internal/events/events.go:158-232`, `internal/api/handlers.go:498-504`
- Cause: No connection accounting; the broker's mutex also serialises subscribe/unsubscribe and every dispatch.
- Improvement path: Enforce a max connections per user/IP, add an idle timeout, and consider one connection per browser tab group. For larger deployments, shard or replace the in-process fan-out.

**No caching of installation tokens across jobs:**
- Problem: `App.InstallationClient` builds a new `ghinstallation` transport (and therefore a new token request) for each trigger/publish/sync operation; `postInstallationAccessToken` is called directly for read tokens.
- Files: `internal/github/app.go:86-108`, `internal/github/token.go:56-97`
- Cause: Clients are constructed per operation and not pooled.
- Improvement path: Cache an `*gh.Client`/token per installation ID until expiry (with a small mutex map); keep the read-token path separate because it is repository-scoped.

**Architecture analysis doubles the model cost of every reviewed PR:**
- Problem: When architecture analysis is enabled, the worker runs a second OCR invocation over the full range and discards its review output because OCR 1.14.1 has no analysis-only mode; the budget is reserved twice.
- Files: `internal/review/architecture.go`, `docs/phase6-runbook.md:22-38`
- Cause: Upstream OCR limitation.
- Improvement path: Promote only classes with measured value (phase 6), make the analysis opt-in per team, and track `architecture_time_share`/`architecture_token_share` against real usage before enabling broadly.

**Deep clone retries multiply fetch round-trips:**
- Problem: `Clone` starts at depth 1 and doubles to `fetch_depth_max` (default 500), re-fetching both refs at each step until a merge base appears.
- Files: `internal/review/git.go:217-270`
- Cause: Shallow-history merge-base discovery.
- Improvement path: Start at a larger depth for known large histories, or use GitHub's Compare API result to set the depth; keep the bounded retry.

## Fragile Areas

**Review pipeline state machine:**
- Files: `internal/review/run.go:287-537,675-1726`, `internal/review/resume.go`, `internal/review/attempts.go`, `internal/store/review.go:1236-1720`
- Why fragile: Lease ownership, attempt accounting, budget accumulation, resume keys, and terminal persistence are spread across several functions and database predicates. The database enforces some invariants (unique active-run index, lease owner), but the in-memory state is complex.
- Safe modification: Add tests at the store level for the transition being changed and at the E2E level for the user-visible outcome; avoid changing the `defer` attempt-finish block without a matching test.
- Test coverage: Strong (`internal/review/run_test.go` 3,772 lines, `e2e_test.go` 1,578 lines), but the function's size makes coverage hard to reason about.

**OCR/OpenCode output contracts:**
- Files: `internal/review/agent.go:322-647`, `internal/review/ocr_review.go`, `internal/review/ocr_verify.go`
- Why fragile: The code parses vendor JSONL event streams and OCR manifests. Minor upstream format changes can produce empty coverage or misclassified failures. Real-binary contract tests skip when the binaries are not installed (`internal/review/ocr_verify_contract_test.go:19`, `internal/review/tokenbank_test.go:27`), and the Dockerfile pins `@alibaba-group/open-code-review@1.14.1` and `opencode-ai@1.19.0`.
- Safe modification: Bump the pinned version and the fake fixtures together; run the token bank and the OCR contract test inside `qa-control-center-worker:local` before merging.
- Test coverage: Good with fakes; real-binary coverage is conditional.

**Publish durability and idempotency:**
- Files: `internal/publish/durability.go`, `internal/publish/publish.go`, `internal/store/publish.go`
- Why fragile: Delivery is a multi-step sequence (inline comments, summary, resolutions, check, status) guarded by per-PR advisory locks and a persisted cursor. Silent `json.Unmarshal` failures (`internal/publish/durability.go:36-41`) replay completed steps; `w.decrypt` swallows all errors and panics, returning `""` (`internal/publish/publish.go:436-446`), which silently drops a secret from the redactor.
- Safe modification: Always test a crash between any two steps; add a test that corrupts `publish_state` and asserts safe replay; make decryption failure visible (log once) without logging the value.
- Test coverage: Very strong (`internal/publish/publish_test.go` 3,869 lines).

**Process control is platform-conditional:**
- Files: `internal/review/procgroup_unix.go`, `internal/review/procgroup_windows.go`, `internal/review/ocr_review.go:658-830`
- Why fragile: Graceful SIGINT and full process-group kills exist only on Unix; on Windows only the direct child is killed. The production image is Linux, but the development host is Windows, so behavior differs between test runs and production.
- Safe modification: Keep Unix-only tests gated and run the full suite in the Linux worker container before merging; do not assume graceful shutdown semantics on Windows.
- Test coverage: Unix paths are well covered; Windows helpers are only smoke-tested.

**App credentials lifecycle:**
- Files: `internal/github/app.go:127-181`, `internal/api/setup.go:51-55`
- Why fragile: The cached `App` is never invalidated, and setup refuses to run again once configured. Rotating or re-creating the GitHub App requires direct database surgery plus a restart.
- Safe modification: Add a supported rotation endpoint before changing key handling; never add a second cache without an invalidation path.
- Test coverage: Setup tests exist (`internal/api/api_test.go`), but rotation is untested because it is unsupported.

**Architecture rule self-check:**
- Files: `.architecture/baseline.json`, `.architecture/README.md`
- Why fragile: The repository uses its own architecture checker as a baseline. `ARCH-001` forbids `internal/store` -> `internal/review`; currently clean (verified). A future refactor that moves review types into `store` would be flagged by the engine but not by the compiler.
- Safe modification: Run the review engine's architecture check (or inspect imports) when moving packages; update the baseline only with a recorded decision.

## Scaling Limits

**Single app instance assumption:**
- Current capacity: One `app` process; review concurrency defaults to 2 (`internal/config/config.go:84`), configurable from the panel.
- Limit: `settingsMu` is an in-process mutex and the comment explicitly says scaling out needs a PostgreSQL lock (`internal/api/router.go:60-67`). The `storeAppProvider` cache is also per process. Multiple `app` replicas can persist an incoherent settings pair.
- Scaling path: Move settings validation/persistence to a PostgreSQL advisory lock or a serializable transaction; make credential caching invalidation-based; then allow multiple replicas.

**Unbounded tables with no retention policy:**
- Current capacity: Run logs are pruned after 30 days every 6 h by the worker (`internal/store/reviewlog.go:13-16`, `cmd/qa/main.go:410-431`). Sessions, `review_runs`, `review_attempts`, `findings`, `finding_events`, `audit_logs`, `review_requests`, `llm_health_checks`, and `github_artifacts` have no pruning or archival.
- Limit: A long-lived installation accumulates rows and backup size indefinitely; session rows are created on every login and never deleted after expiry (lookup filters `expires_at`, but no cleanup exists in `internal/store/users.go`).
- Scaling path: Add retention jobs for expired sessions and old runs/attempts/events, with configurable windows; partition `review_runs`/`review_run_logs` by month if history must be kept.

**Workspace disk growth after worker loss:**
- Current capacity: One `run-<id>` checkout and one `run-<id>-state` directory per active run under `workspace_dir` (`/tmp/qa` by default).
- Limit: Cleanup is deferred in-process; a SIGKILL/OOM leaves both directories, and the code states that reclaiming them is out of scope (`internal/review/resume.go:247-253`).
- Scaling path: Sweep `WorkspaceDir` at worker startup for directories whose run is terminal or missing, and cap total workspace size with a startup check.

**In-process event fan-out:**
- Current capacity: One broker, 64 events buffered per subscriber, drops on overflow.
- Limit: A large panel deployment with many open tabs multiplies goroutines and drops events; the broker mutex is global.
- Scaling path: Add connection limits and a resync-on-drop protocol; if multiple `app` replicas are introduced, LISTEN/NOTIFY already fans out to each broker, but connection accounting must move to a shared store.

**Database growth from health checks and attempts:**
- Current capacity: `llm_health_checks` gets one row per profile per 6 h; `review_attempts` gets one row per profile attempt.
- Limit: No compaction; reporting queries scan these tables by `checked_at`/`finished_at` indexes, which grow steadily.
- Scaling path: Add retention by age and aggregate older periods into rollup tables if the panel only needs bounded windows.

## Dependencies at Risk

**Two `go-github` major versions in the production binary:**
- Risk: `github.com/google/go-github/v93` is used directly, while `github.com/google/go-github/v88` is pulled in transitively by `github.com/bradleyfalzon/ghinstallation/v2`. `go list -deps ./cmd/qa` confirms both packages are linked, increasing binary size and CVE surface and allowing two subtly different GitHub API behaviors.
- Files: `go.mod:8,44`
- Impact: A security fix must be applied to both majors; type mismatches between the two libraries complicate upgrades.
- Migration plan: Upgrade `ghinstallation` to a release that uses v93, or replace it with a small JWT transport built on v93.

**Unused MySQL driver linked via `gorm.io/datatypes`:**
- Risk: `gorm.io/driver/mysql` and `github.com/go-sql-driver/mysql` are linked into the app because `gorm.io/datatypes` imports the MySQL driver. The product is PostgreSQL-only.
- Files: `go.mod:42,92`; `go mod why -m gorm.io/driver/mysql` points at `internal/api -> gorm.io/datatypes`
- Impact: Extra binary weight, extra CVE surface, and misleading dependency audits.
- Migration plan: Replace `datatypes.JSON` with a small local JSON type (or use `[]byte`/`json.RawMessage` with GORM serializers), then drop `gorm.io/datatypes`.

**Testcontainers is a direct production module dependency:**
- Risk: `github.com/testcontainers/testcontainers-go` and its postgres module are direct requirements (`go.mod:14-15`) even though they are only imported by `internal/testutil`. The indirect tree is large (Docker/Moby, OpenTelemetry, gopsutil).
- Impact: Dependency scanners flag production dependencies that are not in the binary; upgrades are coupled to test tooling. The test helper is also known operationally to leave containers behind when RYUK is disabled.
- Migration plan: Accept it as test-only but document it; periodically clean orphaned containers; consider a build tag or a separate module if supply-chain policy requires it.

**Vendor binary contract pins:**
- Risk: The review quality depends on `@alibaba-group/open-code-review@1.14.1` and `opencode-ai@1.19.0` pinned in `deploy/Dockerfile`. The Go code parses their JSONL/manifest formats; there is no compatibility shim.
- Impact: A forced upgrade (security fix, registry removal) can break classification, coverage parsing, or usage accounting.
- Migration plan: Keep the fake fixtures versioned with the pin; run `TestTokenBank*` and the OCR contract test in the worker image before every bump; document the contract in `internal/review/testdata/README.md`.

**Very new major toolchains across the stack:**
- Risk: Go 1.27.3, Node 24, PostgreSQL 17, Vue 3.5, Vite 8, TypeScript 6, Vitest 5, Pinia 4 (`go.mod:3`, `web/package.json`). Several are recent majors with shorter ecosystem support windows; `^` ranges permit minor upgrades on every `npm ci`.
- Impact: A transitive minor can change behavior without a code change; the lockfile mitigates this but `npm ci` follows the committed lockfile only.
- Migration plan: Pin exact versions in `package.json` (drop `^`) for the build-critical tools, and add a periodic dependency-review task. Keep `package-lock.json` committed (it is).

## Missing Critical Features

**Credential rotation and re-setup:**
- Problem: There is no supported way to rotate the GitHub App private key/client secret/webhook secret or to re-create the App after configuration. `/api/setup/manifest` returns 409 once configured (`internal/api/setup.go:51-54`), and `QA_MASTER_KEY`/`QA_WORKER_KEY` cannot be rotated because existing sealed values are not re-encrypted.
- Blocks: Incident response for key compromise; routine secret rotation; migrating to a new GitHub App.
- Fix approach: Add an admin "Reconfigure App" flow (guarded by current admin + optional setup token) that accepts new credentials, seals them with the master key, clears the provider cache, and audits the change. Add a key-rotation command that re-seals all `*_enc` columns under a new key.

**Phase 6 measurement and promotion of autonomous review:**
- Problem: The verification ladder (`off` -> `dry_run` -> `apply` -> `auto_withdraw`), real-provider measurement of reasoning/caching, the 300-PR corpus target, and architecture-verdict promotion are all pending.
- Blocks: Enabling automatic withdrawal, broader architecture findings, and any claim that the engine is measured rather than only tested against fakes.
- Files: `docs/roadmap.md:155-167`, `docs/phase6-runbook.md` (entire document), README section "Revisión automática"
- Fix approach: Execute the runbook on real PRs and record results in the tracking issue; do not promote by class without the documented sample size and reversal plan.

**Executable differential evidence is Go-only:**
- Problem: Base–head differential evidence runs `go test` and requires a `go.mod`/`_test.go` file (`internal/review/differential.go:812-847`). Non-Go repositories never get executable evidence, even when their policy declares cases.
- Blocks: The strongest evidence class for TypeScript, Python, Java, or Rust repositories.
- Fix approach: Generalize the executor behind a language adapter (command, package/selector syntax, module cache) and keep the same bubblewrap/no-network contract.

**GraphQL contracts are unknown by decision:**
- Problem: OpenAPI/JSON Schema/proto/Go contracts are compared, but GraphQL introspection documents are reported `unknown` rather than diffed (`docs/phase6-runbook.md:117-121`).
- Blocks: Contract compatibility evidence for GraphQL APIs.
- Fix approach: Add a GraphQL SDL parser and structural diff, or keep the limitation documented and excluded from blocking verdicts.

**No support for running multiple app replicas:**
- Problem: See "Scaling Limits" above; the settings save path and credential cache assume one process.
- Blocks: Horizontal scaling of the API/SSE tier and zero-downtime deploys with more than one replica.
- Fix approach: Move cross-process invariants into PostgreSQL (advisory lock for settings, invalidation channel for credentials), then allow replicas.

## Test Coverage Gaps

**Frontend components without tests:**
- What's not tested: `web/src/components/DotLoader.vue`, `DotMeter.vue`, `DotRing.vue`, `FilterTabs.vue`, `KpiCard.vue`, `RoleSwitch.vue`, and `web/src/views/LoginView.vue`.
- Files: those paths
- Risk: Visual/indicator regressions and filter-tab navigation bugs can ship unnoticed; `LoginView` is the first screen a new user sees.
- Priority: Low for the dot indicators (purely visual), Medium for `FilterTabs` and `RoleSwitch`, High for `LoginView` if its redirect logic is non-trivial.

**No coverage measurement or thresholds:**
- What's not tested: There is no `go test -cover`, no Vitest coverage provider, and no CI gate (the project deliberately has no CI test jobs; the gate is local).
- Files: `Makefile`, `web/vite.config.ts`, `web/package.json`
- Risk: Coverage can silently regress in the large `internal/review` and `internal/store` packages; reviewers cannot see which branches the huge `execute` function leaves untested.
- Priority: Medium. Add `-coverprofile` to `make test` and a local HTML report; avoid introducing a CI job if that is a project constraint.

**Conditional skips hide integration coverage:**
- What's not tested: Differential evidence requires `bwrap` + git + Go (`internal/review/differential_test.go:414-424`); the token bank requires `opencode` 1.19 (`internal/review/tokenbank_test.go:27`); OCR contract tests require the real binary (`internal/review/ocr_verify_contract_test.go:19`); shell-based OCR fakes are skipped on Windows (`internal/review/run_test.go:1538`).
- Files: those paths
- Risk: On a default Windows/dev environment, the suite can be green while the production-critical sandbox and vendor-contract paths were never executed. The roadmap notes the full suite gate must run in Linux (`docs/roadmap.md`, rules section).
- Priority: High. Keep the skips (they are legitimate) but make the Linux container run a required step in the PR checklist and record the commands in `docs/e2e.md`.

**`cmd/reviewbench` has no tests:**
- What's not tested: The benchmark CLI entry point (`cmd/reviewbench/main.go`) — argument parsing, manifest/observation loading, seal/reveal plumbing.
- Files: `cmd/reviewbench/main.go`, `internal/reviewbench/*` (library packages do have tests)
- Risk: A breaking CLI change (flag names, output format) can land while the library stays green.
- Priority: Low-Medium. Add a table test around `main`'s argument handling or a small golden-output test.

**No tests for key rotation or setup reconfiguration:**
- What's not tested: The unsupported behavior itself (rotation) and the security properties of the setup window (Host validation, open sign-in, first-admin race).
- Files: `internal/api/setup_test` equivalents live inside `internal/api/api_test.go`; `internal/auth/auth_test.go`
- Risk: Security-sensitive behavior is only covered by happy-path setup tests, not adversarial cases (spoofed `X-Forwarded-Host`, second sign-in before the operator, replay).
- Priority: High if the setup window remains open by default; add tests for the chosen mitigation.

---

*Concerns audit: 2026-12-03*
