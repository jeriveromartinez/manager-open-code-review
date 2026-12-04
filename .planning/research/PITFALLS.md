# Pitfalls Research — Guaranteed-Coverage PR Review at Scale

**Domain:** Automated pull-request review — guaranteed per-file coverage, retry/reliability semantics, >200 PRs/day
**Researched:** 2026-12-02
**Confidence:** HIGH for code-path findings (verified in this repository); MEDIUM for volume estimates and OCR manifest edge cases
**Scope:** Additions to the existing Go + PostgreSQL + River + OCR 1.14.1 system. The current system is not re-researched here. Phase names are thematic and map to the roadmap in this order:

1. Coverage truth & terminal policy
2. Large-file/chunk repair
3. Budget & retry semantics
4. Queue, capacity & recovery
5. Publication idempotency & GitHub limits
6. Observability, load & rollout verification

The recurring mistake in this domain is treating "the engine returned" as "the PR was reviewed", and treating every layer's local retry as harmless. At 200 PRs/day those assumptions compound into retry storms, duplicate GitHub artefacts, and dashboards that report success while files were never reviewed.

## Critical Pitfalls

### Pitfall 1: Terminal failure is sticky — the retry you added never fires

**What goes wrong:**
A run that ends `failed` or `inconclusive` blocks redelivery for the same comparison. `blocksSameSHA` treats `queued`, `running`, `succeeded`, `inconclusive` and `failed` alike (`internal/review/trigger.go:1004-1013`), and `enqueueForHead` returns early when any of those covers the head (`internal/review/trigger.go:553-576`). Webhooks, polling, reconciliation and the watchdog only repair queued/running runs. Only an explicit manual retry creates a new run. A provider outage, exhausted profile capacity, or a killed worker therefore leaves the PR permanently non-succeeded; the coverage guarantee is only as good as the first attempt chain.

**Why it happens:**
Retries are added inside the worker and assumed to be sufficient. The deduplication guard was designed to prevent duplicate reviews, not to retry operational failures. A terminal status is read as "already reviewed" instead of "this attempt ended".

**How to avoid:**
- Define terminal error classes explicitly:
  - Operational/retryable: `llm_error`, `timeout`, `capacity`, `interrupted`, `git_transient`, `token_expired` after renewal.
  - Coverage-irrecoverable: `binary`, `deleted`, `submodule`, `unsupported_ext`, policy-excluded.
  - Configuration/terminal: `config`, `invalid_parameter`, auth failures.
- For operational classes, automatically create a new run for the same comparison after a cooldown, with a per-comparison retry cap and jittered backoff. Keep the check run honest while retrying (`in_progress` or a visible retry state), and keep publication idempotent across runs.
- Never auto-retry configuration/auth errors or irrecoverable coverage. Those should stay terminal and be visible as human-actionable.

**Warning signs:**
- `failed`/`inconclusive` rows for a head that never gets a new run.
- Operators using the manual retry action routinely.
- A provider outage followed by a flat line of non-succeeded PRs.
- Drift between "runs attempted" and "PRs reviewed" after an incident.

**Phase to address:** Phase 1 (coverage truth & terminal policy), with the re-drive implemented in Phase 3.

---

### Pitfall 2: Retry amplification across four independent layers

**What goes wrong:**
Retries exist at several layers, each bounded locally:
- River review job attempts: 3 (`internal/jobs/jobs.go:76-97`).
- Internal fallback profiles: one full main pass per candidate (`internal/review/run.go:1235-1409`).
- Capacity waits and clone-token waits: up to 12 each (`maxCapacityWaits`, `maxCloneTokenWaits`), up to 5 minutes per wait.
- Watchdog lease recoveries: 3 (`internal/store/review.go:1258-1267`).
- Reconciliation re-enqueues queued work, and publish jobs get 5 attempts before River discards them.

Each fallback re-runs the whole main pass; a timeout late in the pass can be retried on two or three profiles, each spending nearly the full budget. AWS's Builders' Library shows a five-level chain with three attempts per level can amplify load ~243×. During a provider outage, every PR multiplies calls, worsening the outage and collapsing throughput.

**Why it happens:**
Every layer looks safe in isolation ("max 3 attempts"), so no one owns the aggregate. Fallback is implemented as a full-pass retry because unit-level retry is harder. River snooze is explicitly not a failure and does not consume attempts, so it can repeat indefinitely if not separately bounded.

**How to avoid:**
- Establish one retry authority per run with a global attempt/deadline/cost ledger.
- Classify the error once; do not let each layer reinterpret it.
- Cap fallbacks by evidence and remaining time/budget, not by "any budget left". A fallback that starts with one minute or one token will fail and add noise.
- Add per-attempt time caps and checkpoint completed units; never restart a full pass after a partial success.
- Circuit-break a provider after consecutive failures; use jittered backoff, not synchronized retries.
- Distinguish "retry the failed unit" from "restart the review".

**Warning signs:**
- Attempts per run > 2, or fallback attempts clustering after one error.
- Provider request volume spikes during an outage while success rate stays flat.
- Cost rises without a matching rise in completed reviews.
- Queue age grows while retries run; `recovery_count` rises across many runs.

**Phase to address:** Phase 3 (budget & retry semantics).

---

### Pitfall 3: Unknown token usage is treated as zero — and silently disables coverage

