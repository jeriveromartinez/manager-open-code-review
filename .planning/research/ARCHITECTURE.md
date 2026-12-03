# Architecture Research

**Domain:** Reliable per-item execution for a self-hosted PR review pipeline (Go + PostgreSQL + River + OCR/opencode)
**Researched:** 2026-12-02
**Confidence:** HIGH for queue, lease, retry, reconciliation, and isolation patterns; MEDIUM for the 200-PR/day capacity numbers (they depend on measured p95 run latency); MEDIUM for the per-unit-job split recommendation (it is a design trade-off, not benchmarked here).

## Standard Architecture

### System Overview

The target architecture keeps the existing control/execution-plane split and adds one first-class concept: a **durable coverage ledger**. A review run is no longer "a job that tries to review everything"; it is a coordinator that owns an explicit set of reviewable units and must prove every required unit reached a terminal state before it can report `succeeded`.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Ingress                                                                       │
│  GitHub webhook (HMAC, X-GitHub-Delivery)   Polling syncer   Panel API/SSE    │
└───────────────┬───────────────────────────────────────┬──────────────────────┘
                │ durable enqueue (same PostgreSQL tx)   │
                ▼                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ Control plane (`qa serve`)                                                    │
│  review.Trigger → review_runs + ReviewRunArgs    publish.Worker (saga)        │
│  Reconcile: stranded queued runs, pending publishes, triggers                 │
└───────────────┬───────────────────────────────────────┬──────────────────────┘
                │ River `review` queue                  │ River `publish` queue
                ▼                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ Execution plane (`qa worker`)                                                 │
│                                                                              │
│  Run orchestrator ──► Unit executor ──► Coverage ledger ──► Finalizer         │
│       │                    │                   │                 │            │
│       │                    ├─ OCR / opencode / text route        │            │
│       │                    └─ per-unit workspace + sandbox       │            │
│       ├─ clone, inventory, plan, budget                          │            │
│       └─ repair generation                                       │            │
│                                                                  │            │
│  Repair worker (targeted units)     Reconciler (level-triggered) │            │
└───────────────┬──────────────────────────────────────────────────┴────────────┘
                │
                ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ State / persistence (PostgreSQL)                                             │
│  review_runs + lease/generation     review_coverage_items (new, durable)      │
│  review_units (raw resumable)       findings / attempts / publish_state       │
│  River job tables                   app_settings                              │
└──────────────────────────────────────────────────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ External systems                                                             │
│  GitHub App API   OCR 1.14.x   opencode 1.19.x   LLM providers   bubblewrap  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical implementation |
|-----------|----------------|------------------------|
| Ingress / webhook receiver | Verify HMAC, persist delivery identity, acknowledge within 10 s, enqueue durably | `internal/github/webhook.go`, `internal/api` |
| Polling syncer | Reconcile missed webhooks and installation/repo/PR state | `internal/syncer`, `jobs.Reconcile` |
| Trigger / debounce | Decide whether a PR head deserves a run; create at most one active run per PR | `internal/review/trigger.go` |
| Run orchestrator | Claim a run lease, clone, derive the manifest, enforce budgets, drive units, settle | `internal/review/run.go` (`Runner.Run`/`execute`) |
| Coverage ledger | Persist the expected unit set and each unit's terminal state, reason, attempts, generation | New `internal/review/coverage` + `internal/store` queries |
| Unit executor | Execute one file/part/route with per-unit timeout, budget, and isolation | New focused file(s) in `internal/review`, extracted from `execute` |
| Repair worker | Re-run only units that are missing/retryable, under a new repair generation | New `ReviewRepairArgs` job + `Runner.Repair` |
| Finalizer | Enforce the coverage invariant and persist the terminal outcome + publish intent atomically | `store.CompleteReviewRun` + `coverage` invariant |
| Reconciler | Level-triggered sweep for stranded runs, incomplete runs, pending publishes | `Trigger.ReconcileQueuedRuns`, `publish.ReconcilePendingPublishes`, new coverage sweep |
| Publish saga | Deliver review/comments/check/status exactly once per artifact, resuming missing steps | `internal/publish` |
| Persistence | Schema, transactions, row locks, leases, queries | `internal/store` |
| Sandbox / exec env | Explicit env allowlist, process group, rlimits, output caps, workspace hygiene | New `internal/review/execenv` or `internal/sandbox` |
| Observability | Coverage counters, pending reasons, repair generations, invariant violations | `GET /api/qa/summary`, SSE, dashboard |

### Current Baseline: Strengths to Preserve

The existing system already has the hard parts of at-least-once execution:

- **Lease-based claiming:** `ClaimReviewRun` uses `SELECT ... FOR UPDATE`, an owner string, and `RunLeaseTTL = 3m`.
- **Heartbeat:** a dedicated goroutine beats every minute; a lost lease aborts the pipeline (`internal/review/run.go:1722`).
- **Recovery budget:** `RecoveryCount` with `MaxRunRecoveries = 3`; recovery reuses persisted units and the OCR session.
- **Resumable units:** `review_units` stores main-pass and chunk results keyed by a stable `unit_key`; completed units are reused on retry.
- **Diff chunking:** large files become synthetic commits and are reviewed by parts, with per-chunk coverage.
- **Plan priorities:** `reviewPlan` marks critical units and gates a conclusive result when critical units are pending.
- **Transactional finalization:** `CompleteReviewRun` takes the row lock, checks the lease owner, writes findings and `publish_pending` atomically.
- **Publish resilience:** per-PR advisory lock, per-step `publish_state` cursor, marker-based comments.
- **Queue healing:** `ReconcileQueuedRuns` finds stranded queued runs that lost their River job and re-enqueues them; the watchdog recovers expired leases.

