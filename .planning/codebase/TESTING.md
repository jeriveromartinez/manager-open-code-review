# Testing Patterns

**Analysis Date:** 2026-12-03

## Test Framework

**Go runner:**
- Standard library `testing` (`go 1.27.3` in `go.mod`). No testify, gomock, mockery, or assertion library is used.
- Database-backed tests use `github.com/testcontainers/testcontainers-go` 0.45.0 and `modules/postgres`, pinned to image `postgres:17` in `internal/testutil/pg.go`.
- Queue tests exercise a real River client against PostgreSQL (`internal/jobs/schedule_integration_test.go`, `internal/jobs/jobs_test.go`).

**Frontend runner:**
- Vitest `^5.1.1` with `environment: 'jsdom'` and `globals: true` in `web/vite.config.ts`.
- `@vue/test-utils` `^2.6.0` for mounting; `pinia` and `vue-router` are used directly in tests.
- No coverage package is installed; `@vitest/coverage-v8` only appears as an optional peer in `web/package-lock.json`.

**Run Commands:**
```bash
make test                                      # go test ./... then npm --prefix web ci && npm --prefix web run test -- --run
go test ./...                                  # Go suite
go test -p 1 ./...                             # serialise packages that start testcontainers
go test -race ./...                            # optional race check; not part of make test
go vet ./...                                   # not scripted, but used in this repository's workflow
go test ./internal/review -run '^TestE2EFlow$' -count=1 -v   # isolated E2E flow
npm --prefix web run test -- --run             # Vitest single run
npm --prefix web run test                      # Vitest watch mode
npm --prefix web run build                     # vue-tsc --noEmit && vite build (typecheck)
```

`Makefile` defines `test` as `go test ./...` followed by `npm --prefix web ci` and `npm --prefix web run test -- --run`. There is no CI pipeline: `.github/` contains only `pull_request_template.md`, and `docs/e2e.md` states the suite runs locally, never in GitHub Actions.

## Test File Organization

**Go location:**
- Co-located with the implementation: `internal/store/prs.go` → `internal/store/prs_test.go`, `internal/auth/auth.go` → `internal/auth/auth_test.go`.
- 156 Go test files across `cmd/` and `internal/`.
- External test packages are the default: `package store_test`, `package api_test`, `package github_test`, `package jobs_test`, `package publish_test`.
- Same-package tests are used when unexported helpers are under test, and those files are suffixed `_internal_test.go`: `internal/monitor/backoff_internal_test.go`, `internal/publish/differential_internal_test.go`, `internal/github/review_request_internal_test.go`.
- `internal/review` is the exception: its 45 test files use `package review` directly to exercise the pipeline's unexported steps (`internal/review/run_test.go`, `internal/review/e2e_test.go`).

**Frontend location:**
- Co-located `*.test.ts` beside each module, component, store, composable, or view: `web/src/api.test.ts`, `web/src/components/PrCard.test.ts`, `web/src/stores/prs.test.ts`, `web/src/views/DashboardView.test.ts`.
- 31 frontend test files (9 at `web/src/` root, 8 components, 2 composables, 3 stores, 9 views).

**Naming:**
- Go: `Test<Subject><Behaviour>` with no underscores; suite files named after the behavior they cover (`webhook_gate_test.go`, `review_timeout_test.go`, `human_verdict_test.go`, `schedule_integration_test.go`).
- Frontend: `describe` names the unit (`'PrCard'`, `'useLiveRefresh'`, `'api team mutations'`); `it` names the observable behavior in a full sentence.

## Test Structure

**Go table-driven pattern:**
```go
tests := []struct {
	name     string
	runs     []*gh.CheckRun
	statuses []*gh.RepoStatus
	want     store.PRValidations
}{
	{name: "all green", ...},
}

for _, tt := range tests {
	t.Run(tt.name, func(t *testing.T) {
		...
	})
}
```
From `internal/github/checks_test.go`; the same `tests` + `t.Run(tt.name, ...)` shape appears throughout `internal/config/config_test.go`, `internal/crypto/box_test.go`, and `internal/api/agents_test.go`. 168 `t.Run` calls exist in the Go suite.