**What goes wrong:**
`chunkAllowance` returns 0 when `usageKnown` is false (`internal/review/chunked.go:282-294`). In `execute`, that makes `attemptBudget <= 0`, sets `budgetBlocked`, and returns `inconclusive: token_budget` without running the next attempt (`internal/review/run.go:1287-1298`, `1410-1419`). `newRunResume` marks `usageKnown=false` when any persisted unit lacks a usage summary (`internal/review/resume.go:124-155`), and a failed OCR call without a summary does the same. One provider failure with missing usage therefore permanently stops budgeted retries and chunking.

The opposite error also exists: a failed `loadResume` returns an empty resume with `spent=0, usageKnown=true` (`internal/review/resume.go:192-202`), so a database hiccup lets the run overspend. Budgeted teams can end up with worse coverage than uncapped teams, while uncapped teams get unpredictable cost.

**Why it happens:**
Usage is treated as an accounting detail rather than a first-class uncertainty. "Unknown = no budget left" is chosen to avoid overspend, but it converts an observability gap into a coverage gap. The resume-read failure takes the optimistic path, producing the opposite error.

**How to avoid:**
- Model unknown usage explicitly: reserve a worst-case per-attempt amount (per-call cap, or a policy-defined retry allowance) instead of zero.
- Persist spend and uncertainty per attempt, including failed attempts that may have spent tokens.
- If usage is unknown, allow a bounded retry with a hard per-call cap rather than stopping all work.
- Treat a resume read failure as "accounting unavailable" with a visible code; do not reset spend to zero silently.
- Expose `usage_known` and `budget_exhausted` as separate reasons in coverage and logs.

**Warning signs:**
- `token_budget` runs with zero attempts after the first failure.
- `usage_known=false` in runs that still had unreviewed files.
- Recorded spend significantly below provider billing.
- Retries stop immediately after a timeout or truncated JSONL.
- Budgeted teams have a higher `coverage_incomplete` rate than uncapped teams.

**Phase to address:** Phase 3 (budget & retry semantics).

---

### Pitfall 4: The budget hierarchy spends required coverage on optional work

**What goes wrong:**
Architecture analysis carves up to twice its share because OCR 1.14.1 re-reviews the whole range and the output is discarded (`internal/review/run.go:1017-1048`; `docs/phase6-runbook.md`). Verification reserves 20% by default (`internal/review/run_verify.go:79-132`). Only then do the main pass, chunks and text route share the remainder. Analysis runs before chunking (`internal/review/run.go:1464-1500` vs `1549-1566`). A large main pass can consume the rest; `reviewTooLargeFiles` then marks every remaining file `token_budget` without trying (`internal/review/chunked.go:308-315`), and the first huge file can starve later files.

The Core Value says coverage comes first, but the spend order says analysis and verification come first.

**Why it happens:**
Budgets were added phase by phase; each phase reserved for itself. Analysis was designed as a separate observation, not as a competitor for coverage. `stopBudget` is a single global flag, so one expensive file stops all later files.

**How to avoid:**
- Reserve coverage budget first: a per-required-unit floor plus a per-file or round-robin allowance.
- Run analysis from a separate budget, or only after required coverage is complete; make it preemptible.
- If coverage and analysis compete, fail analysis, not coverage.
- Expose a budget ledger per phase and per file; treat `token_budget` pending as a failure of the coverage guarantee, not a normal outcome.
- Never let one file consume the entire chunk allowance.

**Warning signs:**
- Pending reasons concentrated in chunked/text files.
- Analysis-enabled teams have more `token_budget` runs.
- The first file in a PR consumes most chunk spend; later files are never attempted.
- Architecture token share is high while coverage is flat.

**Phase to address:** Phase 3 (budget & retry semantics), with chunk fairness in Phase 2.

---

### Pitfall 5: Large-file chunking explodes into an unbounded number of model calls

**What goes wrong:**
Each `too_large` file is split into fixed windows of about 30% of the context ceiling and reviewed sequentially (`internal/review/chunked.go:273-280`, `300-427`; `internal/review/diffchunks.go:190-323`). A 10 MB generated file produces dozens of calls; each call repeats the prompt/context; a 45-minute run deadline is reached long before the end. There is no preflight estimate, no cap on chunks per file or per run, and no default exclusion for lockfiles (`go.sum`, `package-lock.json`), generated code, or minified files.

A single line longer than the chunk budget cannot be split within a line and remains `too_large`; rename diffs return `chunk_error` (`internal/review/diffchunks.go:14-18`, `193-212`). The file is then pending, or `reviewed_by_parts` is counted as covered, which understates the quality loss.

**Why it happens:**
"Split the file" sounds linear, but cost is multiplicative: chunks × prompt overhead × latency. Teams validate with one medium file and ship; production has generated code and lockfiles.

**How to avoid:**
- Preflight: estimate chunks, wall time, and tokens before starting; enforce hard caps per file and per run.
- Exclude generated/lock/minified paths by default with an explicit, auditable `irrecoverable_generated` category; do not silently widen `excluded`.
- Split adaptively with overlap and a cross-chunk summary so findings that span windows are not lost.
- Stop early with a visible `too_many_chunks` / `needs_human` outcome instead of consuming the whole run deadline.
- Move expensive PRs to a separate queue/worker class.

**Warning signs:**
- Chunk count per file > 20; run duration near the deadline.
- A single PR holding a worker for the full timeout.
- `chunk_error` / `too_large` pending on renames or minified files.
- Cost per PR dominated by one file.
- Chunk failure tail grows with file size.

**Phase to address:** Phase 2 (large-file/chunk repair).

---

### Pitfall 6: Capacity contention inside chunk/text loops becomes a fake provider failure

