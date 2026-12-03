# Project Research Summary

**Project:** QA Control Center — Estabilización de cobertura
**Domain:** Self-hosted automated PR review pipeline; guaranteed per-file coverage at >200 PRs/day
**Researched:** 2026-12-03
**Confidence:** HIGH on the platform, queue, retry, and reconciliation patterns; MEDIUM on capacity sizing and vendor large-PR internals

## Executive Summary

QA Control Center is not a greenfield build. It is a brownfield reliability milestone for an existing Go 1.27 + PostgreSQL 17 + River + OCR system whose architecture is already sound: durable queue, lease-based claiming, resumable units, chunking, idempotent publication, and a QA dashboard. All four research streams converge on the same diagnosis: the system cannot yet *prove* that every required file was reviewed. Coverage is inferred from the engine's manifest and a JSON blob rather than persisted as an expected-versus-terminal ledger, and a single long `review_run` job owns the whole PR. The fix is a durable coverage ledger plus a fail-closed invariant, a targeted repair path for gaps, bounded and classified retry semantics, and truthful terminal states. No replatforming is warranted: River, PostgreSQL, and the control/execution split stay.

The recommended approach is to make coverage a first-class, queryable state: persist the expected unit manifest before the first provider call, commit each unit result and its ledger transition atomically, allow `succeeded` only when no required unit is non-terminal, and repair only the missing units under a new generation. This is mostly wiring and semantics, which fits the stabilization scope. It should be delivered in six phases: coverage truth, repair path, budget/retry semantics, queue/capacity/recovery, publication idempotency, then observability and load proof.

The dominant risks are not missing technology. They are: sticky terminal failures that never get a second run; retry amplification across four independent layers; unknown token usage being treated as zero and silently disabling coverage; unbounded chunking of generated/lock files; capacity contention misclassified as provider failure; queue starvation from one review queue at 200/day; and duplicate GitHub artifacts from non-idempotent creates. Each has a concrete prevention in the research and is mapped to a phase below. The biggest open uncertainty is capacity: the 200/day numbers depend on measured p95 latency and provider RPM/TPM, neither of which is benchmarked yet, so worker sizing must be treated as a measured decision, not a constant.

## Key Findings

### Recommended Stack

Keep the existing stack. The reliability gap is architectural and semantic, not a missing product. Bump OCR to 1.14.8 and opencode to 1.19.6, add a per-profile circuit breaker and rate limiter, add Prometheus exposition alongside the existing JSON endpoint, and set the pgx pool explicitly — its default `max(4, NumCPU)` is too small for 8–12 workers and is a scaling bug waiting to happen.

**Core technologies:**
- **Go 1.27.3** — worker, orchestrator, metrics — current toolchain; `log/slog`/`context` fit per-unit deadlines.
- **PostgreSQL 17** — state, River queue, unit ledger, coverage — one transactional store for enqueue + ledger is the core reliability property.
- **River v0.51.2** — durable queue — per-queue `MaxWorkers`, unique jobs, `InsertManyTx`, priorities, soft stop; no upgrade needed.
- **`@alibaba-group/open-code-review` 1.14.8** — review engine — latest patch; still no native large-file chunking, so the hunk-aware chunker remains required.
- **`opencode-ai` 1.19.6** — health/fallback engine — keep only after the health-probe smoke test passes in the worker image.
- **`pgx` v5.13.0** — pool, `LISTEN/NOTIFY` — set `MaxConns` to at least `sum(MaxWorkers) + 10` (roughly 40) and verify PostgreSQL `max_connections`.

**Add:** `sony/gobreaker/v2` v2.4.0 (per-profile breaker, zero deps), `prometheus/client_golang` v1.25.0 (`GET /metrics/prometheus`, leave `/metrics` JSON unchanged), `golang.org/x/time` v0.16.0 (per-profile rate limiter), `golang.org/x/sync` v0.25.0 (semaphore/errgroup). Optional: `tiktoken-go` + offline loader only if chunk packing is measured as the bottleneck; `go-gitdiff` only for full-patch/rename/binary parsing. Dev-only: `vegeta` v12.13.0 for burst tests, `golangci-lint` v2.15.0 as a local gate.

