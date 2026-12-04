# Stack Research

**Domain:** Automated pull-request review pipeline — reliable 100% file coverage for large diffs at >200 PRs/day
**Researched:** 2026-12-02
**Overall confidence:** HIGH on the platform/queue/retry choices; MEDIUM on vendor-specific large-PR behavior (vendors document outcomes, not internals)

## Executive Recommendation

Do not replatform. The existing Go 1.27 + PostgreSQL 17 + River + OCR stack is the right base for this volume. The reliability gap is not a missing database or queue product; it is that one long `review_run` job owns the whole PR, chunks run sequentially inside it, and coverage is inferred from the run outcome rather than driven from a per-unit ledger.

The 2026 standard pattern for this workload is **durable unit-level work + provider-aware admission control + a coverage ledger used as the source of truth**. Concretely:

1. Keep `review_run` as the orchestrator, but split plan units and large-file chunks into first-class River `review_unit` jobs, inserted atomically with the unit ledger row.
2. Put a circuit breaker and a per-profile rate/concurrency limiter in front of every OCR invocation; keep the existing cross-profile fallback chain.
3. Make chunking adaptive on `context_length`/`too_large` instead of failing the file.
4. Expose coverage, queue, and provider metrics in Prometheus format on the existing worker port while keeping the current JSON endpoint.
5. Bump OCR to 1.14.8 and opencode to 1.19.6; neither upstream release adds native large-file chunking, so the project's hunk-aware chunker remains required.

Do **not** add Redis, Temporal, Kafka, an LLM gateway, or a full OpenTelemetry/Grafana stack for this milestone. Each adds a failure domain the current volume does not justify, and the project already has the two things that matter: a transactional PostgreSQL queue and a persisted per-run unit table.

## Recommended Stack

### Core Technologies — keep, with version bumps

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| Go | 1.27.3 (existing) | Worker, orchestrator, metrics | Current toolchain; `log/slog` and `context` are the right primitives for per-unit deadlines | HIGH |
| PostgreSQL | 17 (existing) | State, River queue, unit ledger, coverage JSON | One transactional store for job enqueue + ledger write is the core reliability property | HIGH |
| River | v0.51.2 (existing, latest) | Durable job queue | Per-queue `MaxWorkers`, unique jobs, `InsertManyTx` atomicity, priorities, retry policy, soft stop. No upgrade needed. | HIGH |
| `@alibaba-group/open-code-review` (`ocr`) | **1.14.8** (from 1.14.1) | Native review engine | Latest patch line. 1.14.5 adds review coverage to PR/MR summaries; 1.14.4 persists retry reports; 1.14.7 captures analysis attempts. No release adds native large-file chunking. | HIGH |
| `opencode-ai` (`opencode`) | **1.19.6** (from 1.19.0) | LLM health/fallback engine | Latest patch; keep only after the health probe smoke test passes in the worker image | MEDIUM |
| `pgx` | v5.13.0 (existing) | Pool, `LISTEN/NOTIFY` | Already shared by GORM, goose, River. Configure the pool explicitly (see below). | HIGH |

### Supporting Libraries — add