**What goes wrong:**
The main pass propagates `ProfileCapacityError` and the job snoozes (`internal/review/run.go:1352-1359`, `369-388`). The chunk and text loops call the same `runNativeReview`, but their error handling treats any error as a provider failure: `finishChunk` increments `failures`, sets reason `provider`, and marks the file not reviewed (`internal/review/chunked.go:475-499`; `internal/review/textroute.go:227-246`). At >200 PRs/day, another review holding the profile slot makes a chunk fail; the run ends `coverage_incomplete` with reason `provider` and no retry.

The text route also passes `cfg.Profile.ID` even when `reviewer` is a fallback profile (`internal/review/run.go:1592`), so it can acquire the wrong profile's slot (capacity accounting) while calling the fallback provider.

**Why it happens:**
Capacity was designed as a job-level concern; the inner loops were written before multi-tenant concurrency mattered. Error classification is centralized for OCR errors but not for slot acquisition. The fallback + text-route combination is a rare path that tests miss.

**How to avoid:**
- Propagate capacity errors out of chunk/text loops as a typed error and snooze/requeue the whole run.
- Or hold the profile slot for the entire repair phase.
- Classify `capacity` separately in coverage reasons so it is never counted as a provider failure.
- Pass the active profile ID and scope consistently after a fallback.
- Add a concurrency fault test: two runs, one profile slot, one chunked file.

**Warning signs:**
- Chunk/text `provider` failures correlate with queue concurrency.
- Slot-wait logs appear next to chunk failures.
- `capacity` codes are absent while chunk failures spike.
- Fallback runs show text-route anomalies.
- File reason says `provider` but logs say "sin slots libres".

**Phase to address:** Phase 4 (queue/capacity), with the coverage-repair test in Phase 2.

---

### Pitfall 7: Queue starvation and head-of-line blocking at 200 PRs/day

**What goes wrong:**
One review queue with the default 2 workers runs jobs up to 45 minutes; River's job timeout is 50 minutes (`internal/jobs/review.go:208-225`; `internal/config/config.go:84-87`). Objections share the same `review` queue (`internal/jobs/jobs.go:161-167`). The `control` queue has 4 workers shared by sync, reconcile and trigger jobs (`internal/jobs/jobs.go:500-507`). Publish has 2 workers. Long or chunked PRs occupy workers, and FIFO/no fairness lets one repo or one huge PR block others.

Capacity waits are bounded (12 × up to 5 minutes) and then become a terminal `capacity` failure. Two workers at the 45-minute worst case cap out at roughly 64 reviews/day. 200/day needs an average ≤ 14.4 minutes with zero headroom, before retries, fallback, chunking, objections and deploys. Sizing by the mean hides the p95 that actually determines throughput.

**Why it happens:**
The system was built for a single worker and small volume; concurrency and queues were added per job kind, not per cost class. Teams load-test average PRs with no provider failures, then hit head-of-line blocking in production.

**How to avoid:**
- Separate queues/worker pools by cost class: small/standard/large, objections, publish, control. Reserve workers for triggers/control.
- Add per-repo fairness or aging; do not let one repository or PR monopolize the queue.
- Size concurrency from p95 × (1 + retry rate) × (1 + chunk multiplier), not the mean.
- Add queue-age SLOs and alert on them.
- Make long runs resumable/preemptible; capacity backpressure should wait without consuming a terminal attempt budget.
- Run a 200/day soak with failure injection, not just a synthetic throughput demo.

**Warning signs:**
- p95 queue age > 10 minutes; workers ~100% busy.
- Review duration p95 > 30 minutes.
- `capacity` failures cluster at peak times.
- Objection latency rises when PR volume rises.
- Control queue backlog delays triggers; one repo dominates runs.

**Phase to address:** Phase 4 (queue, capacity & recovery).

---

### Pitfall 8: Duplicate publications from non-idempotent creates and local-record gaps

**What goes wrong:**
`StartCheck` POSTs a check run and then stores its ID (`internal/publish/checks.go:86-108`). A crash or database failure between the two means the retry sees no artifact and creates a second check run. GitHub has no idempotency key for check runs and does not enforce `external_id` uniqueness; updates require the numeric ID. The code's own comment acknowledges the create/PATCH split.

Comment idempotency relies on body markers (`internal/publish/comments.go:114-145`, `internal/publish/summary.go:82-145`). A user-supplied review containing the inline marker can make the bot skip its own review (silent loss), and a summary marker in a user comment can collide. Publish requests do not honor `Retry-After`; 403 secondary limits are retried like transient errors (`internal/publish/publish.go:631-686`). Two publish workers violate GitHub's guidance to serialize mutative requests and pause at least one second between them. GitHub caps content-generating requests at 80/minute and 500/hour.

**Why it happens:**
The publish layer is a multi-step projection with a step cursor, but the first external create is the one step that cannot be undone. Teams test retries after a successful create, not a crash between the create and the local commit. Marker deduplication is convenient but trusts content the user can write.

**How to avoid:**
- Reconcile before create: list check runs for the commit/name and match `external_id` before POST.
- Persist an intent row with a unique constraint before the external create.
- Use an unforgeable marker (HMAC/run secret) or prefer server-side artifact IDs over body markers.
- Honor `Retry-After` on 429 and treat 403 secondary limits as rate limits, not validation failures.
- Serialize mutative calls globally per installation with a token bucket or ≥1-second spacing.
- Cap publish attempts and surface a dead-letter state/alert after N. Do not let the reconciler re-enqueue forever without a terminal alert.
- Test crash points between every publish step.

**Warning signs:**
- More than one check run with the same name/head.
- Duplicate summaries or marker collisions.
- 403/429 bursts; publish jobs continuously re-enqueued.
- Check run count per commit rising.
- Inline findings missing while a summary exists.
- Publish attempts exhaust and then start again.