**Do not add:** Redis/Asynq/Kafka, Temporal, an LLM gateway service, or a full OpenTelemetry/Grafana stack. Each adds a failure domain this volume does not justify.

### Expected Features

The feature research reframes the milestone correctly: retries alone do not guarantee coverage. Six things must work together — a desired-state record, a durable per-file ledger, a reconciliation controller, classified bounded recovery, truthful terminal states, and a measured guarantee. The existing system has the raw materials; the work is tying them into a completeness contract.

**Must have (table stakes, all P1 for this milestone):**
- **Per-file coverage ledger with terminal states and reason codes (TS-1)** — the foundation; "complete" must be computable per file.
- **Completeness gate and truthful terminal status (TS-2)** — `succeeded` only when the ledger has no recoverable gap; a partial review can never publish as success.
- **Error taxonomy + bounded retry with backoff/jitter (TS-3)** — transient 429/5xx/network/timeout vs capacity vs budget vs permanent.
- **Fallback routes driven by missing files (TS-4)** — a vendor outage must not leave required files unreviewed.
- **Part-level `too_large` accounting (TS-5)** — close the known exclusion gap; every required part terminal.
- **Crash-safe checkpointing (TS-6)** — per-file/part progress, not whole-run restart.
- **Stale-run reclamation with fencing (TS-7)** — leases expire, zombies cannot write.
- **Assigned-PR intake ledger with eligibility reasons (TS-8)** — no assigned PR disappears without a visible reason.
- **Desired-vs-actual reconciliation sweep (TS-9)** — the actual guarantee mechanism.
- **Idempotent publication for re-runs (TS-10)** — retries are safe.
- **Bounded concurrency and backpressure (TS-11)** — defer, never drop; honor `Retry-After`.
- **Coverage/queue visibility (TS-12)** — the guarantee must be measurable on the existing dashboard.
- **Manual retry/re-review action (TS-13)** — safe operator recovery with no DB surgery.
- **Layered timeouts (TS-14)** — per-call, per-file, per-run; timeout classified as transient.

**Should have (differentiators, after the ledger is proven):** per-file/per-part retry (D-1), budget-aware escalation ladder (D-2), coverage SLO with burn-rate alerts (D-3), per-file provenance (D-4), fairness/priority scheduling (D-5). **Defer to v2+:** incident grouping (D-6), cross-run backfill (D-7), deterministic replay (D-8), coverage-aware check runs (D-9, cheap enough to pull earlier if checks are the operator signal), policy dry-run (D-10).

**Anti-features to reject explicitly:** infinite retries, optimistic/silent partial coverage, whole-run retry for one file, unbounded concurrency, global serialization, auto-escalating every gap to a human, silent skips, autoscaling as the reliability fix, full re-review by default, aggregate-only coverage, a dead-letter queue with no operator workflow, turning a provider outage into a red PR check, and retrying permanent content forever.

### Architecture Approach

Preserve the control-plane/execution-plane split and add one first-class concept: a **durable coverage ledger**. A run becomes a coordinator that owns an explicit set of reviewable units and must prove every required unit is terminal before it can report `succeeded`. The existing strengths — lease claiming with `SELECT ... FOR UPDATE`, heartbeat, recovery budget, resumable units, diff chunking, plan priorities, transactional finalization, publish saga, queue healing — are the right foundation. The gap is that coverage is derived per attempt rather than persisted as expected-versus-terminal state.

**Major components:**
1. **Coverage ledger (`review_coverage_items`, new)** — expected unit set, required/optional, status, reason, attempts, generation; the source of truth. `review_runs.coverage` becomes a projection for API/panel compatibility.
2. **Run orchestrator** — claims the run, clones, builds inventory + manifest, schedules units, settles; shrinks to orchestration only.
3. **Unit executor** — one file/part/route with per-unit timeout, budget, and isolation; route selection among native, chunked, text, fallback.
4. **Repair worker (`review_repair`)** — re-runs only missing/retryable ledger rows under a new generation; reuses workspace/session when alive.
5. **Finalizer** — enforces the invariant in the same transaction as the terminal write and `publish_pending`.
6. **Reconciler** — level-triggered sweeps: stranded queued runs, coverage gaps, pending publishes.
7. **Publish saga** — unchanged exactly-once-per-artifact model with per-step cursor and markers.