| Library | Version | Purpose | When to Use | Confidence |
|---------|---------|---------|-------------|------------|
| `github.com/sony/gobreaker/v2` | **v2.4.0** | Per-profile circuit breaker | Always. One breaker per LLM profile; open on consecutive provider failures, half-open probe after a delay. Zero runtime dependencies. | HIGH |
| `github.com/prometheus/client_golang` | **v1.25.0** | Prometheus exposition | Always. Add `GET /metrics/prometheus` on the existing worker port; leave the JSON `/metrics` contract untouched. | HIGH |
| `golang.org/x/time` | **v0.16.0** | Per-profile request rate limiting | Always when a profile has RPM/TPM limits. One `rate.Limiter` per profile ID. | HIGH |
| `golang.org/x/sync` | **v0.25.0** (already indirect) | `semaphore.Weighted`, `errgroup` | Only inside a single process for per-profile concurrency. Prefer River unit jobs for durability; use the semaphore to cap in-flight OCR subprocesses. | HIGH |
| `github.com/pkoukk/tiktoken-go` + `tiktoken-go-loader` | v0.1.8 + v0.0.2 | Pre-flight token estimation | **Optional.** Add only if chunk packing is measured as the bottleneck. Must use `tiktoken_loader.NewOfflineLoader()`; the default loader downloads BPE files at runtime. Never use it as the billing source — OCR's reported usage is authoritative. | MEDIUM |
| `github.com/bluekeyes/go-gitdiff` | v0.9.0 | Full unified-diff parsing | **Optional.** The existing `-U0` single-path parser is sufficient. Use this only if the pipeline needs full-patch parsing, rename metadata, or binary fragment handling. | MEDIUM |
| `github.com/tsenart/vegeta/v12` | v12.13.0 | Burst/load testing | Dev tool, not runtime. Drive 50–100 webhook events in a short window and assert all PRs enqueue and finish with complete coverage. | MEDIUM |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| `golangci-lint` v2.15.0 | Local lint gate | The repo currently has no lint config (`CONCERNS.md`). Add `errcheck`, `staticcheck`, `ineffassign`, `govet`; run locally, not in CI (project rule). |
| Existing `testcontainers-go` v0.45.0 | Postgres integration tests | Keep; clean orphaned containers per the project's kiri workflow. |
| Existing `cmd/reviewbench` | Deterministic corpus replay | Extend with golden coverage assertions (required vs covered vs pending). This is the regression gate for chunking changes. |
| `vegeta` v12.13.0 | Load/burst tests | Run against a local compose stack; assert queue drain and coverage, not just HTTP 202s. |

## Installation

Proposed (per project rules, ask before adding dependencies):

```bash
# Resilience and observability
go get github.com/sony/gobreaker/v2@v2.4.0
go get github.com/prometheus/client_golang@v1.25.0
go get golang.org/x/time@v0.16.0

# Optional: token-aware chunk packing (offline loader is mandatory in the worker image)
go get github.com/pkoukk/tiktoken-go@v0.1.8
go get github.com/pkoukk/tiktoken-go-loader@v0.0.2

# Dev-only load test
go install github.com/tsenart/vegeta/v12@v12.13.0
```

`prometheus/client_golang` v1.25.0 requires Go 1.26+; the project's Go 1.27.3 satisfies it. Run `go mod tidy` and review the new indirect tree before committing.

## Stack Patterns

### Pattern 1: Unit-level River jobs, orchestrator stays thin

**What:** Keep `review_run` as the per-PR orchestrator. Build the plan, then insert one `review_unit` job per plan unit and per large-file chunk. Each job writes its result to `review_units` and exits. A run-level aggregator computes coverage only after every required unit is terminal.

**Why:**
- A single 45-minute job monopolizes one of the few `review` workers; at 200 PRs/day with bursts, queue latency grows even when provider capacity exists.
- River retries a unit independently; completed units are reused through the existing `review_units` table. The current in-process sequential loop restarts from the run boundary.
- Per-profile circuit breakers and rate limits act on the unit, not on the whole PR.
- Coverage becomes computable from the ledger, not inferred from "the job returned".

**River mechanics (verified):**
- `river.InsertManyTx` inserts a batch atomically with a transaction; a rollback rolls back the jobs. Use it in the same transaction that writes the run/unit rows.
- `UniqueOpts{ByArgs: true, ByQueue: true, ByState: [...]}` makes re-enqueue from the reconciler idempotent. Keep `available`, `pending`, `running`, `scheduled`, `retryable` in `ByState`, matching the existing `ReviewRunArgs` pattern.
- `MaxWorkers` is per queue **per process**; total parallelism is `MaxWorkers × replicas`. Do not assume one process.
- `Priority` orders jobs within a queue (1 highest). Map planner priority: critical=1, high=2, normal=3. Critical units get the first slots when the run deadline is tight.
- `Worker.Timeout` supports a per-job timeout; use `min(run deadline, configured unit timeout)` rather than a fixed 30 minutes for every unit.