**Phase to address:** Phase 5 (publication idempotency & GitHub limits).

---

### Pitfall 9: Silent partial results and coverage theater

**What goes wrong:**
`reviewTextFiles` treats any changed, non-excluded file absent from the OCR manifest as a text file, relabels it as `.go`, and can mark it `reviewed` or `reviewed_by_parts` (`internal/review/textroute.go:39-60`, `105-270`). If OCR skipped a group at its token guard (its docs describe a non-fatal warning, not necessarily a per-file `Excluded/too_large` entry) or omitted a file due to an engine bug, the file is "covered" by a weaker synthetic review instead of being retried or chunked.

`nativeCoverageFiles` keeps the first status per path; completed/reused win over failed (`internal/review/chunked.go:155-199`). If OCR reports the same path in more than one terminal group, a later failure is hidden. `reviewed_by_parts` counts as covered (`fileCovered`). The QA summary has no per-file coverage, pending-file, budget-exhausted, or retry metrics (`internal/store/qa.go:25-51`), so success rate can rise while coverage and quality fall. SSE drops events for slow consumers (documented in `.planning/codebase/CONCERNS.md`), so the panel can be stale.

**Why it happens:**
Absence of a failure is treated as evidence of success. A catch-all text route is cheaper than diagnosing why the engine omitted a file. Coverage is measured at run level because that is what the schema already had, and teams optimize the metric they can see.

**How to avoid:**
- Build the repair set from explicit inventory reasons, not absence. Only `unsupported_ext` should enter the text route.
- `not_reported`, `not_completed`, token-guard skips, and provider failures must become pending and go through the same repair path as `too_large`.
- Aggregate duplicate statuses with worst-case precedence (failed > completed) and log duplicates.
- Keep a per-file evidence ledger: status, method, chunks, reason, attempt, profile.
- Add additive QA summary fields: coverage ratio, pending files, pending reasons, budget-exhausted count, retry count, queue age, publish age.
- Alert on any pending required file; make the dashboard resync from the database when SSE drops.

**Warning signs:**
- Succeeded rate rises while finding rate or coverage counters fall.
- Text-route share is high for source files.
- Pending reasons include `not_reported` or `not_completed`.
- `reviewed_by_parts` share rises without a quality sample.
- Dashboard lacks per-file pending/coverage fields.
- Panel state diverges from the database after bursts.

**Phase to address:** Phase 1 (coverage truth), extended in Phase 6 (observability).

---

## Moderate Pitfalls

### Pitfall 10: Lease renewal proves liveness, not progress

**What goes wrong:**
The heartbeat is a liveness signal; it says nothing about whether the pipeline is advancing. Under CPU/GC/DB pressure, a live worker can miss the 3-minute lease window; another worker recovers the run while the original is still executing. Both can spend model tokens; only the lease owner can write, but the duplicate work is real. Recovery reuses completed units, not a partially completed main pass, and after 3 recoveries the run becomes a sticky failure.

**Why it happens:**
Leases are implemented correctly for crash recovery, but "worker alive" and "run making progress" are conflated. Recovery is rare in tests and common during deploys or overload.

**How to avoid:**
- Checkpoint progress (current unit/phase) with the heartbeat, and recover based on progress rather than count alone.
- Make recovery wait for confirmed process death/epoch change, not just a missed beat, when possible.
- Increase the recovery budget or base it on progress/time; drain deploys.
- Alert on overlapping attempts for the same run.

**Warning signs:**
- `recovery_count > 0` clusters during deploys or load.
- Two attempts with overlapping time windows.
- Duplicate provider spend for one run.
- Runs fail with `interrupted` after 3 recoveries.
- Orphaned `run-*` workspaces accumulate.

**Phase to address:** Phase 4 (queue, capacity & recovery).

---

### Pitfall 11: Provider fallback is a cascade, not a circuit breaker

**What goes wrong:**
Fallback candidates are chosen from policy and health status, but health is checked every 6 hours (`internal/config/config.go:38-39`). A provider can be down between checks, so every run tries the same broken fallback chain. Each candidate gets a full pass. During an outage, fallback increases load on both the primary and the fallback, and terminal errors can be misclassified by prose regexes (`internal/review/attempts.go:102-131`).

**Why it happens:**
Health status is treated as a quota signal rather than a real-time circuit state. Fallback is a list, not a breaker. Error classification depends on provider wording and locale.

**How to avoid:**
- Add a per-provider circuit breaker driven by actual failures, shared across workers.
- Probe before cascading, or require fresh health for fallback eligibility.
- Cap fallback attempts per run by time/budget and stop the cascade on the same error signature.
- Move classification to structured provider errors where available; keep regex only as a fallback.

**Warning signs:**
- Same error across all profiles in one run.
- Fallback attempts spike during an outage.
- Cost rises with no success.
- Health status says OK while calls fail.

**Phase to address:** Phase 3 (budget & retry semantics), with Phase 5 for provider-facing limits.

---

### Pitfall 12: Publish dead-letter becomes an infinite re-enqueue loop

**What goes wrong:**
A publish job has `MaxAttempts: 5`, then River discards it. If `publish_pending` remains set, the reconciler enqueues a new publish job, which burns five more attempts (`internal/jobs/jobs.go:113-141`; `internal/publish/durability.go:188-208`). A permanent validation error, an oversized comment body, or a marker collision can therefore spin publish forever, consuming queue capacity and hiding the real failure.

**Why it happens:**
"Pending publication" is treated as always retryable. There is no terminal dead-letter state or alert after a bounded number of publish cycles.

