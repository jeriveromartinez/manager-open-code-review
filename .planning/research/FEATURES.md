# Feature Research

**Domain:** Automated pull-request review — guaranteed coverage of assigned PRs
**Researched:** 2026-12-02
**Confidence:** HIGH on reliability patterns; MEDIUM on competitor specifics (their docs do not describe failure/coverage handling)

## Framing: What "Guaranteed Coverage" Actually Requires

Retries alone do not guarantee coverage. A reliable reviewer needs six things working
together, and the feature list below is organized around them:

1. **A desired-state record** — every assigned PR at a specific head SHA is expected to
   have a coverage-complete review.
2. **A durable per-file ledger** — what was reviewed, by which route, and why anything was not.
3. **A reconciliation controller** — compares desired vs actual and re-drives divergence,
   instead of trusting that an enqueue happened.
4. **Classified, bounded recovery** — transient errors retry; capacity errors snooze;
   permanent content errors terminate with a reason; nothing retries forever.
5. **Truthful terminal states** — a partial review can never be reported as success.
6. **A measured guarantee** — coverage is an SLO with operator-visible burn, not a hope.

The existing system already has the raw materials (per-file states, `too_large` splitting,
River retries, leases, polling reconciliation, idempotent publication, QA dashboard). The
gap is that these are not yet tied together into a completeness contract. The features
below are therefore mostly **wiring and semantics**, not new product surface — which fits
the milestone's stabilization scope.

## Coverage Semantics (definition of "completely reviewed")

This taxonomy is the prerequisite for every other feature; requirements should adopt it
verbatim or explicitly diverge from it.

**Required file:** changed in the incremental diff, not matched by a policy exclusion
(generated, vendored, lockfile), and not inherently unreviewable content.

**Terminal per-file states:**

| State | Meaning | Recoverable? | Allowed in `succeeded`? |
|-------|---------|--------------|--------------------------|
| `reviewed` | Full content analyzed and (if enabled) verified | — | Yes |
| `reviewed_by_parts` | Every part analyzed; findings reassembled | — | Yes, if all parts terminal |
| `excluded_policy` | Matched a declared exclusion pattern | No (by design) | Yes, only for optional files |
| `excluded_unsupported` | Language/format has no analyzer | No | Yes, only for optional files |
| `binary` / `deleted` / `submodule` | Content is not reviewable | No | Yes |
| `failed_transient` | Provider/timeout/network failure | Yes | **No** |
| `failed_permanent` | Deterministic analysis failure or poisoned input | Only by policy change | **No** for required files |
| `skipped_budget` | Token/time budget exhausted | Yes, via escalation | **No** for required files |

**Coverage complete** = every required file is `reviewed` or `reviewed_by_parts`; every
other file is terminal with a reason; zero required files in a failed/skipped state.
Coverage must be **computed from the ledger**, never inferred from "the run ended".

This distinction matters: an unrecoverable gap (binary, unsupported) is acceptable; a gap
caused by a provider, budget, or worker is not, and must be visible as such.

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist. Missing these = the product's core promise is false.