**Go fixture pattern:**
```go
type apiFixture struct {
	t      *testing.T
	ctx    context.Context
	st     *store.Store
	router http.Handler
	seq    int64
}

func newAPIFixture(t *testing.T) *apiFixture {
	t.Helper()
	st := testutil.NewStore(t)
	...
}
```
From `internal/api/api_test.go`. Parallel fixtures exist in `internal/store/prs_test.go` (`fixture`) and `internal/review/run_test.go` (`runTestFixture`). Fixtures expose seeding helpers such as `nextID`, `installation`, `repo`, `team`, `user`, `openPR`.

**Assertions:**
- Standard `t.Fatalf` for preconditions and `t.Errorf` for independent checks, with `got`/`want` wording: `t.Errorf("status = %d, want %d", rec.Code, http.StatusOK)` in `internal/web/embed_test.go`.
- Errors are inspected with `errors.Is` / `errors.As`, not string matching (26 `errors.Is` uses in test files).
- Small package-local assertion helpers keep HTTP tests terse: `assertStatus` and `assertKeys` in `internal/api/api_test.go`, `assertEvents` in `internal/api/notify_test.go`, `assertRunTerminal` in `internal/review/run_test.go`.
- There are no snapshot tests (`toMatchSnapshot` is unused).

**Setup and teardown:**
- `t.Cleanup` owns servers, containers, stores, and river clients: `t.Cleanup(p.srv.Close)` in `internal/testutil/fakeprovider.go`; `t.Cleanup` stops the River client and drops the database in `internal/testutil/pg.go`.
- Helpers call `t.Helper()` (234 occurrences) so failures point at the caller.

**Frontend structure:**
```ts
describe('PrCard', () => {
  it('enlaza el título con el detalle interno del PR y mantiene el enlace externo', () => {
    const wrapper = mountCard(base)

    expect(wrapper.get('a.pr-card__link').attributes('href')).toBe('/prs/1')
    expect(wrapper.text()).toContain('9/9 validaciones correctas')
  })
})
```
From `web/src/components/PrCard.test.ts`. View tests mount the real view with a memory router and either a real Pinia instance or a mocked API module (`web/src/views/DashboardView.test.ts`).

## Mocking

**Go framework:** hand-written fakes plus real infrastructure.

**Patterns:**
- Record collaborators behind a mutex, then expose immutable snapshots:
  ```go
  type recordingJobs struct {
  	mu  sync.Mutex
  	ids []int64
  	err error
  }

  func (j *recordingJobs) EnqueueSync(_ context.Context, id int64) error {
  	j.mu.Lock()
  	defer j.mu.Unlock()
  	if j.err != nil {
  		return j.err
  	}
  	j.ids = append(j.ids, id)
  	return nil
  }
  ```
  From `internal/api/api_test.go`, repeated in `internal/github/webhook_test.go` and `internal/review/run_test.go`.
- Fake interfaces are minimal and local to the test package: `fakeAppProvider` in `internal/github/webhook_test.go`, `countingTrigger` and `unavailableAppProvider` in `internal/jobs/schedule_integration_test.go`.
- HTTP boundaries use `httptest.NewServer` / `httptest.NewRecorder`: `internal/testutil/fakeprovider.go`, `internal/api/api_test.go`, `internal/review/e2e_test.go`.
- PostgreSQL is real, not mocked: `testutil.NewStore(t)` starts one container per package, creates a uniquely named database per test, runs the embedded migrations, and drops it on cleanup (`internal/testutil/pg.go`).
- External CLIs are shell-script doubles in `internal/review/testdata/` (`fakeopencode.sh`, `fakeocr`), scripted through env vars and `t.Setenv`: `RUN_FAKE_OCR_CALLS`, `RUN_FAKE_OCR_ARGV`, `RUN_FAKE_OCR_PHASE`, `RUN_FAKE_SCAN_FAIL`, `RUN_FAKE_AGENT_FAIL`, `RUN_FAKE_AGENT_OUTPUT`.
- LLM traffic is served by `testutil.NewFakeProvider`, an OpenAI-compatible `httptest` server that records requests and returns scripted replies (`internal/testutil/fakeprovider.go`).

**What to mock:**
- External network services: GitHub API, LLM providers, `ocr` and `opencode` binaries.
- Narrow interfaces that represent collaborators (`Enqueuer`, `Publisher`, `AppProvider`).
- Never the unit under test.