**How to avoid:**
- Track publish cycles per run and move to a terminal `publish_failed`/dead-letter state after a cap.
- Alert and surface it in the panel; keep the check run in a visible failed state.
- Make the reconciler distinguish transient from permanent delivery failures.
- Bound comment/summary body size before posting.

**Warning signs:**
- The same run appears in publish jobs repeatedly.
- Publish attempts exhaust and restart.
- Check run remains `in_progress` for hours.
- GitHub returns 422/400 consistently for one run.

**Phase to address:** Phase 5 (publication idempotency & GitHub limits).

---

### Pitfall 13: GitHub inline anchoring degrades on very large PRs

**What goes wrong:**
Inline comments are anchored using `GET /pulls/{n}/files`, which GitHub caps at 3,000 files. Beyond that, added-line maps are incomplete; findings on later files silently fall back to the summary or are skipped. A single invalid anchor can also reject the whole review (`errInlineRejected`), moving all findings to the summary.

**Why it happens:**
The anchoring logic assumes the files endpoint is complete. Large PRs are exactly where coverage and findings volume are highest.

**How to avoid:**
- Detect the 3,000-file cap and degrade explicitly (summary-only, with a visible note).
- Post comments in smaller batches or use review comments per file when the list is truncated.
- Validate anchors before posting; a rejected review should not lose findings.

**Warning signs:**
- Large PRs have fewer inline comments than findings.
- `errInlineRejected` appears for large PRs.
- Summary lists many findings that could have been inline.

**Phase to address:** Phase 5 (publication idempotency & GitHub limits).

---

### Pitfall 14: Schema and frontend contract drift during the milestone

**What goes wrong:**
The frontend hand-maintains every DTO (`web/src/api.ts` per `CONCERNS.md`). Adding coverage fields to the `coverage` JSON or QA summary can silently produce `undefined` in the UI. Changing `coverage` shape or job args is also unsafe for old runs and in-flight jobs during a rolling deploy. River's `SkipUnknownJobCheck` means an old worker can receive a new job kind and leave it unprocessed.

**Why it happens:**
The milestone is "stabilization", so teams add fields incrementally without a versioned contract or job-versioning plan.

**How to avoid:**
- Additive-only JSON fields with `omitempty`; never rename/remove existing coverage keys.
- Add contract tests for required keys, or generate TS from Go structs.
- Keep old job kinds registered during the rollout; use new kinds/args for new semantics and drain in-flight jobs.
- Backfill or default new columns; do not mark legacy runs as failed because a new field is absent.
- Test the migration on a copy with old runs and queued/running jobs.

**Warning signs:**
- UI shows `undefined` for new coverage fields.
- Old runs display as pending/failed after deploy.
- Jobs stuck in `available` with unknown kinds.
- Migration passes on an empty database but fails on production-like data.

**Phase to address:** Phase 6 (observability, load & rollout), with schema work in Phase 1.

---

### Pitfall 15: Testing with happy-path fakes hides the failure modes that matter

**What goes wrong:**
The OCR fakes usually report complete coverage and usage. Real-binary contract tests skip when the binary is absent (`internal/review/ocr_verify_contract_test.go`, `internal/review/tokenbank_test.go`), and shell-based fakes skip on Windows. A green suite can therefore miss: 429/timeout mid-stream, truncated JSONL, a manifest with a failed group, unknown usage, a crash between publish steps, duplicate webhook delivery, and capacity contention.

**Why it happens:**
Fakes encode the happy path; fault injection is expensive. Coverage measurement is absent, so untested branches in the 1,000-line `execute` function are invisible.

**How to avoid:**
- Add a fault-injection harness: provider 429, timeout before/after partial output, malformed JSONL, missing manifest, missing usage, GitHub 403/429/422, crash between publish steps, duplicate webhook, two runs competing for one slot.
- Make real-binary contract tests a required step in the worker image before merge.
- Add `-coverprofile` and review coverage of `internal/review` and `internal/publish`; the project deliberately has no CI test jobs, so keep the gate local but explicit.
- Load-test with p95 PRs, retries and chunking, not just averages.

**Warning signs:**
- Tests never assert a retry after a partial failure.
- No test kills a worker mid-run.
- No test corrupts `publish_state`.
- Coverage of `execute` is unknown.
- The Linux container suite is optional.

**Phase to address:** Phase 6 (observability, load & rollout verification).

---

### Pitfall 16: Per-chunk logs, events, and coverage rows grow without retention

**What goes wrong:**
Every chunk logs start/finish and emits events. Per-file coverage and plan units are stored in `review_runs.coverage`; run logs are pruned after 30 days, but `review_runs`, `review_attempts`, `review_units`, and findings have no retention policy (`CONCERNS.md`). At 200 PRs/day with dozens of chunks, the write volume and database size grow quickly. The unpaginated `GET /api/prs` and the per-request visibility query already stress the dashboard.

**Why it happens:**
Chunking was added for quality, not for volume. Retention was deferred because the installation was small.

**How to avoid:**
- Batch or sample chunk logs; do not emit one event per chunk when the panel only needs phase-level updates.
- Cap per-file coverage payloads on list endpoints; paginate detail.
- Add retention/archival for runs, attempts, units, events and sessions.
- Pre-aggregate dashboard metrics instead of scanning large tables.

**Warning signs:**
- DB growth outpaces PR volume.
- Dashboard latency rises with history.
- Run-log writes become the bottleneck during chunked PRs.
- Event stream drops under bursts.