| ID | Feature | Why Expected | Complexity | Notes (current state) |
|----|---------|--------------|------------|-----------------------|
| TS-1 | **Per-file coverage ledger with terminal states and reason codes** | "Complete" must be computable and auditable per file, not inferred | MEDIUM | Partial. Per-file states (`excluded`/`deleted`/`binary`/`submodule`, parts) exist; add one durable ledger per run, required-vs-optional classification, and a stable reason code for every non-reviewed file |
| TS-2 | **Completeness gate and truthful terminal status** | A partial review must never publish as success — this is the milestone's core value | MEDIUM | Partial. `coverage_incomplete`/`inconclusive` exist but are reached for operational causes; invert the default so `succeeded` is only possible when the ledger has no recoverable gap |
| TS-3 | **Error taxonomy + bounded retry with backoff and jitter** | Transient provider failures are normal at 200 PR/day | MEDIUM | Partial. River gives max attempts + quartic backoff with ±10% jitter; `ProfileCapacityError`/`CloneTokenStaleError` already snooze. Add explicit classification for 429/5xx/network/timeout vs capacity vs budget vs permanent, and a retry budget |
| TS-4 | **Fallback review routes on provider failure** | One vendor outage must not leave required files unreviewed | HIGH | Partial. Profile fallback, chunked path and text route exist; make route selection consume the ledger's *missing files* rather than restarting the whole run |
| TS-5 | **Large-file partitioning with part-level accounting** | `too_large` files are currently excluded, which violates the milestone promise | HIGH | Partial. Splitting exists; require every required part to reach a terminal reviewed state, reassemble findings, cap part count, and retry a failed part alone |
| TS-6 | **Crash-safe resume / checkpointing** | Worker SIGKILL/OOM must not lose completed work or strand a run | HIGH | Partial. Run-level resume and terminal writes with `context.WithoutCancel` exist; add per-file/part progress so a retry resumes instead of redoing the whole review |
| TS-7 | **Lease heartbeat and deterministic stale-run reclamation** | `pending`/`running` rows must not accumulate | MEDIUM | Partial. Heartbeat and watchdog exist; add expiry-driven reclaim, fencing to reject zombie terminal writes, and visibility into reclaimed runs |
| TS-8 | **Assigned-PR intake ledger with eligibility reason codes** | No assigned PR may disappear without an explicit, visible reason | MEDIUM | Gap. Add a durable row per (PR, head SHA) and stable codes for draft, fork, team, policy, profile disabled, CI gate, closed, bot author, no reviewable files |
| TS-9 | **Desired-vs-actual reconciliation sweep** | Retries cannot guarantee coverage; only a controller can | MEDIUM-HIGH | Partial. Polling reconciliation drives triggers; extend it to compare every assigned PR/head against the latest complete run and enqueue missing or stale work |
| TS-10 | **Idempotent, resumable publication** | Retrying or re-running must not duplicate comments/checks | LOW-MEDIUM | Exists (markers + `publish_state`). Extend the same guarantees to re-runs of `coverage_incomplete` runs |
| TS-11 | **Bounded concurrency and basic backpressure** | Bursts and the 200/day target must not cause retry storms or DB contention | MEDIUM | Partial. Concurrency is configurable; add per-provider and per-repo limits, queue depth/age metrics, admission control that **defers** (never drops) work, and honoring `Retry-After` |
| TS-12 | **Operator visibility: coverage and queue signals** | The guarantee is unverifiable without a signal | MEDIUM | Partial. QA dashboard and `/api/qa/summary` exist; add coverage-complete %, incomplete-by-reason, oldest unreviewed assigned PR, queue age, retry rate, reclaimed-run count |
| TS-13 | **Manual retry / re-review control** | Operators need a safe recovery action with no DB surgery | LOW | Gap/partial. Provide an audited action that re-enqueues the same head; rely on TS-10 for safety |
| TS-14 | **Timeouts at every layer** | A hung provider call otherwise holds a concurrency slot forever | LOW-MEDIUM | Partial. Run/attempt timeouts exist; ensure per-call and per-file deadlines, cancellation propagation, and timeout classification as transient |

### Differentiators (Competitive Advantage)

Features that set the product apart. None are required to keep the core promise, but they
make the guarantee cheap to operate and easy to trust.