The gap is not "no reliability". The gap is **coverage is derived per attempt from engine manifests and a JSON blob, not persisted as an expected-versus-terminal ledger**, so the system can report `coverage_incomplete` but cannot systematically repair only the missing units afterward. That is the architectural change this milestone should make.

## Recommended Project Structure

```text
internal/
├── review/
│   ├── coverage/              # NEW: manifest, ledger state machine, invariant, reason taxonomy
│   │   ├── manifest.go        # expected units from inventory + plan
│   │   ├── ledger.go          # transitions, required/optional, terminal reasons
│   │   └── invariant.go       # "succeeded" predicate, gap query
│   ├── unit/                  # NEW: one-unit execution, checkpoint, per-unit budget
│   │   ├── execute.go         # route selection: native, chunked, text, fallback
│   │   ├── classify.go        # retryable / deferred / terminal classification
│   │   └── budget.go          # per-unit reservation and accounting
│   ├── repair.go              # NEW: targeted repair of ledger gaps
│   ├── reconcile.go           # NEW: level-triggered coverage sweep
│   ├── run.go                 # orchestrator only; delegate units to unit/
│   ├── plan.go                # emits the manifest inputs
│   ├── inventory.go           # diff inventory -> expected reviewable set
│   ├── chunked.go             # too_large partitioning; feed units
│   ├── resume.go              # raw unit reuse (existing)
│   ├── git.go                 # clone, workspace, token handling
│   ├── execenv/               # NEW (optional): env allowlist, pgid, rlimits, output caps
│   └── differential.go        # bubblewrap-only executable evidence
├── jobs/
│   ├── jobs.go                # queues, InsertOpts, unique keys
│   ├── review.go              # review/repair/watchdog workers
│   └── schedule.go            # per-process cadence
├── store/
│   ├── coverage.go            # NEW: ledger queries, invariant, gap batches
│   ├── review.go              # runs, leases, units
│   ├── models.go              # status constants shared with review (ARCH-001)
│   └── migrations/            # additive coverage ledger migration
├── publish/                   # unchanged saga
└── ...
```

**Structure rationale:**

- `review/coverage` owns the correctness rule and stays testable without OCR or GitHub.
- `review/unit` owns one unit's lifecycle and isolation; this is where per-unit retry and budget live.
- `store` owns the ledger schema and the invariant SQL, because `internal/store` must not import `internal/review` (`ARCH-001`). Put status constants in `store/models.go`, as the run statuses already are.
- `review/run.go` shrinks to orchestration: clone, inventory, manifest, schedule units, settle. This directly addresses the "oversized `execute`" concern in `CONCERNS.md`.
- `jobs` remains the only place that knows River job kinds, queues, uniqueness, and timeouts.

## Architectural Patterns

### Pattern 1: Durable Work Manifest + Coverage Ledger

**What:** At run start, derive the complete set of reviewable units from the diff inventory and plan, and persist them before the first provider call. Each row records whether the item is required, the unit key, its state, a reason, attempts, and a repair generation. The ledger is the source of truth; the existing `review_runs.coverage` JSON becomes a projection of it for API/panel compatibility.

**When to use:** Any pipeline where the business rule is "every required item must be accounted for", especially when items are processed by an external engine that can partially fail.

**Trade-offs:** One extra table and 2–5 writes per unit. In exchange: gaps become queryable in SQL, the dashboard can show exactly what is missing, repair can target rows instead of re-running a PR, and a crash cannot silently drop an item. Keep raw unit payloads in `review_units` (prunable) and retain the compact ledger as evidence.

**Example:**

```go
// store/coverage.go (status constants live here to respect ARCH-001)
const (
    CoveragePending       = "pending"
    CoverageRunning       = "running"
    CoverageReviewed      = "reviewed"
    CoverageReviewedParts = "reviewed_by_parts"
    CoverageExcludedPolicy = "excluded_policy"
    CoverageExcludedBinary = "excluded_binary"
    CoverageExcludedDeleted = "excluded_deleted"
    CoverageExcludedSubmodule = "excluded_submodule"
    CoverageUnsupported   = "unsupported"
    CoverageFailedRetryable = "failed_retryable"
    CoverageFailedTerminal  = "failed_terminal"
)

type CoverageItem struct {
    RunID      uint
    UnitKey    string
    Path       string
    Required   bool
    Status     string
    Reason     string
    Attempts   int
    Generation int
    UnitKind   string // main | file | chunk | text
}
```

The invariant is a single SQL predicate:

```sql
SELECT count(*)
FROM review_coverage_items
WHERE run_id = $1
  AND required
  AND status NOT IN (
    'reviewed', 'reviewed_by_parts',
    'excluded_policy', 'excluded_binary',
    'excluded_deleted', 'excluded_submodule', 'unsupported'
  );
```

A run may be `succeeded` only when this count is zero. This is the difference between "the engine said it was done" and "the system can prove every required item is terminal".

**Terminal reason taxonomy.** Binary, deleted, submodule, policy-excluded, and unsupported inputs are acceptable gaps. Provider exhaustion, engine crash, timeout, budget exhaustion, and `manifest_missing` are **not** acceptable terminal reasons; they must be repaired or surfaced as `coverage_incomplete` with an explicit operator-visible reason. This makes the PROJECT.md rule enforceable in code rather than in prose.

### Pattern 2: Run Orchestrator + Targeted Repair (Do Not Fan Out Every File Yet)