**Phase to address:** Phase 4 (capacity) and Phase 6 (observability).

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Add coverage flags to the existing coverage JSON without a versioned contract | No migration; fast UI | Hand-maintained `web/src/api.ts` silently shows `undefined`; old runs ambiguous | Only additive fields with tests; never renames/removals |
| Treat absence from the OCR manifest as "text file" | One catch-all repair route | Hides engine omissions and group-token skips behind weaker synthetic reviews | Never as a coverage signal; only when the engine explicitly says `unsupported_ext` |
| Count `reviewed_by_parts` as equivalent to `reviewed` | Simple coverage counter | Cross-chunk findings and quality loss are invisible; success rate overstates coverage | Only with a visible method badge and a quality sample for critical files |
| Use run status as the coverage metric | No new schema | A succeeded run can have pending or weak coverage; dashboard cannot detect it | Never for the milestone's success criterion |
| Rely on snooze for capacity backpressure | No failed runs while busy | Snooze does not consume attempts and can repeat; terminal capacity failures still occur after the cap | Only with a deadline, a per-run cap, and queue-age alerts |
| Full-pass fallback instead of unit-level retry | Simple to implement | 2-4× cost/time during provider incidents; amplifies the outage | Only for small PRs or with a hard fallback budget |
| One review queue for all work | Simple operations | Head-of-line blocking; objections and huge PRs starve reviews | Below roughly 50 PRs/day; not at 200/day |
| Store the check-run ID after the create call | Minimal code | Duplicate check runs on a crash/DB failure; GitHub has no idempotency key | Never at scale; reconcile before create |
| Use body markers for comment idempotency | No extra schema | User-controlled markers can suppress or collide with bot output | Only with an unforgeable token in the marker |
| Keep per-chunk logs/events unbatched | Rich debugging | Write amplification and SSE drops at volume | During development only |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| GitHub check runs | Assume `external_id` or name is a uniqueness key | Store the numeric ID; list check runs for the commit/name and match `external_id` before creating; reconcile after a crash |
| GitHub secondary limits | Treat 403 as a permanent validation error, or retry immediately | Distinguish 403 rate limits from 400/422 validation; honor `Retry-After`; back off exponentially; stop after a cap |
| GitHub content creation | Post comments/checks concurrently from multiple workers | Serialize mutative requests per installation, ≥1 second apart; respect 80/min and 500/hour |
| GitHub webhooks | Assume one delivery per event and ordered delivery | Deduplicate by `X-GitHub-Delivery` or by comparison identity; treat redelivery as at-least-once; no ordering guarantee |
| GitHub PR files | Assume `/pulls/{n}/files` returns every file | It is capped at 3,000 files; detect truncation and degrade inline anchoring explicitly |
| River unique jobs | Assume uniqueness means exactly-once execution | Uniqueness is insertion-only and best-effort; execution is at-least-once. Keep the database state machine as the authority |
| River snooze | Assume snooze consumes an attempt | Snooze does not count as an error and can repeat; bound it with a deadline/counter |
| OCR `too_large` | Treat only `Excluded/too_large` as repairable | Also treat group-token skips, `not_reported`, `not_completed`, and provider failures as repair candidates; derive from inventory pending reasons |
| OCR token guards | Assume the main pass reports every skipped file | A group at 80% of `max_tokens` is skipped with a warning; it may have no per-file coverage entry. Do not let it fall into the text route |
| Provider 429 | Retry immediately or ignore `retry-after` | Honor `retry-after`; a spend-cap 429 has no retry-after and retrying is futile; circuit-break |
| Git shallow clone | Assume merge-base discovery always succeeds | Fall back to a full review on ancestry/merge-base failure; never review a narrower range you cannot prove |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Sizing workers by average PR duration | Queue age spikes at peak; p95 waits > 10 min | Size from p95 × retry multiplier × chunk multiplier | Around 100-150 PRs/day with 2 workers and 45m worst case |
| One queue for all review work | Objections and huge PRs block normal reviews | Separate queues by cost class; reserve control workers | When a single large PR occupies a worker for 45m |
| Full-pass fallback during provider incidents | Cost doubles/triples; outage worsens; throughput collapses | Circuit breaker; per-attempt time caps; fallback budget | Any provider 5xx/429 window longer than a few minutes |
| Architecture analysis re-reviews the whole range | Token cost doubles; coverage budget shrinks | Separate budget; opt-in per team; preemptible | Whenever analysis is enabled at volume |
| Unbounded chunking of generated files | Dozens of calls per file; deadline hit mid-file | Preflight caps; default exclusions; separate expensive queue | A single 5-10 MB generated/lock file |
| Sequential chunk loop | One PR holds a worker for hours | Parallelize within a bounded pool or move to a separate worker class | Large PRs with many chunks |
| Per-chunk logs and SSE events | DB write and event-bus pressure; slow clients drop events | Batch logs; phase-level events; resync on drop | 200 PRs/day with 20+ chunks per PR |
| No installation-token cache | Extra token requests and latency per operation | Cache per installation until expiry | 200 PRs/day × multiple operations; mostly fine, but adds latency and rate-limit pressure |
| Unpaginated `/api/prs` and visibility scans | Dashboard slow at 200/day | Keyset pagination; scoped visibility check; pre-aggregate counts | Hundreds of open PRs and findings |
| Unbounded history tables | Backup size and query latency grow indefinitely | Retention/archival; partition runs/logs by month | Long-lived installation, 200/day |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Trusting a body marker as an idempotency key | A user review/comment can suppress bot inline findings or collide with the summary marker | Use an HMAC/run secret in the marker; verify the author is the App; prefer server-side artifact IDs |
| Retrying with the full worker environment | Child OCR processes inherit `QA_DATABASE_URL`, `QA_WORKER_KEY`, and DB credentials; more retries means more exposure | Forward only `PATH`, locale, and explicit provider variables; strip all `QA_*`/`POSTGRES_*` in `reviewEnv` and `childEnv` |
| Killed workers leave clone tokens on disk | Orphaned `run-*` workspaces contain valid read-only installation tokens; retries/recoveries multiply orphans | Sweep workspaces at startup; remove the remote on every exit; use `0700`; prefer per-command auth headers |
| Giant PR as a resource-exhaustion vector | Chunk explosion consumes CPU, tokens, disk, and queue capacity | Cap chunks/bytes per PR; rate-limit or quarantine oversized contributions; separate queue |
| Logging provider error bodies and secrets | Retry logs can leak keys or private code | Keep the existing redaction; never log raw provider payloads; test redaction with secrets |
| Using user-controlled run IDs in markers | Predictable markers make suppression/collision easier | Use an unguessable per-run token in addition to the ID |
| Widening exclusions to make coverage look green | Files with secrets or private consumer names could be published or silently skipped | Keep the irrecoverable taxonomy explicit and audited; never let a coverage goal weaken exclusion rules |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Green dashboard while files are pending | QA trusts a review that never covered the PR | Show coverage ratio and pending files/reasons per run and per PR |
| `succeeded` hides `reviewed_by_parts` | Users assume equivalent depth | Show method and chunk count; badge partial reviews; sample quality on critical files |
| Generic "no pudo concluir" message | Operator cannot tell provider, budget, capacity, or coverage | Show error code, phase, pending count, and the next action |
| Queue age not visible | Slow vs stuck is indistinguishable | Show oldest queued age and p95 per queue |
| No per-repo fairness view | One repo can silently dominate the queue | Show runs/queue age per repository; alert on skew |
| Manual retry is hidden | Operational failures linger | Surface a one-click re-review for retryable terminal failures |
| Check run remains `in_progress` | Merge gate is blocked with no signal | Alert on publish age; close the check with an explicit failed state after the dead-letter cap |
| Token spend without budget-exhaustion count | Cost dashboards miss the coverage failure | Show budget-exhausted runs and pending-by-reason alongside token totals |