**Patterns to follow:** durable work manifest + ledger; run orchestrator + targeted repair; lease + heartbeat + fencing generation; transactional unit completion with idempotent external effects; failure classification with bounded retry, snooze deadline, and circuit breaker; level-triggered reconciliation; bulkhead + sandbox cell (env allowlist, process group, rlimits, output caps, bubblewrap `--unshare-net`).

### Critical Pitfalls

1. **Sticky terminal failure** — `failed`/`inconclusive` blocks redelivery for the same SHA; webhooks/polling/watchdog only repair queued/running, so only a manual retry recovers. Define operational vs coverage-irrecoverable vs config terminal classes and auto-create a new run for operational failures after cooldown, with a per-comparison cap and honest check state.
2. **Retry amplification across four layers** — River attempts, full-pass fallback profiles, capacity/token waits, and watchdog recoveries each retry locally; a five-level, three-attempt chain can amplify load ~243×. Establish one retry authority per run with a global attempt/deadline/cost ledger, cap fallbacks by remaining evidence/time/budget, checkpoint completed units, and circuit-break degraded providers.
3. **Unknown token usage treated as zero** — `chunkAllowance` returns 0 when usage is unknown, which sets `budgetBlocked` and returns `inconclusive: token_budget` before any retry; a single failed call with no usage summary permanently disables budgeted coverage. Model uncertainty explicitly with a bounded worst-case reservation; never reset spend to zero on a resume read failure.
4. **Budget hierarchy spends required coverage on optional work** — analysis (up to 2× its share) and verification (20%) reserve before coverage, and one huge file can consume the global chunk allowance, marking every later file `token_budget`. Reserve coverage budget first with a per-required-unit floor and fair per-file allowance; run analysis from a separate, preemptible budget.
5. **Large-file chunking explodes** — a 10 MB generated file becomes dozens of sequential calls and hits the run deadline; no preflight estimate, no per-file/run cap, no default lockfile/generated exclusion. Preflight chunks/time/tokens, enforce hard caps, exclude generated/lock/minified with an auditable `irrecoverable_generated` category, and fail early with `too_many_chunks` rather than consuming the deadline.

Additional high-severity pitfalls the roadmap must absorb: capacity contention inside chunk/text loops misclassified as `provider`, queue starvation/head-of-line blocking at 200/day, duplicate publications from non-idempotent creates, silent partial results via the catch-all text route, lease liveness without progress, fallback cascade instead of a breaker, publish dead-letter infinite re-enqueue, GitHub 3,000-file anchoring cap, schema/frontend drift, happy-path fakes, and unbounded log/DB growth.

## Implications for Roadmap

Based on combined research, the phase structure below merges the architecture build order with the pitfalls phase mapping. The architecture order is authoritative for correctness dependencies; the pitfalls mapping adds publication and verification concerns the architecture research leaves implicit.

### Phase 1: Coverage Truth — Ledger, Manifest, Fail-Closed Invariant

**Rationale:** You cannot repair what you cannot name. The ledger and invariant are prerequisites for every later phase; without them, repair decisions are based on a derived and possibly stale coverage view. Start observe-only (persist expected units, keep the JSON as a projection), then land the fail-closed invariant and reason taxonomy.
**Delivers:** `review_coverage_items` additive migration; manifest derived from inventory + plan before the first provider call; per-unit status/reason/attempts/generation; the single SQL invariant predicate; `succeeded` only when required-pending count is zero; assigned-PR intake ledger with eligibility codes.
**Addresses:** TS-1, TS-2, TS-8, and the schema portion of TS-12.
**Avoids:** Pitfall 1 (terminal policy), 9 (silent partial results), 14 (schema drift: additive-only, `omitempty`, no renames).

### Phase 2: Repair Path — Targeted Repair, Reconciliation, Bounded Chunking