**What:** Keep one River job per review run. The run orchestrator builds the manifest, executes units in-process (or a bounded worker pool), persists each unit result and its ledger transition, then settles. If required units are still retryable after the run's own budget, enqueue a separate **repair job** that targets only those ledger rows under a new generation.

**When to use:** Units share an expensive clone/workspace and an OCR session; volume is hundreds of runs per day; cross-worker fan-out is not yet required.

**Trade-offs:**

| Approach | Strengths | Costs |
|----------|-----------|-------|
| One run job, units in-process | Reuses one clone, one OCR session, one profile slot; simple finalization; preserves current architecture | A single long job; less parallelism; a stuck unit can delay the run |
| One River job per unit | Per-unit isolation, retries, queue fairness, horizontal fan-out | Re-clone or shared-workspace coordination; job-table growth; provider concurrency and session reuse become harder; fan-in/finalize complexity |
| Hybrid (recommended) | Run-level scheduling plus targeted repair; split only `too_large` chunks into unit jobs if they dominate latency | Slightly more job kinds and reconciliation paths |

**Recommendation:** Adopt the hybrid. Do not turn every file into a River job at 200 PRs/day. The existing model already persists `review_units` and reuses them; the missing piece is a repair job that can be scheduled after the run settles, not a full per-file queue. If measurements show p95 unit latency dominated by a few `too_large` files, promote only those chunks to `ReviewUnitArgs` jobs, because they are already isolated by synthetic commits and have stable unit keys.

**Example:**

```go
type ReviewRepairArgs struct {
    RunID      uint `json:"run_id"`
    Generation int  `json:"coverage_generation"`
}

func (ReviewRepairArgs) Kind() string { return "review_repair" }

func (ReviewRepairArgs) InsertOpts() river.InsertOpts {
    return river.InsertOpts{
        Queue:       reviewQueue,
        MaxAttempts: 3,
        UniqueOpts: river.UniqueOpts{
            ByArgs: true,
            ByState: []rivertype.JobState{
                rivertype.JobStateAvailable,
                rivertype.JobStatePending,
                rivertype.JobStateRunning,
                rivertype.JobStateScheduled,
                rivertype.JobStateRetryable,
            },
        },
    }
}
```

Including `Generation` in the args is deliberate: River's unique index treats args as part of the key, so a completed repair does not block the next generation. Finalized states are excluded so a settled repair can be scheduled again. This mirrors the existing `ReviewRunArgs.Recovery` generation.

### Pattern 3: Lease + Heartbeat + Fencing Generation

**What:** Claiming work writes an owner and a monotonically increasing generation. Every state-changing write is conditional on both. A separate goroutine heartbeats; if the heartbeat is rejected because the lease was lost, the pipeline cancels. Recovery increments the generation, so a paused or stale worker cannot write after a new owner takes over.

**When to use:** Any work that can outlive a process: OCR calls, long clones, provider retries.

**Trade-offs:** A few extra columns and `WHERE` clauses. It is the only reliable way to prevent a slow worker from overwriting a recovered attempt's results. A lease alone is unsafe: a process can pause (GC, CPU contention, page fault) and resume after expiry. Kleppmann's fencing-token argument is the canonical explanation; Temporal's heartbeat docs make the same point operationally: a retry may begin while the timed-out attempt is still running, so handlers must be idempotent and stale results must be rejected.

**Example:**

```sql
-- Claim or recover, under a row lock.
UPDATE review_runs
SET lease_owner      = $1,
    lease_generation = lease_generation + 1,
    heartbeat_at     = now(),
    recovery_count   = recovery_count + $2
WHERE id = $3
  AND status = 'running'
  AND heartbeat_at < now() - interval '3 minutes'
RETURNING lease_generation;
```

```sql
-- Every unit/ledger write carries the fence.
UPDATE review_coverage_items c
SET status = $1, reason = $2, attempts = attempts + 1, updated_at = now()
WHERE c.run_id = $3 AND c.unit_key = $4
  AND EXISTS (
    SELECT 1 FROM review_runs r
    WHERE r.id = $3 AND r.lease_owner = $5 AND r.lease_generation = $6
  );
```

The current `lease_owner` string already behaves as a fence because it is unique per claim; adding an integer generation makes the ordering explicit and makes "which attempt wrote this?" auditable.

### Pattern 4: Transactional Unit Completion + Idempotent External Effects

**What:** Commit the unit's raw result, usage, and ledger transition in one PostgreSQL transaction. Finalize the run in one transaction that writes status, findings, and `publish_pending = true`. External effects (GitHub comments, check runs, statuses) are separate, idempotent steps with a durable cursor.

**When to use:** At-least-once queues and any external API. This is the River "transactional job completion" pattern: a successful commit means the job never reruns; a failed commit discards the changes and the job retries from a clean state. River explicitly warns that this protects database writes, not external side effects.

**Trade-offs:** Transaction overhead and shorter transactions are required; do not hold a transaction across an OCR call. External effects still need marker-based upserts, per-step cursors, and idempotency keys. The existing `publish_state` and marker comments are the right model; extend the same discipline to any new artifact.

**Example:**

```go
tx, err := pool.Begin(ctx)
if err != nil { return err }
defer tx.Rollback(ctx)

if err := store.UpsertReviewUnitTx(ctx, tx, unit); err != nil { return err }
if err := store.MarkCoverageTx(ctx, tx, item, store.CoverageReviewed, ""); err != nil { return err }
if err := store.AddUsageTx(ctx, tx, usage); err != nil { return err }

// If units are River jobs, make completion atomic with the writes.
if _, err := river.JobCompleteTx[*riverpgxv5.Driver](ctx, tx, job); err != nil { return err }
return tx.Commit(ctx)
```