**Completion:** each unit job, after writing its completed row, enqueues a `review_finalize` job for the run with `UniqueOpts.ByArgs` (one live finalize job per run). The finalize job re-reads the ledger: if any required unit is still pending it exits, and the next unit completion enqueues another finalize; if all are terminal it writes the run outcome and coverage. This avoids needing a parent/child wait primitive and survives a worker crash between unit completion and finalization.

**Watchdog:** the orchestrator exits after enqueuing. Keep the run in `reviewing`, write unit start/finish lines to `review_run_logs`, and let the existing stale-run watchdog judge progress from the ledger and logs rather than from the orchestrator goroutine.

**Sketch:**

```go
type ReviewUnitArgs struct {
    RunID   uint   `json:"run_id"`
    UnitKey string `json:"unit_key"`
    Kind    string `json:"kind"`   // "plan" | "chunk"
    Path    string `json:"path"`
}

func (ReviewUnitArgs) Kind() string { return "review_unit" }

func (ReviewUnitArgs) InsertOpts() river.InsertOpts {
    return river.InsertOpts{
        Queue:       unitQueue,
        MaxAttempts: 5,
        Priority:    priorityFor(/* planner priority */),
        UniqueOpts: river.UniqueOpts{
            ByArgs:  true,
            ByQueue: true,
            ByState: []rivertype.JobState{
                rivertype.JobStateAvailable, rivertype.JobStatePending,
                rivertype.JobStateRunning, rivertype.JobStateScheduled,
                rivertype.JobStateRetryable,
            },
        },
    }
}
```

**Queue sizing for 200 PRs/day:**

| Queue | MaxWorkers | Rationale |
|-------|-----------|-----------|
| `review` (orchestrator) | 4–6 | Planning, cloning, aggregation; short compared with LLM work |
| `review_unit` | 8–12 | Long OCR calls; the actual throughput pool |
| `publish` | 2–4 | GitHub rate limits; publication is bursty |
| `control` | 4 | Existing default |

Little's law sanity check: 200/day = 8.3 PRs/hour. At a 20-minute p95, average concurrency is ~2.8; at 45 minutes, ~6.2. A 2–3× burst factor gives 8–12 unit workers. The real ceiling is provider RPM/TPM, not PR count.

**pgx pool:** `pgxpool` defaults to `max(4, runtime.NumCPU())` connections. At 8–12 workers plus app/control traffic this is too small. Use `pgxpool.ParseConfig`, set `MaxConns` to at least `sum(MaxWorkers) + 10` (e.g., 40), and verify PostgreSQL `max_connections`. This is a concrete scaling bug waiting at the current default.

### Pattern 2: Circuit breaker + typed failure classes, not regex-only retries

**What:** Classify every OCR failure into a closed set before deciding what to do. Keep the existing candidate/fallback loop; wrap each profile attempt with a `gobreaker` breaker and a per-profile limiter.

| Class | Examples | Action |
|-------|----------|--------|
| `transient` | 408/409/425/500/502/503/504/529, connection reset, EOF, timeout | Retry via River; breaker counts it |
| `rate_limited` | 429, quota/resource exhausted | Wait for `Retry-After` if present; otherwise River backoff; breaker counts it |
| `auth` | 401/403, invalid key | Mark profile unhealthy, open breaker, move to next profile |
| `context_length` | prompt too long, context overflow | **Do not** fall back; shrink the chunk and retry (Pattern 3) |
| `budget` | token budget exhausted | Stop; terminal `token_budget`; policy decides escalate/waive |
| `content` | unsupported language, unparseable input | Terminal; no retry |
| `unknown` | unrecognized error | Fail fast; do not burn budget on an unexplained error |