**Rationale:** Once gaps are queryable, close them without re-running the whole PR. Repair is the mechanism that turns the invariant from a detector into a guarantee. Adaptive chunking belongs here because `too_large` is the known, largest coverage gap.
**Delivers:** `ReviewRepairArgs{run_id, generation}` repair worker selecting only pending/retryable ledger rows; coverage reconcile sweep with max repair generations; adaptive hunk-aware chunking with 3 shrinks, hunk-boundary splitting, per-part accounting, hard caps per file/run, and default generated/lock exclusions; worst-case duplicate-status precedence (failed > completed).
**Addresses:** TS-5, TS-9, and the per-file evidence half of TS-6.
**Avoids:** Pitfall 5 (chunk explosion), 4 (chunk fairness), 9 (manifest omissions and group-token skips become repair candidates, not text-route "successes").

### Phase 3: Budget and Retry Semantics — One Authority, Bounded Deferral

**Rationale:** Repair consumes the remaining budget; budget and retry semantics must be correct before repair is scaled. This phase also fixes the sticky-failure re-drive that Phase 1 only classified.
**Delivers:** explicit unknown-usage reservation; per-attempt spend and uncertainty persistence; resume-read failure as visible "accounting unavailable"; coverage-first budget order with a per-required-unit floor; analysis on a separate preemptible budget; one retry authority per run with global attempt/deadline/cost ledger; bounded snooze (count + wall-clock deadline, because River snooze does not consume attempts); per-profile circuit breaker with `IsExcluded` for non-provider errors; auto re-drive of operational terminal failures with a per-comparison cap; per-call/file/run timeouts.
**Addresses:** TS-3, TS-4, TS-6 (per-unit checkpoint reuse), TS-14, and the re-drive half of Pitfall 1.
**Avoids:** Pitfall 2 (amplification), 3 (unknown usage), 4 (budget hierarchy), 11 (fallback cascade).

### Phase 4: Queue, Capacity and Recovery — Cost Classes, Fencing, Backpressure

**Rationale:** Only after the unit model and budget accounting are correct does sizing matter; doing this earlier optimizes a system that can still silently lose coverage. Real p95 latency and provider ceilings must be measured here, not assumed.
**Delivers:** queues/pools split by cost class (standard, large/chunked, objections, publish, control) with reserved control workers; per-provider and per-repo bulkheads; admission control that defers, never drops; lease heartbeat plus monotonic fencing generation and progress checkpoints; deterministic stale-run reclamation; per-repo fairness/aging; retention for runs/attempts/units/logs; keyset pagination for the dashboard API.
**Addresses:** TS-7, TS-11, and the operational half of TS-9.
**Avoids:** Pitfall 6 (capacity misclassification — typed capacity errors must escape chunk/text loops and snooze the run), 7 (starvation/head-of-line), 10 (liveness vs progress), 16 (unbounded growth).

### Phase 5: Publication Idempotency and GitHub Limits

**Rationale:** Publication is the external effect that cannot be undone; it must be safe before re-runs and repairs become routine. The existing saga is close, but the first external create is the vulnerable step.
**Delivers:** reconcile-before-create for check runs (list by commit/name, match `external_id`); intent row with unique constraint before external create; unforgeable marker (HMAC/run secret) or server-side artifact IDs; `Retry-After` on 429 and 403 secondary limits treated as rate limits; serialized mutative calls per installation with ≥1 s spacing; terminal `publish_failed` after a bounded cycle count instead of infinite re-enqueue; explicit degradation for PRs over GitHub's 3,000-file cap; batch/validate inline anchors so one rejection does not lose all findings; manual retry (TS-13) built on safe re-publication.
**Addresses:** TS-10, TS-13.
**Avoids:** Pitfall 8 (duplicate publications), 12 (dead-letter loop), 13 (anchoring degradation).

### Phase 6: Observability, Fault Injection, Load and Rollout Proof

**Rationale:** The milestone's success signal is the existing QA dashboard, so the metrics must exist and be trustworthy; and the invariant must be proven under crashes, provider failures, and malicious input, not just happy paths.
**Delivers:** per-file coverage ratio, pending files and reasons, budget-exhausted count, retry count, queue age, publish age on the QA summary/dashboard; Prometheus metrics on the worker port with bounded labels (never per-run/per-PR/per-path); database resync when SSE drops; fault-injection matrix (provider 429, timeout before/after partial output, malformed JSONL, missing manifest/usage, GitHub 403/429/422, crash between publish steps, duplicate webhook, two runs/one slot, kill-mid-unit, DB failover, disk full, clock skew); real-binary OCR contract tests required in the worker image; 200/day soak with p95 PRs, retries, chunking, and objections; additive rollout test on a production-like copy with old runs and in-flight jobs.
**Addresses:** TS-12, the SLO prerequisites of D-3, and optionally D-9.
**Avoids:** Pitfall 15 (happy-path fakes), 14 (rollout drift), 16 (observability growth).