For the run finalizer, the invariant check and the terminal write must be in the same transaction, otherwise a repair can race the finalizer. The existing `CompleteReviewRun` row lock is the right place to add the invariant check.

### Pattern 5: Failure Classification with Bounded Retry, Snooze Deadline, and Circuit Breaker

**What:** Classify every failure into one of three classes:

1. **Retryable** — transient provider 5xx/timeout, network, engine crash on a valid input. Retry with bounded attempts, exponential backoff, and jitter.
2. **Deferred** — capacity saturation or stale clone token. Snooze the job with a wait, but bound total wait by a wall-clock deadline and a maximum number of waits.
3. **Terminal** — invalid input, unsupported file type, policy exclusion, or a permanent provider error. Record a terminal ledger reason; never retry.

Add a circuit breaker per provider/profile (closed → open → half-open) and a retry budget/token bucket so a degraded provider does not receive a retry storm. AWS's guidance is explicit: retrying independently at every layer amplifies load (five layers × three attempts can multiply database load 243×); retry at one point, bound attempts, use jitter, and only retry idempotent operations.

**Why this matters for River specifically:** `river.JobSnooze` does **not** consume a failed attempt; each snooze decrements the attempt count, so a job can snooze indefinitely without exhausting `MaxAttempts`. The current code bounds this with `maxCapacityWaits` and `maxCloneTokenWaits` and by requeueing the run, but a wall-clock deadline (`budget_started_at + max_queue_wait`) is still needed for the case where capacity never frees or the token refresh path keeps deferring. Without it, "pending forever" is reachable even though every individual component looks healthy.

**Example:**

```go
switch {
case errors.As(err, &capacity):
    if run.Attempt > maxCapacityWaits || pastDeadline(run, now) {
        return terminalCoverage("capacity_exhausted") // becomes coverage_incomplete + repair
    }
    return river.JobSnooze(capacity.Wait) // bounded deferral
case errors.As(err, &staleToken):
    if run.Attempt > maxCloneTokenWaits || pastDeadline(run, now) {
        return terminalCoverage("token_expired")
    }
    return river.JobSnooze(staleToken.Wait)
case isTransient(err):
    return err // River retries with backoff
default:
    return nil // record terminal reason and let the run settle
}
```

### Pattern 6: Level-Triggered Reconciliation

**What:** A periodic sweep compares the desired state ("every required unit terminal; every terminal run published; every queued run has a live job") with the observed state and repairs the difference. Do not rely on the event that caused the work; an event can be missed, duplicated, or arrive out of order.

**When to use:** Webhook-driven systems, multi-process queues, and any pipeline where a crash between two writes is possible. GitHub explicitly does not retry failed webhook deliveries automatically, so polling/reconciliation is mandatory for completeness.

**Trade-offs:** Periodic scans cost queries. Use partial indexes (`WHERE status = 'pending'`), batch limits, and an interval that is short relative to the stale threshold. The existing `ReconcileQueuedRuns`, `Watchdog`, and `ReconcilePendingPublishes` are the right building blocks; add a coverage sweep that finds runs with required pending items and runs that are `coverage_incomplete` with repair budget remaining.

**Example:**

```go
// Runs on each process's own cadence, not River leadership.
func (r *CoverageReconciler) Sweep(ctx context.Context) error {
    gaps, err := r.Store.RunsWithCoverageGaps(ctx, batchSize)
    if err != nil { return err }
    for _, gap := range gaps {
        if gap.RepairGeneration >= maxRepairGenerations {
            // Leave it visible as coverage_incomplete; do not loop forever.
            continue
        }
        if err := r.Jobs.EnqueueRepair(ctx, gap.RunID, gap.RepairGeneration+1); err != nil {
            return fmt.Errorf("enqueue repair for run %d: %w", gap.RunID, err)
        }
    }
    return nil
}
```

### Pattern 7: Failure Isolation — Bulkhead + Sandbox Cell

**What:** Each unit executes in an isolated cell:

- A per-run workspace with `0700` permissions; remove the git remote containing the clone token on every exit path, and sweep orphaned `run-*` directories at worker startup.
- An explicit environment allowlist for OCR/opencode children (`PATH`, locale, the specific provider variables). Never forward `QA_*`, `POSTGRES_*`, `DATABASE_URL`, or DSN-like variables. The differential executor already does this correctly; `reviewEnv` and `childEnv` do not.
- A process group (`Setpgid`) and a two-stage kill so a timeout kills the engine and its children, not just the direct child.
- CPU/memory/file-size limits (`rlimit`/cgroups) and an output-size cap; a malicious diff must not exhaust the worker.
- Network disabled for untrusted executable evidence; bubblewrap with `--unshare-net`, a seccomp filter, `--new-session`, and `--die-with-parent`.
- A separate bulkhead for provider calls: per-profile and per-provider semaphores or queues, so one saturated provider cannot starve the review queue. River per-queue `MaxWorkers` is the queue-level bulkhead; `AcquireProfileSlot` is the profile-level semaphore. Extend both rather than adding a global mutex.

**When to use:** The worker parses attacker-controlled diffs and invokes third-party binaries. This is not optional.

**Trade-offs:** Isolation costs CPU/memory and adds failure modes (a too-tight limit looks like an engine crash). Bubblewrap is a sandbox *construction tool*, not a policy: its protection is entirely determined by the arguments passed, and it explicitly does not protect against denial of service. Docker's default seccomp profile is a moderate allowlist; `seccomp=unconfined` removes it, so the worker container's broad setting is a real trade-off and should be narrowed with a custom profile that allows only the namespace syscalls bubblewrap needs.