**Why `gobreaker/v2` and not a bigger resilience framework:** it has zero runtime dependencies and the exact state machine needed (closed/open/half-open, `ReadyToTrip`, `IsSuccessful`, `IsExcluded`). Use `IsExcluded` so `context_length`, `budget`, and `content` do not open a provider circuit. `failsafe-go` v0.9.8 is the alternative when you want retry + breaker + bulkhead + fallback composed in one policy, but it pulls gRPC/protobuf and a larger tree; not justified here.

**Do not double-retry.** OCR 1.14.4+ already persists its own retry reports. Let River own job/unit retries (attempt^4 seconds with up to 10% jitter) and use the breaker only for admission. Nested retry layers multiply provider load during an incident.

**Rate limiting:** one `rate.Limiter` per profile for RPM, plus `semaphore.Weighted` for in-flight concurrency. On 429, if the provider exposes `Retry-After`, wait that long; Anthropic's API documents this behavior and token-bucket semantics, and the same pattern applies to OpenAI-compatible providers. Do not sleep inside a worker slot for long waits — return the error and let River schedule the retry.

### Pattern 3: Adaptive hunk-aware chunking

The existing `diffchunks.go` is already better than most industry implementations: it parses `-U0`, groups hunks, creates synthetic parent/commit pairs, and rejects renames. Keep it. Change the failure behavior:

1. Start at 30% of `--max-tokens` (current).
2. On `context_length` or a chunk still excluded as `too_large`, halve the byte budget and retry, up to 3 shrinks; floor at a minimum useful size (e.g., 2 KB).
3. Split at hunk boundaries first. Only if a single hunk exceeds the budget, split it by lines with 3–5 lines of overlap on each side.
4. Mark the file `reviewed_by_parts` only when **every** part succeeded. Any failed part → `not_reviewed` with the specific reason; never silently reduce the denominator.
5. Persist each successful part as a `review_units` row keyed by content hash + base/head + policy/profile scope (the existing `unitKey` already includes the diff fingerprint). A retry reuses parts.

**Why not a generic text splitter:** a diff split at an arbitrary byte boundary can produce an invalid patch or lose the hunk header, so the engine reviews less than it thinks. Hunk-aware splitting preserves a valid synthetic comparison. CodeRabbit's own diff reader bounds file count, patch size, line length, and fetch time, and refuses rather than silently truncating; the project should mirror that truthfulness with an explicit `diff_too_large` reason.

**Large-diff ingestion bounds:**
- Per-file `git diff -U0 -- <path>` (current); never build one whole-PR diff string.
- Bound file count (planner already caps local work at 500), per-file patch bytes (e.g., 10 MiB), line length (e.g., 10k chars), and fetch time (e.g., 60 s).
- If a bound is exceeded, record `diff_too_large` / `excluded_by_bound` in coverage and alert. A truncated diff must never look like a complete review.

### Pattern 4: Coverage ledger and per-file observability

**Source of truth:** `review_runs.coverage` (per-file status/method/reason) + `review_units` (per-unit result and usage). The dashboard already renders this; do not create a second truth.

**Prometheus metrics** — expose at `GET /metrics/prometheus` on the existing worker port; keep `GET /metrics` JSON unchanged. Follow Prometheus naming: base units, `_total` for counters, no high-cardinality labels.

| Metric | Type | Labels | Purpose |
|--------|------|--------|---------|
| `qa_review_files_total` | counter | `status`, `reason`, `method` | Per-file terminal outcomes; the coverage SLI numerator/denominator |
| `qa_review_required_files_pending` | gauge | `queue` or none | Required files currently without a terminal status |
| `qa_review_runs_total` | counter | `status`, `error_code` | Succeeded/inconclusive/failed trend |
| `qa_review_run_duration_seconds` | histogram | `status` | Detect budget pressure |
| `qa_queue_jobs` | gauge | `queue`, `state` | available/running/retryable/discarded |
| `qa_queue_oldest_pending_seconds` | gauge | `queue` | Stall detection |
| `qa_llm_attempts_total` | counter | `profile`, `provider`, `outcome` | Provider health and fallback rate |
| `qa_llm_attempt_duration_seconds` | histogram | `provider`, `outcome` | Timeout tuning |
| `qa_profile_circuit_state` | gauge | `profile` | 0 closed, 1 half-open, 2 open |
| `qa_review_chunks_total` | counter | `status`, `reason` | Chunk success/shrink/failure |
| `qa_worker_heartbeat_timestamp_seconds` | gauge | none | Liveness independent of queue load |