### Phase Ordering Rationale

- **Ledger before invariant before repair:** the invariant depends on normalized ledger rows; repair decisions depend on the invariant. This ordering is non-negotiable.
- **Budget after repair, not before:** repair is the consumer of the remaining budget; modeling budget earlier risks building a scheduler before the unit model settles.
- **Capacity after budget:** per-unit accounting is the input to sizing (`concurrency ≈ throughput × latency × retry × chunk multipliers`); without it, queue sizing is guesswork.
- **Publication parallel-safe but sequenced after repair:** publication changes are independent of coverage internals, but re-runs and repairs make idempotency urgent, so it should not be deferred past the repair path.
- **Verification last:** load and fault injection validate the whole design; they are also how the capacity gaps below get closed.
- **Parallelization:** Phase 1's schema and Phase 4's isolation hardening (env allowlist, workspace sweep, pgid/rlimits, output caps) touch different packages and can run concurrently. Phases 2 and 3 are sequential.

### Resolving the Per-Unit River Job Conflict (Explicit Decision)

The research conflicts on how units are scheduled, and the resolution matters for the roadmap:

- **STACK.md** recommends first-class `review_unit` River jobs with per-queue `MaxWorkers` (8–12), inserted atomically with the ledger row. Its arguments: a 45-minute run job monopolizes a scarce worker; River retries a unit independently; per-profile breakers and rate limits act on the unit; coverage becomes computable from the ledger.
- **ARCHITECTURE.md** warns against splitting every file into its own River job at 200 PRs/day: each job re-clones or requires shared-workspace coordination, loses the OCR session, adds job-table growth and fan-in/finalize complexity, and can be slower and less reliable than a run-level job. It recommends run-level scheduling plus a durable ledger and a targeted **repair job**, promoting only `too_large` chunks to unit jobs if measurements show they dominate latency.

**Resolved recommendation: adopt the hybrid, with the ledger as the invariant in both cases.** Keep one `review_run` job as the default unit scheduler with a bounded in-process pool; add the durable ledger, fail-closed invariant, reconciliation sweep, and `review_repair` job as the reliability mechanism. Define `ReviewUnitArgs` and the `review_unit` queue from the start, but only promote `too_large` chunk units to that queue after measurement shows they dominate p95 latency. This preserves clone/OCR-session reuse and simple finalization while retaining per-unit retry and queue fairness where they actually pay off.