**Example:**

```go
cmd.Env = []string{
    "PATH=" + path,
    "HOME=" + home,
    "LANG=C.UTF-8",
    "LC_ALL=C.UTF-8",
    providerKeyEnv, // only the explicit provider variable
}
cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
cmd.WaitDelay = 5 * time.Second
```

## Data Flow

### Run Flow

```text
GitHub webhook / poll
    │
    ▼
Trigger (debounce) ──► review_runs row (queued) + ReviewRunArgs in the same tx
    │
    ▼
Run orchestrator claims the run (lease owner + generation, heartbeat goroutine)
    │
    ├─ clone refs/pull/<n>/head (read-only token)
    ├─ resolve HEAD / merge-base; refuse moved head or retarget
    ├─ build change inventory + review plan
    ├─ persist coverage manifest (required units, pending)  ◄── new
    │
    ▼
For each unit (main pass, file, chunk, text route)
    │
    ├─ acquire provider/profile slot (bounded)
    ├─ execute in an isolated cell with per-unit timeout/budget
    ├─ persist raw unit + usage + ledger transition (one tx)
    └─ heartbeat continues independently
    │
    ▼
Finalizer
    │
    ├─ invariant: required pending count == 0?
    │     ├─ yes → verdict, CompleteReviewRun (tx), publish_pending = true
    │     └─ no  → coverage_incomplete, enqueue ReviewRepairArgs (generation+1)
    │
    ▼
Publish saga (control plane)
    │
    ├─ per-PR advisory lock; re-check comparison is current
    ├─ inline review / summary / resolutions / check / status
    └─ publish_state cursor; resume only missing steps
```

### Repair Flow

```text
Reconciler or finalizer finds a run with required pending/retryable items
    │
    ▼
ReviewRepairArgs{run_id, generation+1} (unique by args + live state)
    │
    ▼
Repair worker:
    ├─ re-claim the run under a new lease generation
    ├─ load the ledger, select only units in pending/failed_retryable
    ├─ reuse the workspace if still alive; otherwise re-clone
    ├─ choose the next route/profile (fallback) for each unit
    ├─ persist results + ledger transitions
    └─ re-run the invariant
         ├─ zero → complete as succeeded (or the original verdict)
         └─ non-zero and budget remains → another repair generation
         └─ non-zero and budget exhausted → coverage_incomplete, visible
```

### Key Data Flows

1. **Ingress → queue:** The webhook handler must persist the delivery identity and enqueue the trigger/run durably before returning. GitHub requires a 2XX within 10 seconds and does not retry automatically; redeliveries keep the same `X-GitHub-Delivery` value, so the delivery ID is a correlation key, not a dedupe key by itself. Polling reconciliation is the safety net for missed deliveries.
2. **Run → ledger:** The manifest is persisted before the first unit executes. This is what allows repair to target gaps and what makes the invariant provable after a crash.
3. **Unit → ledger:** The raw result and the ledger transition commit together. If they commit separately, a crash can lose coverage evidence or record coverage for work that was not persisted.
4. **Run → publish:** The terminal write and `publish_pending` commit atomically. Publication is a separate saga with its own retries; a crash before enqueueing cannot lose the obligation.
5. **Ledger → dashboard:** The dashboard reads the ledger projection, not the engine's self-report. The signal is "required terminal / required total" plus pending reasons, not "the engine returned success".

### State Management

```text
Run:    queued ──► running ──► succeeded | inconclusive | failed | superseded
                      │
                      └─ expired lease ──► recovery (generation + 1) ──► running

Unit:   pending ──► running ──► reviewed
                      │      └─► reviewed_by_parts
                      ├─► excluded_policy | excluded_binary |
                      │   excluded_deleted | excluded_submodule | unsupported
                      └─► failed_retryable ──► (repair) ──► reviewed | failed_terminal

Publish: pending ──► inline ──► summary ──► resolutions ──► check ──► status
         (each step idempotent; publish_state records completed steps)
```

The only valid `succeeded` transition is from `running` when the coverage invariant holds. `inconclusive` is for verdict uncertainty; `coverage_incomplete` is for an unmet coverage invariant and must always carry a repairable reason or an explicit, operator-visible terminal reason.

## Suggested Build Order

| Order | Deliverable | Why first | Depends on |
|-------|-------------|-----------|------------|
| 1 | Coverage ledger schema + manifest projection (observe-only) | You cannot repair what you cannot name. Persist expected units and per-item status; keep the existing JSON as a projection. No behavior change yet. | Additive migration; store constants |
| 2 | Fail-closed invariant + reason taxonomy | Prevents a run from claiming `succeeded` when a required item is pending. Makes gaps visible and queryable. | 1 |
| 3 | Targeted repair job + coverage reconcile sweep | Closes gaps without re-running the whole PR. Uses the ledger to select only missing units. | 1, 2 |
| 4 | Per-unit attempt/budget accounting + snooze deadline | Prevents one huge file from starving the rest and prevents infinite deferred work. | 1, 3 |
| 5 | Isolation hardening (env allowlist, workspace sweep, pgid/rlimits, output caps) | Independent security work; can run in parallel with 1–4. Reduces the blast radius of untrusted input. | Existing review pipeline |
| 6 | Provider bulkheads, per-repo fairness, backpressure | Needed at 200+/day; protects the queue from one saturated provider or one huge repo. | 4 |
| 7 | Fault-injection matrix + 200/day load test + dashboard signals | Proves the invariant holds under crashes, provider failures, and malicious inputs. | 2–6 |