**Cardinality rule:** never label by `run_id`, PR number, file path, or repository. Keep per-PR detail in PostgreSQL and the Vue dashboard. Labels above are bounded by queue/profile/status/reason sets.

**Alerts (existing monitor can evaluate these):**
- A run reaches a terminal state with `pending_required > 0` → page/alert immediately; this is the invariant the milestone is about.
- `qa_queue_oldest_pending_seconds{queue="review_unit"} > 1800` for 10 minutes.
- `qa_queue_jobs{state="discarded"} > 0` for any queue.
- `qa_profile_circuit_state == 2` (open) for >10 minutes.
- Coverage ratio over a rolling window < 1.0 for required files.

### Pattern 5: Coverage reconciliation, not fire-and-forget

The unit ledger enables a reconciler that is cheap and idempotent:

1. Desired state: every assigned PR at its current head SHA with a coverage-complete review.
2. Actual: persisted `review_units` rows plus `review_runs.coverage`; expected: the plan's required unit set.
3. Divergence: required file with `failed_transient`, `skipped_budget`, or missing unit → insert a `review_unit` job (unique key prevents duplicates) with the next eligible profile.
4. Terminal divergence: after the retry/escalation budget, mark `inconclusive` with `coverage_incomplete`, list the reasons, and alert. Do not retry forever, and do not claim success.

This is the "reconciliation controller" already described in `FEATURES.md`; the stack recommendation is to implement it on River unique jobs rather than a new scheduler.

## Alternatives Considered

| Category | Recommended | Alternative | When to Use Alternative |
|----------|-------------|-------------|-------------------------|
| Durable queue | River v0.51.2 | Temporal | Multi-service sagas, long human workflows, or hundreds of thousands of jobs/day. Overkill here; new cluster and operational surface. |
| Durable queue | River | Asynq/Redis, pgmq | You already run Redis and need sub-millisecond dispatch. Adds a second datastore and loses transactional enqueue with the ledger. |
| Circuit breaker | `sony/gobreaker/v2` | `failsafe-go` v0.9.8 | You want retry + breaker + bulkhead + fallback in one policy and accept its gRPC/protobuf dependency tree. |
| In-process retry | River retry policy | `cenkalti/backoff` v4/v5 | Only for idempotent I/O such as `git fetch`. Prefer v4 (already in the module graph) over adding v5; avoid a second major version like the go-github v88/v93 issue. |
| Metrics | `prometheus/client_golang` | OpenTelemetry metrics | A collector and backend already exist. Otherwise Prometheus exposition is the lower-risk standard. |
| Token estimation | Existing bytes/token heuristic | `tiktoken-go` + offline loader | Chunk packing is measured as a cost/latency bottleneck. Tokenizers differ by provider; treat estimates as conservative, not exact. |
| Diff parsing | Existing `-U0` parser | `go-gitdiff` v0.9.0 | Full-patch parsing, rename metadata, or binary fragments are needed. The current parser is purpose-built and already tested. |
| Load testing | `vegeta` v12.13.0 | `k6` | The team prefers JavaScript scenarios or needs browser-level protocols. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Redis / Asynq / Kafka / Celery | Adds a second stateful system and loses the atomic "enqueue + ledger" property. PostgreSQL + River handles 200 PRs/day comfortably. | River v0.51.2 |
| Temporal | Operationally heavy for a single Go service at this volume; new cluster, new failure modes. | River + a reconciler |
| LLM gateway (LiteLLM, OpenRouter proxy) as a new service | Adds a network hop, a secret store, and a new outage domain. The project already has per-profile routing and fallback. | Existing `reviewProfiles` + `gobreaker` |
| Full OpenTelemetry SDK/exporter + Grafana/Loki/Tempo | The milestone constraint says the existing QA dashboard is the success signal; GenAI semantic conventions are still evolving. | Prometheus exposition + existing dashboard |
| Unbounded `errgroup` / one goroutine per file | Provider rate limits and memory; a 500-file PR can spawn hundreds of Node subprocesses. | River `review_unit` jobs + `semaphore.Weighted` |
| Byte-window chunking that splits hunks | Produces invalid or misleading diffs; the engine may "review" less than claimed. | Hunk-aware synthetic commits (existing `diffchunks.go`) |
| Silent diff truncation | Violates the coverage contract; the run looks successful while files were never seen. | Explicit `diff_too_large` / `not_reviewed` reason + alert |
| River default `MaxAttempts` (25) for long reviews | A 45-minute job retried 25 times can occupy a worker for a day and amplify a provider outage. | 3–5 attempts for review/unit jobs; 5 for publish |
| `riverpro` batch/queue features unless needed | License and operational complexity; open-source River already provides `InsertManyTx`, unique jobs, and per-queue workers. | OSS River v0.51.2 |
| `tiktoken-go` default BPE loader | Downloads tokenizer files at runtime; fails in an offline/air-gapped worker and adds startup latency. | `tiktoken_loader.NewOfflineLoader()` |
| Per-run, per-PR, or per-path Prometheus labels | Unbounded time-series cardinality; kills the metrics backend. | Bounded labels (`status`, `reason`, `queue`, `profile`) and DB detail |
| `time.Sleep` for provider backoff inside a worker | Holds a worker slot and delays every queued PR. | Return an error; River schedules the retry with jitter |