**Trade-off accepted:** the run-level model keeps a single long job and lets a stuck unit delay its run, in exchange for lower clone/session overhead and less finalization complexity at 200/day. Per-unit jobs would buy isolation and horizontal fan-out at the cost of re-clone, provider-slot contention, job-table growth, and fan-in complexity. The decision criterion is measured p95 contribution from `too_large` chunks, not preference. Queue sizing follows from this: start with `review` at 4–6 workers (the actual throughput pool for run-level scheduling, consistent with Architecture's 4–6 concurrent runs at 200/day) and treat STACK.md's `review_unit` 8–12 as the sizing for the promoted chunk queue only, recalculated against provider RPM/TPM. `publish` 2–4 and `control` 4 remain valid.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Platform, queue, resilient-library choices verified against official docs and module versions; MEDIUM only on vendor large-PR internals and capacity numbers. |
| Features | HIGH | Reliability patterns are well-sourced (SRE, River, GitHub, Temporal, Stripe); MEDIUM on competitor specifics because vendor docs do not describe failure/coverage handling. |
| Architecture | HIGH | Queue, lease, retry, reconciliation, and isolation patterns are sourced from River, Temporal, AWS, Kubernetes, and Kleppmann; MEDIUM on the per-unit-job split, which is a design trade-off rather than a benchmark. |
| Pitfalls | HIGH | Code-path findings verified in this repository with file/line references; MEDIUM on volume estimates and OCR manifest edge cases. |
| **Overall** | **HIGH** | The direction is well-supported; open questions are measurable (latency, provider limits, vendor behavior), not architectural. |

### Gaps to Address

- **Measured p95 run/unit latency and provider RPM/TPM are unknown.** All capacity numbers (4–6 runs, 8–12 unit workers, 200/day feasibility) are Little's-law estimates. Close this during Phase 4/6 with a soak test before fixing `MaxWorkers`, and treat provider capacity — not PR count — as the ceiling.
- **Whether `too_large` chunks need first-class River jobs is unbenchmarked.** Instrument per-unit latency in Phase 2/3; promote chunks only if they dominate p95. This is the explicit trigger for revisiting the reconciliation above.
- **OCR 1.14.8 behavior under chunking and group-token skips is not fully verified.** The vendor documents outcomes, not internals; a group at ~80% of `max_tokens` may be skipped without a per-file entry. Validate with real-binary contract tests inside the worker image and treat manifest omissions as pending, never as text-route success.
- **GitHub secondary limits and the 3,000-file anchoring cap need fault-injection proof.** Documented behavior is HIGH confidence, but the interaction with the publish saga and re-runs must be tested.
- **The frontend DTOs are hand-maintained (`web/src/api.ts`).** Additive coverage fields can surface as `undefined`. Add contract tests or generate TS from Go structs; keep old job kinds registered during rollout.
- **The success metric is the existing dashboard.** No new observability platform is in scope; if the dashboard cannot express coverage ratio and pending reasons, extend it additively (TS-12) rather than building a parallel tool.

## Sources

### Primary (HIGH confidence)
- River official docs — reliable workers, transactional enqueue/completion, unique jobs, retries, snoozing (does not consume attempts), stuck jobs, maintenance/rescuer, graceful shutdown, multiple queues.
- Context7 `/riverqueue/river` — `MaxWorkers` semantics, `UniqueOpts`, `InsertManyTx` atomicity, `Priority`, `Worker.Timeout`.
- Repository code (verified in this repo) — `internal/review/run.go`, `chunked.go`, `textroute.go`, `resume.go`, `trigger.go`, `inventory.go`, `plan.go`, `watchdog.go`; `internal/jobs/jobs.go`, `review.go`; `internal/publish/*`; `internal/store/review.go`, `qa.go`; `.planning/codebase/CONCERNS.md`.
- PostgreSQL/pgx docs — `pgxpool` default `MaxConns = max(4, NumCPU)`, `ParseConfig`.
- Prometheus naming and `client_golang` release notes — base units, `_total`, low-cardinality labels, Go 1.26 minimum.
- GitHub docs — webhook 10 s/redelivery, REST rate limits and secondary limits, Checks API conclusions, best practices for conditional requests.
- AWS Builders' Library — timeouts, retries, backoff with jitter, retry budgets and amplification.
- Temporal docs — activity heartbeats, overlapping retries, idempotency.
- Kubernetes controller docs; Kleppmann fencing tokens; microservices.io saga/outbox; Azure bulkhead and circuit-breaker patterns.
- Google SRE Book/Workbook — retry budgets, load shedding, multiwindow multi-burn-rate alerting.
- Stripe idempotency; bubblewrap and Docker seccomp docs.
- `sony/gobreaker/v2`, `failsafe-go`, `cenkalti/backoff` package docs.
- OCR releases 1.14.1–1.14.8 and review-rules/FAQ/architecture docs (Context7) — coverage in summaries, persisted retry reports, analysis attempts, no native large-file chunking, token-guard behavior.

### Secondary (MEDIUM confidence)
- CodeRabbit diff-reader docs and FAQ — bounds on file count, patch size, line length, fetch time; refuses rather than silently truncating.
- Qodo and Greptile docs — parallel agent review, risk ranking; no documented coverage/failure semantics.
- PR-Agent GitHub app source — in-process tasks, delivery-ID cache, per-PR slots, no durable broker.
- `tiktoken-go` and `go-gitdiff` package docs — offline loader requirement, binary fragment limits.

### Tertiary (LOW confidence)
- OpenTelemetry GenAI semantic conventions — stability not established; do not depend on it for this milestone.
- Competitor failure/coverage handling — "not documented" is not evidence of absence.

---
*Research completed: 2026-12-03*
*Ready for roadmap: yes*