**Ordering rationale:**

- The ledger is the foundation; the invariant and repair both depend on it.
- The invariant must land before repair, otherwise repair decisions are based on a derived and possibly stale coverage view.
- Budget accounting follows repair because repair is what consumes the remaining budget; doing it earlier risks building a scheduler before the unit model is settled.
- Isolation is independent and should not block coverage work; it can be a parallel track.
- Bulkheads and fairness only matter once the per-unit model is correct; doing them first would optimize a system that can still silently lose coverage.
- Load testing comes last because it validates the whole design; it should include a kill-mid-unit test, a provider-429 test, an OCR-crash-on-malicious-diff test, a DB-failover test, a disk-full test, and a clock-skew test.

**Parallelization:** Steps 1 and 5 can proceed concurrently (different packages, different risks). Steps 2 and 3 are sequential. Steps 4 and 6 are sequential in the sense that 6 builds on 4's accounting.

## Scaling Considerations

| Scale | Architecture adjustments |
|-------|--------------------------|
| 200 PRs/day (~8.3/h average, 25–40/h burst) | Current run-level model plus ledger/repair is sufficient. Size concurrency from measured p95: `concurrency ≈ throughput × latency`. At 10 min/run, ~1.4 concurrent runs average; plan for 4–6 to absorb bursts. Provider capacity and token budgets are the real limit, not CPU. |
| 1k PRs/day (~42/h) | Add per-repo fairness and per-provider bulkheads; run more than one worker replica (the PG queue and leases already allow it); partition or index the ledger and run tables; add retention for old runs/units/logs. |
| 5k PRs/day (~208/h) | Consider per-unit jobs for `too_large` chunks and a dedicated provider-scheduler; partition `review_runs`/`review_coverage_items` by time; separate the publication path onto its own worker pool; treat GitHub secondary limits and installation token budgets as first-class scheduling constraints. |

### Scaling Priorities

1. **Provider concurrency and token budget.** This is the dominant bottleneck. A review that waits on a saturated profile is not a queue problem; it is a capacity problem. Use per-profile semaphores, circuit breakers, and explicit `capacity_exhausted` outcomes rather than silent snoozing.
2. **Run latency p95 and queue wait.** Apply Little's Law. If p95 run latency is 20 minutes and the arrival rate is 8.3/h, average concurrency is ~2.8; a burst of 40/h needs ~13. Measure before choosing `review_concurrency`.
3. **Database write amplification.** Every unit writes a raw result, usage, and a ledger transition. At 200 PRs/day × 10–100 units, that is 2k–20k units/day and 6k–100k rows/day. PostgreSQL handles this, but add indexes on `(run_id, status)`, batch cleanup, and retention. Keep claim/finalize transactions short; never hold a transaction across OCR.
4. **Workspace disk and process isolation.** Each concurrent run holds a clone and possibly a state directory. Sweep orphans at startup; cap workspace size; use per-run `0700` directories. A killed worker must not leave a clone token on disk.
5. **GitHub API limits.** Installation tokens are ~5k requests/hour; secondary limits trigger on concurrency and bursty mutation. Serialize publication per PR (existing advisory lock), honor `retry-after` and `x-ratelimit-reset`, and prefer conditional requests for polling.

## Anti-Patterns

### Anti-Pattern 1: One Job That Must Review Everything, With No Per-Item Ledger

**What people do:** Treat the run as a single unit of work; on failure, retry the whole run or mark the PR inconclusive.
**Why it's wrong:** Partial results are lost or recomputed, a single bad file consumes the run's attempt budget, and there is no way to prove which files were reviewed. At 200/day, the long tail of large PRs dominates failures.
**Do this instead:** Persist a manifest and a ledger, execute units idempotently, and repair only the missing units.

### Anti-Pattern 2: Coverage as a Denormalized JSON Blob Only

**What people do:** Store per-file coverage in one JSON column and derive counters in application code.
**Why it's wrong:** You cannot query "which runs have a required file pending?" efficiently, you cannot enforce the invariant in the same transaction as the terminal write, and the dashboard can show a stale or self-reported view. The blob is fine as an API projection; it is not a ledger.
**Do this instead:** Normalize `review_coverage_items`; generate the JSON from it for backward compatibility.

### Anti-Pattern 3: Marking Coverage Before the Result Commits

**What people do:** Set a file to `reviewed` as soon as the engine returns, then persist findings/usage in a later write.
**Why it's wrong:** A crash between the two writes leaves coverage claiming work that is not durable. A retry then skips the file because it looks done. This is the exact "silent gap" the milestone forbids.
**Do this instead:** Commit the raw unit result, usage, and ledger transition in one transaction.

### Anti-Pattern 4: Unbounded Snooze

**What people do:** Return `river.JobSnooze` whenever a profile is busy or a token is stale, assuming retries will eventually succeed.
**Why it's wrong:** River's snooze does not consume an attempt; the job can snooze forever. A run can stay "waiting for capacity" past any operational SLA while the dashboard shows a healthy queue.
**Do this instead:** Bound snoozes by count and wall-clock deadline; after the deadline, record `capacity_exhausted`/`token_expired` and enqueue a repair or settle as `coverage_incomplete`.

### Anti-Pattern 5: Retrying at Every Layer