**What NOT to mock:**
- The database. Store, API, jobs, publish, and review tests run against PostgreSQL through testcontainers so schema and transaction behavior are verified.
- The River client in integration tests; they start it and wait for leadership (`internal/jobs/schedule_integration_test.go`).
- JSON/HTTP encoding at the handler boundary; tests assert the real wire format.

**Frontend framework:** Vitest `vi`.

**Patterns:**
```ts
const mocks = vi.hoisted(() => ({
  api: { me: vi.fn(), qaSummary: vi.fn(), prs: vi.fn() },
  handlers: { onEvent: null, onState: null },
}))

vi.mock('../api', () => ({
  api: mocks.api,
  openEventStream: mocks.openEventStream,
}))
```
From `web/src/views/DashboardView.test.ts`; `vi.hoisted` is required because `vi.mock` is hoisted. The same pattern appears in `web/src/components/AppShell.test.ts`, `web/src/stores/prs.test.ts`, and `web/src/router.test.ts`.

- `fetch` is replaced at the global level for API tests:
  ```ts
  vi.stubGlobal('fetch', vi.fn().mockResolvedValue(
    new Response(JSON.stringify(body), { status: 200, headers: { 'Content-Type': 'application/json' } }),
  ))
  ```
  From `web/src/api.test.ts`, with `vi.unstubAllGlobals()` in `afterEach`.
- Timers use `vi.useFakeTimers()` / `vi.advanceTimersByTime()` for debounce behavior (`web/src/composables/useLiveRefresh.test.ts`).
- Pinia is instantiated per test with `setActivePinia(createPinia())`.
- Mounts provide plugins through `global: { plugins: [router] }` and use `createMemoryHistory` (`web/src/components/PrCard.test.ts`, `web/src/router.test.ts`).

**What to mock (frontend):**
- The `../api` module and the SSE stream; tests should not perform real network I/O.
- Browser APIs that are unavailable in jsdom, when unavoidable.

**What NOT to mock:**
- The component, store, or composable under test.
- Child components unless the test is specifically a contract test; prefer mounting the real child and asserting rendered output.

## Fixtures and Factories

**Database fixtures:**
- `testutil.NewStore(t)` in `internal/testutil/pg.go` is the standard fixture entry point for database-backed tests. It fails when Docker is unreachable, unless `TESTCONTAINERS_ALLOW_SKIP=1` downgrades the failure to a skip. This is deliberate so schema verification cannot silently disappear.
- One `postgres:17` container is shared per package via `sync.Once`; each test gets a fresh database named `test_<random>` and is cleaned up with `t.Cleanup`.

**Go data fixtures:**
- `internal/github/testdata/*.json` holds real webhook payloads (`pr-opened.json`, `installation-created.json`, `review-thread-resolved.json`).
- `internal/review/testdata/` holds captured `ocr` and `opencode` output (`ocr-review-complete.json`, `opencode-events.jsonl`, `ocr-rule.json`), fake binaries, and a README that documents how each fixture was captured and sanitized.
- `internal/reviewbench/testdata/v1/` holds versioned benchmark manifests.
- Builders/factories live beside the tests, e.g. `checkRun(id, status, conclusion)` in `internal/github/checks_test.go` and `pr(overrides: Partial<PRView>)` in `web/src/views/DashboardView.test.ts`.

**Frontend data factories:**
- Object literals with spread overrides: `pr({ ...base, qa_status: 'pending' })` in `web/src/components/PrCard.test.ts`; `pr({ id: 2, ...overrides })` in `web/src/views/DashboardView.test.ts`.
- Fixed clocks (`const now = new Date('2026-11-18T12:00:00Z')`) keep SLA and wait-time assertions deterministic.

## Coverage

**Requirements:** None enforced. There is no coverage threshold, no coverage config in `web/vite.config.ts`, and no `cover` target in `Makefile`.

**View Coverage (optional):**
```bash
go test -cover ./...
npm --prefix web run test -- --run --coverage   # requires installing @vitest/coverage-v8 first
```

**Coverage gaps:**
- Components without a dedicated test file: `DotLoader.vue`, `DotMeter.vue`, `DotRing.vue`, `FilterTabs.vue`, `KpiCard.vue`, `RoleSwitch.vue` under `web/src/components/`, and `LoginView.vue` under `web/src/views/`. Some of their behavior is covered indirectly through parent views.
- `LoginView.vue` authentication flow has no frontend unit test; the backend auth paths are covered in `internal/auth/auth_test.go`.
- No `t.Parallel()` calls exist in the Go suite, so tests within a package run serially; `make test` also runs packages in parallel by default.
- Coverage is not measured across `internal/store/review.go` (2962 lines) or `internal/review/run.go` (2196 lines); rely on the targeted tests listed below rather than line coverage.