| ID | Feature | Value Proposition | Complexity | Notes |
|----|---------|-------------------|------------|-------|
| D-1 | **Per-file/per-part retry instead of whole-run retry** | Failed work is a small fraction of a run; retrying only it cuts tokens and latency dramatically at 200/day | HIGH | Requires TS-1 and TS-6. Retry the failed file/part with the same or escalated route; keep successful work |
| D-2 | **Budget-aware escalation ladder** | Cheap model → stronger model → finer split → human request, chosen by remaining budget and failure class | HIGH | Requires TS-3/TS-4. Record the escalation reason per file so cost is explainable |
| D-3 | **Coverage SLO with error budget and burn-rate alerting** | Turns "every PR is reviewed" into an operational contract, not a slogan | MEDIUM | Requires TS-1/TS-12. Multiwindow, multi-burn-rate alerts (e.g., 14.4x/1h page, 6x/6h page, 1x/3d ticket) |
| D-4 | **Per-file provenance** | Shows route, profile, model, attempts, tokens, duration and evidence for every file — answers "why was this not reviewed?" | MEDIUM | Build on TS-1; expose in PR detail, keep payloads bounded |
| D-5 | **Fairness and priority scheduling** | A large repo or one team cannot starve others; age-based priority protects the oldest unreviewed PR | MEDIUM-HIGH | Per-repo quotas + priority classes; depends on TS-11 |
| D-6 | **Incident grouping and blast-radius view** | Collapses 40 separate failures into "profile X returning 429, 12 PRs affected" | MEDIUM | Group by classified root cause and provider; link to affected PRs and a retry-all action |
| D-7 | **Coverage continuity and backfill across incremental runs** | If a file becomes reviewable later (analyzer upgrade, policy change), the gap is backfilled instead of silently aging | HIGH | Compare ledger history per PR; re-drive only gaps |
| D-8 | **Deterministic replay / artifact capture** | A failed review can be reproduced and audited without re-cloning or re-calling providers | MEDIUM-HIGH | Capture diff, plan, prompts, raw outputs keyed by run ID, with retention policy |
| D-9 | **Coverage-aware check run** | The GitHub check states "42/42 files reviewed" or "40/42, 2 incomplete (reasons)" instead of a bare pass/fail | LOW-MEDIUM | Use GitHub conclusions: `success`, `neutral` (incomplete but not blocking), `failure` (policy-defined), `timed_out`, `cancelled`; never `success` with recoverable gaps |
| D-10 | **Policy dry-run / coverage simulation** | Lets leads see which files a policy would exclude or fail before enabling it | MEDIUM | Reuses the ledger against a hypothetical policy; no provider calls |

### Anti-Features (Commonly Requested, Often Problematic)

| ID | Anti-Feature | Why Requested | Why Problematic | Alternative |
|----|--------------|---------------|-----------------|-------------|
| AF-1 | **Infinite or unbounded retries** | "Never give up on coverage" | Amplifies provider outages, burns quota, starves the queue and hides the real fault | Bounded attempts + retry budget (retries < ~10% of work) + dead-letter + operator action (SRE retry-budget guidance) |
| AF-2 | **Optimistic success / silent partial coverage** | Makes dashboards green and checks pass | Destroys trust: a green check that missed files is worse than a visible gap | Completeness gate with `coverage_incomplete` and a per-file missing list (TS-2) |
| AF-3 | **Whole-run retry for a single failed file** | Simplest recovery to implement | Multiplies tokens/latency, can loop on the same poisoned file, wastes successful work | Per-file/part retry from checkpoint (D-1) |
| AF-4 | **Unbounded concurrency to drain a backlog** | "More workers = faster catch-up" | Rate-limit storms, DB contention, token exhaustion, cascading failures; worsens the backlog | Bounded per-provider/per-repo concurrency, admission control, age priority (TS-11, D-5) |
| AF-5 | **Global serialization / head-of-line blocking** | Easy consistency reasoning | One large or poisoned PR stalls every other review | Per-PR/run isolation, per-run timeouts, dead-lettering (TS-14, TS-7) |
| AF-6 | **Auto-escalating every gap to human review** | "A human will fix it" | Notification fatigue; humans stop looking, so real gaps are missed | Policy thresholds + a prioritized operator action queue (D-6) |
| AF-7 | **Silent skips/exclusions** | Avoids surfacing noise | Coverage debt becomes invisible; the system cannot prove its own promise | Mandatory reason code per non-reviewed file (TS-1) |
| AF-8 | **Horizontal autoscaling as the reliability fix** | Intuitive cure for backlog | Does not fix missing ledger semantics or false success; adds infrastructure this milestone excludes | Fix ledger, reconciliation and backpressure first (TS-1/TS-9/TS-11) |
| AF-9 | **Full re-review on every push by default** | "Always review everything" | Cost and latency explode; most of the diff is unchanged | Incremental review by default, full re-review on demand |
| AF-10 | **Aggregate-only coverage percentage** | Easy to chart | Hides which files are missing and why; percentage can be gamed or drift | Per-file ledger as the source of truth; aggregate is a derived view (TS-1) |
| AF-11 | **Dead-letter queue with no operator workflow** | "We have a DLQ, so failures are handled" | A DLQ nobody watches is a silent graveyard | Action queue, grouped incidents, alerting and a retry action (D-6, TS-12/13) |
| AF-12 | **Turning a provider outage into a red PR check** | "The review failed, so fail the check" | Punishes the PR author for an infrastructure fault and creates false negatives | `neutral`/pending + retry + incident alert; reserve `failure` for content/policy findings (D-9) |
| AF-13 | **Retrying permanent/unsupported content forever** | "Maybe the next attempt works" | Burns budget on content that can never be analyzed | Terminal `excluded_unsupported` / `failed_permanent` with a reason (TS-1) |