## "Looks Done But Isn't" Checklist

- [ ] **Coverage:** A run reports `succeeded` only when every required changed file has terminal evidence. Verify with a per-file ledger, not the run status.
- [ ] **Repair path:** `too_large`, group-token skips, `not_reported`, `not_completed` and provider failures all reach the same retry/chunk repair. Verify with a manifest that omits a file and a manifest that reports a failed group.
- [ ] **Text route:** Only explicit `unsupported_ext` files enter the text route. Verify that an unreported Go file becomes pending, not "reviewed as text".
- [ ] **Unknown usage:** A provider failure without a usage summary does not stop all further coverage. Verify a retry happens with a bounded cap.
- [ ] **Budget order:** Disabling analysis and verification cannot reduce required coverage. Verify chunking still completes under the same budget.
- [ ] **Chunk bounds:** A generated 10 MB file is capped and marked `too_many_chunks`/`needs_human` before the run deadline. Verify chunk count and wall time.
- [ ] **Capacity:** A chunk failing because the profile slot is busy is retried/snoozed, not recorded as a provider coverage gap. Verify with two concurrent runs and one slot.
- [ ] **Retries:** A `failed`/`inconclusive` run from an operational error gets an automatic second run. Verify after a simulated outage, not just a manual retry.
- [ ] **Publication:** A crash between the GitHub create and the local artifact write does not create a duplicate check run or comment. Verify every crash point.
- [ ] **Rate limits:** A 403 secondary limit and a 429 are honored with `Retry-After`, and no duplicate comments are posted. Verify with a fake GitHub that returns both.
- [ ] **Queue:** The 200/day soak includes p95 PRs, retries, chunking and objections; queue age stays within SLO. Verify with the real worker image.
- [ ] **Dashboard:** Coverage, pending, budget-exhausted and retry metrics are visible; a dropped SSE event resyncs from the database. Verify with a throttled browser and a burst.
- [ ] **Rollout:** Old runs and in-flight jobs survive the deploy; new fields are additive; the UI shows no `undefined`. Verify on a production-like copy.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Sticky failed/inconclusive run | LOW | Re-drive the same comparison with a new run; confirm publication is idempotent; record the cause |
| Duplicate check run | LOW-MEDIUM | List check runs for the head/name, close the duplicate, keep the canonical ID in the artifact table |
| Duplicate comments | MEDIUM | Identify by marker/author, delete duplicates, and fix the marker/unforgeable key before re-enabling |
| Budget exhausted mid-PR | LOW | Raise the budget or split the PR; re-run only the pending units; keep the reason visible |
| Chunk explosion | MEDIUM | Cancel the run, add generated/lock exclusions, cap chunks, re-run; check disk and token spend |
| Queue starvation | MEDIUM-HIGH | Add workers/queues, rebalance cost classes, drain the backlog, add fairness/aging |
| Capacity contention misclassified | LOW | Re-queue the run; fix error propagation; add a concurrency fault test |
| Lost worker/lease overlap | LOW-MEDIUM | Let the lease expire, recover the run, verify no duplicate publication; inspect orphaned workspaces |
| Provider outage | MEDIUM | Open the circuit breaker, stop fallback cascades, wait for recovery, re-drive terminal operational failures |
| Publish dead-letter loop | MEDIUM | Set a terminal publish state, alert, fix the permanent error, re-publish once |
| Orphaned clone token | HIGH | Sweep and remove the workspace, rotate the installation token if exposure is possible, audit the host |
| Schema/frontend drift | MEDIUM | Additive migration, contract test, regenerate/hand-fix the client, redeploy |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| 1. Sticky terminal failure | Phase 1 (policy), Phase 3 (re-drive) | Simulate a provider outage; failed/inconclusive runs get a bounded automatic second run; manual retry still works |
| 2. Retry amplification | Phase 3 | Fault injection across layers; attempts per run, fallback count, provider calls and cost stay within a global budget |
| 3. Unknown usage = zero | Phase 3 | A failed attempt without usage still allows a bounded retry; recorded spend never resets on resume failure |
| 4. Budget hierarchy | Phase 3 (Phase 2 fairness) | Disable analysis/verification; required coverage remains complete under the same budget; per-file allowance is fair |
| 5. Chunk explosion | Phase 2 | 10 MB generated file hits the cap with a visible `too_many_chunks`; no run exceeds the deadline because of one file |
| 6. Capacity inside chunk loop | Phase 4 | Two runs/one slot: the chunked run snoozes/retries, not `coverage_incomplete: provider` |
| 7. Queue starvation | Phase 4 | 200/day soak with p95 PRs, retries, chunking and objections; queue age stays within SLO |
| 8. Duplicate publications | Phase 5 | Crash between GitHub create and local write; exactly one check run/comment; 403/429 with `Retry-After` does not duplicate |
| 9. Silent partial results | Phase 1 (Phase 6 metrics) | Omitted/failed-group fixtures become pending and are repaired; dashboard shows coverage ratio and pending reasons |
| 10. Lease liveness vs progress | Phase 4 | Kill/overload a worker; no duplicate overlapping execution; recovery resumes from the last checkpoint |
| 11. Fallback cascade | Phase 3 | Provider down: circuit opens, fallback stops after the cap, no repeated full passes |
| 12. Publish dead-letter loop | Phase 5 | Permanent 422/403 moves to a terminal publish state with an alert; no infinite re-enqueue |
| 13. Large-PR inline anchoring | Phase 5 | >3,000-file PR degrades to summary-only with a visible note; no lost findings |
| 14. Schema/frontend drift | Phase 6 | Deploy with old runs and in-flight jobs; UI has no `undefined`; old runs keep their status |
| 15. Happy-path fakes | Phase 6 | Fault-injection suite and real-binary contract tests pass in the worker image |
| 16. Log/DB growth | Phase 4, Phase 6 | Long soak keeps DB growth and dashboard latency within budget; retention jobs run |