## Test Types

**Unit tests:**
- Pure functions and small components: `internal/config/config_test.go`, `internal/crypto/box_test.go`, `internal/llmmodels/llmmodels_test.go`, `web/src/qaQueue.test.ts`, `web/src/tokens.test.ts`, `web/src/dots.test.ts`.
- HTTP handlers with a real router and store: `internal/api/*_test.go`.

**Integration tests:**
- PostgreSQL-backed store and API behavior via testcontainers: `internal/store/store_test.go`, `internal/api/api_test.go`, `internal/publish/publish_test.go`.
- River queue and leadership behavior: `internal/jobs/schedule_integration_test.go`, `internal/jobs/jobs_test.go`.
- GitHub webhook handling against `httptest` GitHub servers and real payload fixtures: `internal/github/webhook_test.go` and its siblings.

**End-to-end tests:**
- `TestE2EFlow` in `internal/review/e2e_test.go` covers trigger, review, publication, and browser events against a local bare repository, fake `ocr`/`opencode`, a fake GitHub API, and a real PostgreSQL event broker. Isolate it with `go test ./internal/review -run '^TestE2EFlow$' -count=1 -v`; `docs/e2e.md` documents its cases and the Windows/Kiri invocation.
- No browser-level E2E framework (Playwright, Cypress) is present.

**Contract / environment-dependent tests:**
- `internal/review/ocr_verify_contract_test.go` pins `ocr` 1.14.x and skips with a clear message when the binary is absent or a different version.
- `internal/review/tokenbank_test.go` runs the real OpenCode 1.19 binary against `testutil.NewFakeProvider`; the tests skip when `opencode` 1.19.x is unavailable and are normally run inside the worker image.
- `internal/review/differential_test.go` skips when `git`, the Go toolchain, or `bubblewrap` namespaces are unavailable.
- Platform-specific tests use build tags: `internal/review/global_deadline_unix_test.go` (`//go:build unix`).

## Common Patterns

**Async Go testing:**
```go
deadline := time.Now().Add(15 * time.Second)
for {
	select {
	case <-done:
		return
	case <-time.After(50 * time.Millisecond):
		if time.Now().After(deadline) {
			t.Fatalf("timed out waiting for ...")
		}
	}
}
```
Waiting helpers with deadlines appear in `internal/jobs/schedule_integration_test.go` (`waitForLeader`), `internal/jobs/review_worker_test.go`, and `internal/events/events_test.go`.

**Skip policy:**
- Skips always state why and what is missing: `t.Skip("bubblewrap is not installed")` in `internal/review/differential_test.go`; `t.Skip("the fake OCR binary is a shell script; run this test on Linux")` in `internal/review/run_test.go`.
- Database tests do not skip by default; they fail unless `TESTCONTAINERS_ALLOW_SKIP=1` is set (`internal/testutil/pg.go`).

**HTTP handler testing:**
```go
rec := httptest.NewRecorder()
h.ServeHTTP(rec, httptest.NewRequest(http.MethodGet, "/assets/a.js", nil))
if rec.Code != http.StatusOK {
	t.Fatalf("status = %d, want %d", rec.Code, http.StatusOK)
}
```
From `internal/web/embed_test.go`; API tests add auth cookies, JSON bodies, and `assertStatus`/`assertKeys` helpers (`internal/api/api_test.go`).

**Frontend error testing:**
```ts
const error = await api.deleteTeam(7).catch((err: unknown) => err)

expect(error).toBeInstanceOf(ApiError)
expect((error as ApiError).status).toBe(409)
expect((error as ApiError).payload).toEqual(body)
```
From `web/src/api.test.ts`.

**Frontend async UI testing:**
- `await flushPromises()` and `await nextTick()` after mounting and after emitting events (`web/src/views/DashboardView.test.ts`, `web/src/components/AppShell.test.ts`).
- Assert rendered text/attributes through `wrapper.get(...)`, `wrapper.text()`, and `wrapper.classes()`; use `data-*` hooks where text is unstable.

---

*Testing analysis: 2026-12-03*