## Feature Dependencies

```
TS-1 Coverage ledger
    ├──requires──> exclusion reason taxonomy
    ├──enables───> TS-2 Completeness gate ──enables──> D-9 Coverage-aware check
    │                                          └──────> TS-12 Dashboard / D-3 SLO
    └──enables───> D-4 Per-file provenance
                       └──enables──> D-1 Per-file retry

TS-3 Error taxonomy + bounded retry
    ├──enables───> TS-4 Fallback routes
    │                 └──enables──> D-2 Escalation ladder
    └──enables───> AF-11-avoidance: dead-letter + operator action queue

TS-6 Checkpointing ──enables──> D-1 Per-file retry ──enables──> D-7 Backfill

TS-7 Lease + stale reclamation ──enables──> TS-9 Reconciliation sweep

TS-8 Intake ledger + reason codes ──enables──> TS-9 Reconciliation sweep

TS-10 Idempotent publication ──enables──> TS-13 Manual retry (safe re-run)

TS-11 Backpressure ──enables──> D-5 Fairness/priority

TS-1 + TS-11 + TS-12 ──enables──> D-3 Coverage SLO
```

### Dependency Notes

- **TS-1 → TS-2:** The completeness gate is only meaningful if coverage is computed from a
  ledger. Do not build the gate on counts inferred from run status.
- **TS-1 → D-1:** Per-file retry needs to know which file failed and what state it is in.
- **TS-6 → D-1:** Retrying a failed part without checkpointing redoes successful work.
- **TS-3 → TS-4/D-2:** Fallback and escalation must key off failure class; a blind fallback
  on a permanent error just wastes another provider call.
- **TS-8 → TS-9:** The reconciliation sweep needs a list of assigned PRs independent of
  whether a trigger was ever enqueued; the intake ledger is that list.
- **TS-7 → TS-9:** Reconciliation must reclaim stale leases, or it will keep seeing a
  phantom `running` run and skip the PR.
- **TS-10 → TS-13/D-7:** Any re-run must be safe to publish repeatedly; publication
  idempotency is the precondition.
- **AF-4 conflicts with TS-11:** "Drain the backlog fast" and bounded concurrency are
  incompatible; choose bounded deferral.
- **AF-9 conflicts with incremental review:** Full re-review by default negates the
  incremental design; make it an explicit action.
- **AF-12 conflicts with D-9:** A check conclusion chosen for infrastructure failure
  conflicts with truthful coverage reporting.

## MVP Definition

This milestone is stabilization, so the "MVP" is the smallest set that makes the core
promise true — not the smallest shippable feature set.