**What people do:** River retries, the OCR wrapper retries, the provider SDK retries, the GitHub client retries, and the worker retries the whole unit.
**Why it's wrong:** Retries multiply. AWS's example: five layers with three attempts each can increase load 243×. During a provider incident this converts a slowdown into an outage.
**Do this instead:** Pick one retry owner per layer, use bounded attempts with exponential backoff and jitter, add a retry budget/token bucket, and classify terminal errors as non-retryable.

### Anti-Pattern 6: Assuming Exactly-Once

**What people do:** Design as if a job runs once because the queue has unique jobs.
**Why it's wrong:** River is at-least-once; unique jobs prevent duplicate *insertion*, not duplicate *execution*. The rescuer can reschedule a job that is still running after the rescue threshold, potentially alongside the original execution. Temporal's heartbeat docs make the same point: a retry can overlap a timed-out attempt.
**Do this instead:** Make every effect idempotent: upserts, marker comments, per-step cursors, and fencing writes. Transactional completion narrows the window for database writes but not for external APIs.

### Anti-Pattern 7: Forwarding the Worker Environment to Untrusted Children

**What people do:** Copy `os.Environ()` into OCR/opencode children and strip only the provider key.
**Why it's wrong:** The child parses attacker-controlled diffs and inherits `QA_DATABASE_URL`, `QA_WORKER_KEY`, `POSTGRES_PASSWORD`, and any other secret in the worker container. A prompt-injection or engine exploit becomes a credential leak.
**Do this instead:** Use an explicit allowlist (`PATH`, locale, the specific provider variable), isolate HOME/XDG, and mirror the differential executor's environment discipline.

### Anti-Pattern 8: Event-Only Triggering

**What people do:** Rely on webhooks to enqueue every PR and assume GitHub will redeliver.
**Why it's wrong:** GitHub requires a 2XX within 10 seconds and does not retry failed deliveries automatically; redelivery is manual or via a scheduled script. A missed delivery means an assigned PR is never reviewed, violating the "no PR falls out of the queue" requirement.
**Do this instead:** Keep polling reconciliation and a stranded-run sweep; treat webhooks as a latency optimization, not the source of truth.

### Anti-Pattern 9: Deleting Coverage Evidence at Completion

**What people do:** Delete `review_units` and the coverage blob when the run finishes to save space.
**Why it's wrong:** You lose the ability to answer "did we review every required file?" after the fact, and you cannot audit a `succeeded` result. The PROJECT.md success criterion is coverage, so the evidence must outlive the run.
**Do this instead:** Prune raw unit payloads, but retain a compact ledger (path, required, status, reason, attempts, generation) for the run retention window.

### Anti-Pattern 10: One Huge File Consuming the Whole Budget

**What people do:** Give the run a single token/time budget and let the first `too_large` file spend it.
**Why it's wrong:** Every subsequent file becomes `token_budget`, so a single pathological file turns a reviewable PR into `coverage_incomplete`. The engine's `too_large` gate is a symptom, not a solution.
**Do this instead:** Reserve budget per unit (weighted by diff size), prioritize critical units, and when the global budget is exhausted, mark the remaining units `budget_exhausted` and enqueue a repair with a fresh budget or a cheaper route, rather than silently marking them not reviewed.

### Anti-Pattern 11: Per-File Jobs Without a Shared Workspace

**What people do:** Fan out every file to its own River job, each cloning the repository.
**Why it's wrong:** Clone cost, OCR session loss, and provider slot contention can make the system slower and less reliable than a run-level job. Job-table growth and finalization complexity increase without a matching coverage benefit.
**Do this instead:** Keep run-level scheduling; split only the units that need cross-worker parallelism (typically `too_large` chunks), and pass a workspace handle or re-clone deliberately with a bounded depth.

## Integration Points

### External Services

| Service | Integration pattern | Notes |
|---------|---------------------|-------|
| GitHub webhooks | HMAC verification, 2XX within 10 s, durable enqueue, `X-GitHub-Delivery` correlation | No automatic retry; redeliveries reuse the delivery ID. Polling reconciliation is mandatory. |
| GitHub REST/Checks API | Installation tokens, conditional requests, per-PR advisory lock for publication, per-step cursor | ~5k requests/hour per installation; secondary limits on concurrency and mutation bursts; honor `retry-after`/`x-ratelimit-reset`. |
| River | Transactional insert, unique jobs, `JobSnooze`, `JobCompleteTx`, per-queue `MaxWorkers`, rescuer, graceful shutdown | At-least-once; unique jobs prevent duplicate insertion, not duplicate execution; rescue can overlap a running attempt. |
| OCR 1.14.x | Vendor JSONL/manifest contract, version pin, per-unit timeout, output cap | `too_large` is not a terminal exclusion; split and review by parts. Contract tests must run in the worker image. |
| opencode 1.19.x | Child process with explicit env, process group, isolated HOME/XDG | Never forward secrets; kill the whole group on timeout. |
| LLM providers | Per-profile semaphore, circuit breaker, token budget, typed capacity errors | Capacity saturation is a scheduling problem, not a failure of the PR. |
| bubblewrap | `--unshare-all`, `--new-session`, seccomp, `--die-with-parent`, bind mounts only as needed | Sandbox policy is entirely caller-defined; does not prevent DoS; use only for executable differential evidence. |
| PostgreSQL LISTEN/NOTIFY | ID-only events; browser refetches through the filtered API | Do not put row data in events; subscribers can drop on overflow. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| webhook → trigger/queue | Function call + River insert in one tx | Acknowledge only after the durable write. |
| trigger → review run | `review_runs` row + `ReviewRunArgs` | One active run per PR via partial unique index; supersede stale heads. |
| run orchestrator → unit executor | In-process call with a per-unit context/budget | Unit executor must not assume the run's context outlives it; persist progress. |
| unit executor → coverage ledger | Store transaction | Raw result + usage + ledger transition commit together. |
| finalizer → publish | `publish_pending` + `PublishReviewArgs` | Terminal write and publish intent in one tx; publication is a separate saga. |
| reconciler → jobs | Enqueue repair/recovery/publish | Level-triggered; unique keys prevent duplicate live jobs. |
| worker ↔ app | River + PostgreSQL only | No shared memory; secrets split by process (`QA_MASTER_KEY` only in `serve`). |
| store ↔ review | Store exposes data and invariant queries; review calls it | `store` must not import `review` (`ARCH-001`); shared status constants live in `store`. |