## Sources

- **Codebase (HIGH confidence, verified in this repository):**
  - `internal/review/run.go` — attempt loop, budget gates, chunk/text routing, classification.
  - `internal/review/chunked.go` — chunk allowance, too-large loop, capacity swallowing, status settlement.
  - `internal/review/textroute.go` — text-route candidate selection, synthetic relabel, profile ID.
  - `internal/review/inventory.go`, `internal/review/plan.go` — inventory truth, pending reasons, plan gate.
  - `internal/review/resume.go` — unit scope, usageKnown/spent accounting.
  - `internal/review/trigger.go` — deduplication guard, reconciliation, enqueue.
  - `internal/review/watchdog.go`, `internal/store/review.go` — lease TTL, recoveries, claim/requeue.
  - `internal/jobs/jobs.go`, `internal/jobs/review.go` — queue configs, uniqueness, attempts, timeouts, snooze.
  - `internal/publish/checks.go`, `internal/publish/comments.go`, `internal/publish/summary.go`, `internal/publish/durability.go`, `internal/publish/publish.go` — publication idempotency, markers, step cursor, HTTP handling.
  - `internal/store/qa.go` — QA summary fields (no per-file coverage metrics).
  - `.planning/codebase/CONCERNS.md` — known failure modes, scaling limits, retention gaps.
- **River (HIGH confidence, official docs):**
  - Job retries: https://riverqueue.com/docs/job-retries
  - Unique jobs: https://riverqueue.com/docs/unique-jobs
  - Snoozing jobs: https://riverqueue.com/docs/snoozing-jobs
  - Multiple queues: https://riverqueue.com/docs/multiple-queues
- **GitHub (HIGH confidence, official docs):**
  - REST rate limits, including secondary limits and content creation: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
  - REST best practices, including serial mutative requests and `Retry-After`: https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api
  - Webhook best practices, including redelivery and `X-GitHub-Delivery`: https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks
  - Check runs API, create/update semantics and annotation paging: https://docs.github.com/en/rest/checks/runs
- **OCR (HIGH confidence, vendor docs via Context7):**
  - Review rules and `too_large` filter: https://github.com/alibaba/open-code-review/blob/main/pages/src/content/docs/en/review-rules.md
  - FAQ: exclusion reasons and token threshold warnings: https://github.com/alibaba/open-code-review/blob/main/pages/src/content/docs/en/faq.md
  - Architecture: token budget guards: https://github.com/alibaba/open-code-review/blob/main/pages/src/content/docs/en/architecture.md
- **Distributed-systems guidance (HIGH confidence):**
  - AWS Builders' Library, timeouts/retries/backoff with jitter: https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter
  - Stripe idempotent requests: https://docs.stripe.com/api/idempotent_requests
  - Anthropic API rate limits (429, `retry-after`, spend caps): https://platform.claude.com/docs/en/api/rate-limits

---

*Pitfalls research for: automated PR review with guaranteed coverage at >200 PRs/day*
*Researched: 2026-12-02*