### Launch With (v1)

- [ ] **TS-1** Per-file coverage ledger with reason codes — the foundation for every claim
- [ ] **TS-2** Completeness gate and truthful terminal status — the core value
- [ ] **TS-3** Error taxonomy + bounded retry with backoff/jitter — handles the normal failure rate
- [ ] **TS-5** Part-level `too_large` coverage — closes the known exclusion gap
- [ ] **TS-7** Stale-run reclamation — stops the queue from accumulating phantom work
- [ ] **TS-8** Intake ledger + eligibility reasons — makes "every assigned PR" provable
- [ ] **TS-9** Reconciliation sweep — the actual guarantee mechanism
- [ ] **TS-10** Idempotent publication for re-runs — makes retry safe
- [ ] **TS-12** Coverage/queue visibility — makes the guarantee measurable
- [ ] **TS-13** Manual retry — gives operators a recovery path
- [ ] **TS-4** Fallback routes — required so provider outages do not become gaps
- [ ] **TS-6** Checkpointing — required to survive worker loss without rework
- [ ] **TS-11** Backpressure — required for the 200 PR/day target
- [ ] **TS-14** Layered timeouts — cheap insurance against hung slots

### Add After Validation (v1.x)

- [ ] **D-1** Per-file/part retry (once the ledger and checkpoints are proven)
- [ ] **D-2** Escalation ladder (once failure classes and budgets are measured)
- [ ] **D-3** Coverage SLO + burn-rate alerts (once coverage is trustworthy for a period)
- [ ] **D-4** Per-file provenance in the UI (once the ledger has stable fields)
- [ ] **D-5** Fairness/priority scheduling (once queue age becomes a real constraint)

### Future Consideration (v2+)

- [ ] **D-6** Incident grouping and blast-radius view
- [ ] **D-7** Coverage continuity/backfill across runs
- [ ] **D-8** Deterministic replay/artifact capture
- [ ] **D-9** Coverage-aware check run (low cost; could move earlier if checks are the operator signal)
- [ ] **D-10** Policy dry-run/coverage simulation

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| TS-1 Coverage ledger | HIGH | MEDIUM | P1 |
| TS-2 Completeness gate | HIGH | MEDIUM | P1 |
| TS-3 Error taxonomy + retry | HIGH | MEDIUM | P1 |
| TS-4 Fallback routes | HIGH | HIGH | P1 |
| TS-5 Part-level `too_large` | HIGH | HIGH | P1 |
| TS-6 Checkpointing | HIGH | HIGH | P1 |
| TS-7 Stale reclamation | HIGH | MEDIUM | P1 |
| TS-8 Intake ledger + reasons | HIGH | MEDIUM | P1 |
| TS-9 Reconciliation sweep | HIGH | MEDIUM-HIGH | P1 |
| TS-10 Idempotent publication | HIGH | LOW-MEDIUM | P1 |
| TS-11 Backpressure | MEDIUM | MEDIUM | P1 (200/day target) |
| TS-12 Coverage/queue visibility | HIGH | MEDIUM | P1 |
| TS-13 Manual retry | MEDIUM | LOW | P1 |
| TS-14 Layered timeouts | MEDIUM | LOW-MEDIUM | P1 |
| D-1 Per-file retry | HIGH | HIGH | P2 |
| D-2 Escalation ladder | HIGH | HIGH | P2 |
| D-3 Coverage SLO | HIGH | MEDIUM | P2 |
| D-4 Per-file provenance | MEDIUM | MEDIUM | P2 |
| D-5 Fairness/priority | MEDIUM | MEDIUM-HIGH | P2 |
| D-6 Incident grouping | MEDIUM | MEDIUM | P3 |
| D-7 Backfill | MEDIUM | HIGH | P3 |
| D-8 Replay/artifacts | MEDIUM | MEDIUM-HIGH | P3 |
| D-9 Coverage-aware check | HIGH | LOW-MEDIUM | P2 |
| D-10 Policy simulation | LOW-MEDIUM | MEDIUM | P3 |