## Stack Patterns by Variant

**If the worker stays a single process (current deployment):**
- Per-profile `gobreaker` + `rate.Limiter` + `semaphore.Weighted` live in-process.
- Set `review_unit` `MaxWorkers` to 8–12 and pgx `MaxConns` to ~40.
- This is sufficient for >200 PRs/day if provider RPM/TPM is the only ceiling.

**If multiple worker replicas are introduced:**
- `MaxWorkers` multiplies per replica; recalculate provider limits first.
- In-process breakers diverge. Move profile health to the existing database health state (or accept a short divergence and rely on `llm_health` sweeps).
- Rate limiting must become shared (advisory lock or a token-bucket table) or be enforced by the provider gateway.

**If OCR adds native chunking/coverage in a future release:**
- Keep the unit ledger and reconciler; reduce the custom chunker to a fallback for files the engine still excludes.
- Re-run the OCR contract test and token bank before removing any synthetic-commit logic.

**If a provider offers a batch API (e.g., Anthropic Message Batches):**
- Use it only for non-urgent units; batch latency is unsuitable for the interactive PR check.
- Keep the synchronous path for critical units and the first review of a PR.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| Go 1.27.3 | `prometheus/client_golang` v1.25.0 | Prometheus client requires Go 1.26+ and supports the two latest Go versions (1.26/1.27). |
| Go 1.27.3 | `sony/gobreaker/v2` v2.4.0 | Requires Go 1.22+; zero runtime dependencies. |
| River v0.51.2 | pgx v5.13.0 | Existing combination; `InsertManyTx`, `UniqueOpts`, `Priority`, `Worker.Timeout` verified in current docs/source. |
| River v0.51.2 | `riverpgxv5` v0.51.2 | Keep the driver and `rivertype` at the same version as River. |
| `failsafe-go` v0.9.8 | Go 1.22+ | Works, but pulls gRPC/protobuf/bitset/tdigest. Prefer `gobreaker` unless composition is required. |
| `tiktoken-go` v0.1.8 | `tiktoken-go-loader` v0.0.2 | Use the offline loader; the default loader performs network I/O. |
| OCR 1.14.8 | Node 24 worker image | Verify with the contract/token-bank tests inside the worker image before merging; the Dockerfile pin and fixtures must move together. |
| opencode 1.19.6 | Node 24 worker image | Health-probe smoke test only; not on the review critical path. |
| `go-gitdiff` v0.9.0 | Go 1.27.3 | Optional; binary fragment application has a default 100 MiB limit. |
| `vegeta` v12.13.0 | Go 1.27.3 | Dev-only binary; no runtime impact. |