## Sources

- River — Reliable workers (at-least-once, idempotency, transactional completion, timeouts, shutdown): https://riverqueue.com/docs/reliable-workers — HIGH
- River — Transactional enqueueing: https://riverqueue.com/docs/transactional-enqueueing — HIGH
- River — Transactional job completion (`JobCompleteTx`): https://riverqueue.com/docs/transactional-job-completion — HIGH
- River — Unique jobs (args/period/queue/state, partial unique index, completed retention): https://riverqueue.com/docs/unique-jobs — HIGH
- River — Job retries (default policy, attempts, custom backoff): https://riverqueue.com/docs/job-retries — HIGH
- River — Snoozing jobs (snooze does not consume attempts): https://riverqueue.com/docs/snoozing-jobs — HIGH
- River — Stuck jobs and `JobStuckHandler`: https://riverqueue.com/docs/stuck-jobs — HIGH
- River — Maintenance services (rescuer, `RescueStuckJobsAfter`, duplicate-execution risk): https://riverqueue.com/docs/maintenance-services — HIGH
- River — Graceful shutdown (soft/hard stop, cancellation): https://riverqueue.com/docs/graceful-shutdown — HIGH
- River — Multiple queues (per-queue `MaxWorkers`, isolation): https://riverqueue.com/docs/multiple-queues — HIGH
- River — Pausing queues: https://riverqueue.com/docs/pausing-queues — HIGH
- River — Job cancellation: https://riverqueue.com/docs/cancelling-jobs — HIGH
- River — Error and panic handling: https://riverqueue.com/docs/error-handling — HIGH
- River — Inserting many jobs (`InsertMany`): https://riverqueue.com/docs/inserting-many-jobs — HIGH
- Temporal — Detecting activity failures (heartbeats, heartbeat timeout, overlapping retries, idempotency): https://docs.temporal.io/encyclopedia/detecting-activity-failures — HIGH
- Temporal — Workflow execution (event history, deterministic replay, Continue-As-New): https://docs.temporal.io/workflow-execution — HIGH
- AWS — Timeouts, retries, and backoff with jitter (retry budgets, amplification, idempotency): https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter — HIGH
- AWS SQS — Visibility timeout (lease semantics, heartbeat extension, at-least-once): https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html — HIGH
- AWS SQS — Dead-letter queues (`maxReceiveCount`, poison messages): https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html — HIGH
- Kubernetes — Controllers (level-triggered reconciliation, desired vs current state, idempotent, stateless): https://kubernetes.io/docs/concepts/architecture/controller/ — HIGH
- Martin Kleppmann — How to do distributed locking (fencing tokens, lease pauses): https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html — HIGH
- microservices.io — Saga (orchestration/choreography, compensation): https://microservices.io/patterns/data/saga.html — HIGH
- microservices.io — Transactional outbox (atomic DB + message, duplicate publication, idempotent consumer): https://microservices.io/patterns/data/transactional-outbox.html — HIGH
- microservices.io — Pattern index (idempotent consumer, circuit breaker): https://microservices.io/patterns/index.html — HIGH
- Microsoft Azure Architecture Center — Bulkhead pattern: https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead — HIGH
- Microsoft Azure Architecture Center — Circuit Breaker pattern: https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker — HIGH
- Spring Batch — Chunk-oriented processing (commit interval, `JobRepository`, `ExecutionContext`, restart, idempotent writer caveat): https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing.html — HIGH
- GitHub — Best practices for using webhooks (10 s response, delivery IDs, redeliveries): https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks — HIGH
- GitHub — Handling failed webhook deliveries (no automatic retry, manual/programmatic redelivery): https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries — HIGH
- GitHub — REST API best practices (conditional requests, pagination, secondary limits, backoff): https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api — HIGH
- GitHub — REST API rate limits (installation tokens, secondary limits, `retry-after`): https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api — HIGH
- Stripe — Designing robust and predictable APIs with idempotency (idempotency keys, retries): https://stripe.com/blog/idempotency — HIGH
- bubblewrap — Sandbox construction (namespaces, seccomp, capabilities, threat model, DoS caveat): https://github.com/containers/bubblewrap — HIGH
- Docker — Seccomp profiles (default allowlist, `seccomp=unconfined` trade-off): https://docs.docker.com/engine/security/seccomp/ — HIGH
- PR-Agent — GitHub app server source (in-process asyncio tasks, delivery-ID TTL cache, per-PR task slots, no durable broker): https://raw.githubusercontent.com/qodo-ai/pr-agent/main/pr_agent/servers/github_app.py — MEDIUM (implementation evidence from source, not a design document)
- reviewdog — README (CI-invoked CLI, diff filtering, isolation from the CI runner): https://github.com/reviewdog/reviewdog — MEDIUM

---

*Architecture research for: reliable per-item PR review at >200 items/day*
*Researched: 2026-12-02*