**Priority key:**
- P1: Required for this milestone's core promise
- P2: Should have, add when P1 is stable
- P3: Nice to have, future consideration

## Competitor Feature Analysis

Competitor docs are thin on failure semantics; "not documented" is not evidence that a
feature is absent. Treat these rows as LOW confidence.

| Capability | CodeRabbit | Greptile | Qodo | Our Approach |
|------------|------------|----------|------|--------------|
| Re-run control | `@coderabbitai review` (incremental) and `full review` | Automatic per PR; no documented re-run command | Not documented | Manual retry (TS-13) + reconciliation (TS-9) |
| Partial/failed review handling | Usage dashboard shows "blocked or continued with credits"; no automatic retry policy documented | Not documented | Not documented | Explicit `coverage_incomplete` + per-file ledger (TS-1/2) |
| Per-file coverage reporting | Review threads (addressed/outdated/resolved), not file coverage | Not documented | Not documented | Per-file terminal states + dashboard (TS-1/12) |
| Large PR/file handling | Scope controls (branches, drafts, labels, WIP exclusions); incremental paused after commits | Not documented | Risk ranking/prioritization, not size handling | Partitioned parts with part-level accounting (TS-5) |
| Concurrency/rate limits | Per-identity rolling windows; credit overage; earlier runs superseded | Not documented | Not documented | Per-provider token bucket + bounded concurrency + deferral (TS-11) |
| Truthful check status | Not documented | Not documented | Not documented | Coverage-aware conclusions, never `success` with recoverable gaps (D-9) |
| Operator alerting | Usage dashboard | Not documented | Not documented | Coverage SLO burn-rate + grouped incidents (D-3/D-6) |

**Positioning:** the commercial products compete on finding quality; documented
coverage-guarantee semantics are rare. A self-hosted reviewer that can *prove* every
required file was reviewed — and reports gaps honestly — is a credible differentiator.

## Sources

- River job retries and dead-letter queue (official docs, HIGH): https://riverqueue.com/docs/job-retries and https://riverqueue.com/docs/pro/dead-letter-queue — max attempts, quartic backoff with ±10% jitter, dead-letter retry
- Temporal activity heartbeats/timeouts (official docs, HIGH): https://docs.temporal.io/encyclopedia/detecting-activity-failures — heartbeat timeout triggers retry; heartbeat details support resumption
- OpenAI rate-limit guidance (official docs, HIGH): https://developers.openai.com/api/docs/guides/rate-limits — 429 handling, `Retry-After`, exponential backoff with jitter, aborting on long server delays
- GitHub Checks API (official docs, HIGH): https://docs.github.com/en/rest/checks/runs — conclusions `success`, `failure`, `neutral`, `cancelled`, `skipped`, `timed_out`, `action_required`, `stale`; statuses `queued`, `in_progress`, `completed`
- Google SRE Book, Handling Overload (HIGH): https://sre.google/sre-book/handling-overload/ — retry budget (<10% of requests, 3 attempts/request), load shedding, adaptive throttling
- Google SRE Workbook, Alerting on SLOs (HIGH): https://sre.google/workbook/alerting-on-slos/ — multiwindow multi-burn-rate alerting
- Stripe idempotent requests (HIGH): https://docs.stripe.com/api/idempotent_requests — safe retries with idempotency keys, retention window
- CodeRabbit FAQ (MEDIUM/LOW): https://docs.coderabbit.ai/faq — rate limits, superseding, command-based reviews, usage dashboard
- Greptile docs (LOW): https://www.greptile.com/docs/introduction — auto-review lifecycle, no failure/coverage detail
- Qodo features (LOW): https://www.qodo.ai/features/ — severity, remediation, risk ranking, no failure/coverage detail

---
*Feature research for: guaranteed coverage of assigned pull requests*
*Researched: 2026-12-02*