## Sources

- Context7 `/riverqueue/river` — `MaxWorkers` semantics, per-queue config, `UniqueOpts`, `InsertManyTx` atomicity, default retry policy (`attempt^4` + jitter), priorities, `Worker.Timeout`, soft stop. HIGH.
- River source/docs, `https://github.com/riverqueue/river` — `client.go`, `insert_opts.go`, `retry_policy.go`, `producer.go`. HIGH.
- Context7 `/failsafe-go/failsafe-go` — retry/backoff/jitter, circuit-breaker states, policy composition. HIGH (used as the alternative, not the primary).
- `https://pkg.go.dev/github.com/sony/gobreaker/v2` — `CircuitBreaker`, `Settings`, `ReadyToTrip`, `IsSuccessful`, `IsExcluded`, states. HIGH.
- `https://pkg.go.dev/github.com/cenkalti/backoff/v5` — `Retry`, `ExponentialBackOff`, `WithMaxTries`, jitter. HIGH (alternative only; v4 already in graph).
- `https://platform.claude.com/docs/en/api/rate-limits` — 429 behavior, `retry-after`, token-bucket rate limiting, RPM/ITPM/OTPM. HIGH.
- `https://github.com/alibaba/open-code-review/releases` — 1.14.1–1.14.8 changes: coverage in summaries (1.14.5), persisted retry reports (1.14.4), analysis attempts (1.14.7), no native large-file chunking. HIGH.
- `https://github.com/alibaba/open-code-review` — divide-and-conquer file grouping, isolated sub-agents, concurrent review, deterministic file selection. MEDIUM (vendor documentation, not internals).
- `https://docs.qodo.ai/code-review` — specialized agents evaluate changes in parallel, full-repository context, judge merges findings. MEDIUM (vendor documentation).
- `https://docs.coderabbit.ai/change-stack/reading-diffs.md` — raw-diff bounds on file count, patch size, line length, fetch time; refuses rather than silently truncating. MEDIUM (vendor documentation).
- `https://pkg.go.dev/github.com/jackc/pgx/v5/pgxpool` — default `MaxConns = max(4, NumCPU)`, `ParseConfig`, `MaxConns`/`MinConns`/`MaxConnLifetime`. HIGH.
- `https://github.com/prometheus/client_golang/releases` — v1.25.0, Go 1.26 minimum, `promhttp` handler. HIGH.
- `https://prometheus.io/docs/practices/naming/` — base units, `_total` counters, low-cardinality labels. HIGH.
- Context7 `/pkoukk/tiktoken-go` — `GetEncoding`, `EncodingForModel`, `SetBpeLoader`, offline loader requirement. HIGH.
- `https://pkg.go.dev/github.com/bluekeyes/go-gitdiff/gitdiff` — `Parse`, `File.TextFragments`, `TextFragment` fields, binary limits. HIGH.
- `https://github.com/open-telemetry/semantic-conventions-genai` — spans/metrics/events for GenAI; stability status not stated on the landing page. LOW (do not depend on it for this milestone).
- `go list -m -versions` against the project module proxy — latest versions verified: River v0.51.2, gobreaker v2.4.0, failsafe v0.9.8, Prometheus client v1.25.0, tiktoken v0.1.8, go-gitdiff v0.9.0, x/time v0.16.0, vegeta v12.13.0, OCR 1.14.8, opencode 1.19.6. HIGH.

---

*Stack research for: reliable automated PR review coverage at >200 PRs/day*
*Researched: 2026-12-02*
