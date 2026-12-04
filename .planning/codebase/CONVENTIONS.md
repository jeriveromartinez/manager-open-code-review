# Coding Conventions

**Analysis Date:** 2026-12-03

## Naming Patterns

**Go packages:**
- One package per directory, lowercase, no underscores: `store`, `reviewbench`, `llmmodels`, `testutil`.
- Package comments appear on the first file that needs one, e.g. `internal/api/router.go`, `internal/testutil/pg.go`.

**Go types and functions:**
- Exported identifiers use PascalCase with uppercase initialisms: `PRView`, `HeadSHA`, `ReviewRun`, `LLMProfile`, `QASummary`, `RunPhaseRecovering` in `internal/store/models.go`.
- Unexported identifiers use camelCase: `prDTO`, `severityCountsDTO`, `lockPullRequest`, `syncExisting` in `internal/api/handlers.go` and `internal/store/prs.go`.
- Methods use verb-first names: `UpsertInstallation`, `ListTeams`, `RecordHumanVerdict`, `ReconcileQueuedRuns`, `EnqueuePending`, `ApplyAutoTriage`.
- Constructors are `NewX` / `Open` / `Load`: `NewRouter`, `NewBox`, `NewPGPublisher`, `Open` in `internal/store/store.go`, `Load` in `internal/config/config.go`.
- Interfaces are named for the capability or role: `HealthEnqueuer`, `ReviewRetrier`, `FindingsPublisher`, `Enqueuer` in `internal/api/router.go` and `internal/jobs/jobs.go`.
- Receivers are one letter and consistent per type: `s` for `*server`, `r` for request/runner, `s` for `*Store`, `a` for `*Auth`, `f` for test fixtures.
- Constants use PascalCase and are grouped in `const` blocks with comments: `internal/store/models.go`. String values are stable external identifiers (`queued`, `changes_requested`, `head_moved`), not display prose.

**Go test names:**
- Function names read as `TestSubjectBehaviour`, no underscores: `TestPRsEndpointFiltersByTeam`, `TestPolicyRefusesUnhealthyProfile`, `TestAgentCreateEnqueuesHealth`.
- Helpers use `newXFixture`, `assertX`, `wantX`, `mustX`: `newAPIFixture` in `internal/api/api_test.go`, `assertStatus` in `internal/api/api_test.go`, `mustCreateRunTest` in `internal/review/run_test.go`.

**Frontend files and identifiers:**
- Components and views are PascalCase `.vue`: `web/src/components/PrCard.vue`, `web/src/views/DashboardView.vue`.
- Plain TypeScript modules are camelCase: `qaQueue.ts`, `runPhase.ts`, `llmPlatforms.ts`, `leadPanel.ts`.
- Pinia stores are `useXStore` in `web/src/stores/` (`usePrsStore`, `useSessionStore`, `useLiveStore`).
- Composables are `useX` in `web/src/composables/` (`useListFilters`, `useLiveRefresh`).
- Types and string unions are PascalCase: `QAStatus`, `PRView`, `ReviewCoverage`, `BucketFilter` in `web/src/api.ts` and `web/src/stores/prs.ts`.
- Payload fields keep the backend's snake_case (`author_login`, `qa_status`, `open_findings`, `head_sha`) so no mapping layer is needed: `web/src/api.ts`.

**CSS:**
- BEM-style blocks with `block__element--modifier`: `.pr-card__link`, `.shell__bar`, `.badge--bad`, `.tile--alert` in `web/src/styles.css` and scoped blocks.
- Design tokens are CSS custom properties with kebab-case names: `--font-display`, `--surface-2`, `--accent-soft`, `--space-4`, `--radius-md` in `web/src/styles.css`.

## Code Style

**Go formatting:**
- gofmt layout (tabs, standard spacing). There is no `golangci-lint`, `.editorconfig`, or lint config in the repository.
- Imports are grouped into three blocks separated by blank lines: standard library, third-party, then the module path `github.com/jeriveromartinez/qa-control-center/...`. See `internal/store/store.go`, `cmd/qa/main.go`, `internal/api/router.go`.
- `gofmt`/`go vet` are not wired into `Makefile` or CI; run them manually.

**Frontend formatting:**
- No ESLint, Prettier, or Biome configuration exists.
- The established style is single quotes, no semicolons, two-space indentation, trailing commas in multiline literals and parameter lists. Follow the surrounding file; examples: `web/src/stores/prs.ts`, `web/src/router.ts`, `web/src/composables/useLiveRefresh.ts`.
- TypeScript is strict with `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`, `isolatedModules`, and `verbatimModuleSyntax` (`web/tsconfig.json`). Type-only imports must use `import type`.
- Explicit return types are used on exported and non-trivial functions: `function refresh({ silent = false } = {}): Promise<void>` in `web/src/stores/prs.ts`; `export function formatTokens(value: number): string` in `web/src/tokens.ts`.

**Vue SFC layout:**
- `<script setup lang="ts">` first, `<template>` second, optional `<style scoped>` last. Examples: `web/src/components/PrCard.vue`, `web/src/components/FilterSheet.vue`, `web/src/views/RunsView.vue`.
- Global theme and shared classes live in `web/src/styles.css`; component-local layout lives in `<style scoped>`. There are 15 scoped blocks, including `web/src/components/PrCard.vue` and `web/src/views/AgentsView.vue`.
- Props use type-only `defineProps<{...}>()`; optional defaults use `withDefaults`; emits use type-literal syntax: `defineEmits<{ close: []; clear: [] }>()` in `web/src/components/FilterSheet.vue`.
- Prefer the Composition API with `ref`/`computed`; no Options API usage.

**API and JSON conventions:**
- HTTP DTOs are unexported structs with explicit snake_case `json` tags, kept separate from store models: `prResponse`, `reviewRequestResponse`, `severityCountsResponse` in `internal/api/handlers.go`.
- Conversion helpers are named `<type>DTO`: `prDTO`, `statsDTO`, `severityCountsDTO` in `internal/api/handlers.go`.
- Times crossing the wire are formatted `time.RFC3339` in UTC: `v.StatusSince.UTC().Format(time.RFC3339)` in `internal/api/handlers.go`; nullable times go through `formatTimePtr`.
- Responses are written only through `writeJSON` and `writeAPIError` in `internal/api/handlers.go`.

## Import Organization

**Go order:**
1. Standard library (`context`, `errors`, `fmt`, `net/http`, `time`)
2. Third-party modules (`github.com/go-chi/chi/v5`, `gorm.io/gorm`, `github.com/riverqueue/river`)
3. Module-local packages (`github.com/jeriveromartinez/qa-control-center/internal/...`)

**Frontend order:**
1. Vue ecosystem (`vue`, `vue-router`, `pinia`)
2. Test/runtime libraries in tests (`vitest`, `@vue/test-utils`)
3. Local relative imports (`../api`, `./PrCard.vue`, `../stores/live`)

**Path aliases:**
- None. All imports are relative; `web/tsconfig.json` defines no `paths`.

## Error Handling

**Go:**
- Wrap with lowercase, action-plus-object context and `%w`: `fmt.Errorf("load pull request %d: %w", id, err)` in `internal/store/prs.go`; `fmt.Errorf("create pgx pool: %w", err)` in `internal/store/store.go`.
- Exported sentinel errors live in the owning package and are matched with `errors.Is` / `errors.As`: `ErrNotFound`, `ErrNoReviewConfig`, `ErrRunLeaseLost` in `internal/store/review.go` and `internal/store/prs.go`; `ErrUnknownProvider` in `internal/llmmodels/llmmodels.go`.
- Typed errors carry retry metadata and are detected with `errors.As`: `ProfileCapacityError`, `CloneTokenStaleError` in `internal/review/run.go`, handled in `internal/jobs/review.go`.
- HTTP handlers map failures to short, low-case messages and status codes via `writeAPIError` (`"list teams"`, `"unauthorized"`, `"forbidden"`), and use `errors.Is(err, gorm.ErrRecordNotFound)` / `store.ErrNotFound` for 404s: `internal/api/handlers.go`, `internal/api/findings.go`.
- Do not swallow errors. `_ =` is reserved for response encoding and non-fatal logging (`_ = json.NewEncoder(w).Encode(value)` in `internal/api/handlers.go`), and non-fatal side effects are logged with `slog.Warn` and intentionally continued (`internal/api/notify.go`, `internal/api/findings.go`).
- `panic` is used only for impossible programmer errors: marshaling flat structs (`internal/review/attempts.go`) and embedding the SPA (`internal/web/embed.go`).

**Frontend:**
- `ApiError` carries `status` and parsed `payload`; thrown from the single `request<T>` helper in `web/src/api.ts`.
- Status checks use helpers that tolerate any error-like object: `isForbidden`, `isConflict`, `hasStatus` in `web/src/errors.ts`. This is deliberate so test doubles and replaced modules still work.
- Catch blocks coerce unknown errors and fall back to a Spanish user-facing message: `err instanceof Error ? err.message : 'No se pudieron cargar los PRs'` in `web/src/stores/prs.ts`.
- Swallowing is allowed only with an explanatory comment: the 401 path in `web/src/stores/session.ts` and the setup-status fallback in `web/src/router.ts`.

## Logging

**Framework:** standard library `log/slog` with a JSON handler in `cmd/qa/main.go`; `slog.SetDefault` keeps package-level calls on the same stream.

**Patterns:**
- Structured key/value pairs, never interpolated strings: `slog.Error("health check: database unavailable", "error", err)` in `internal/api/handlers.go`.
- Message text is lowercase, no trailing period; keys are snake_case (`run_id`, `profile_id`, `installation_id`, `finding_id`).
- `slog.Info` for state transitions and reconciliations, `slog.Warn` for recoverable side-effect failures, `slog.Error` for failed operations, `slog.Debug` for leader/election details (`internal/jobs/leader.go`).
- Frontend has no logging framework; failures surface as `error` refs and inline UI messages in stores and views.

## Comments

**When to comment:**
- Comments explain why and record constraints, not what the next line does: the settings lock rationale in `internal/api/router.go`, the cursor rule in `internal/store/models.go`, the scroll-lock follow-up in `web/src/components/FilterSheet.vue`.
- Issue references are common and expected for non-obvious behavior: `(#123)`, `(#138)`, `(#144)`, `(#228)` in `internal/store/models.go` and `internal/review/run.go`.
- Exported Go symbols get doc comments that start with the symbol name and end with a period: `// ListInstallations returns every installation known to the instance.` in `internal/store/prs.go`.
- Test files mark logical sections with separators such as `// --- fake GitHub API ---` in `internal/review/e2e_test.go`.

**Language:**
- Go code and comments: English.
- Frontend identifiers, most code comments, and test descriptions: English.
- User-visible UI copy and several API type comments: Spanish (`web/src/api.ts`, `web/src/views/RunsView.vue`, `web/src/components/PrCard.vue`). Match the screen's existing language when editing UI text.
- Commit messages and PR bodies: English per the repository template `.github/pull_request_template.md`.

**JSDoc/TSDoc:**
- Single-line `/** ... */` comments document exported helpers and payload fields: `formatTokens` in `web/src/tokens.ts`, `PRView` and `ReviewCoverage` in `web/src/api.ts`.
- No generated docs tooling is configured.

## Function Design

**Go:**
- `context.Context` is the first parameter on I/O, store, and worker APIs: every method in `internal/store/*.go` and `internal/jobs/*.go`.
- Return `(value, error)`; avoid out-parameters except helpers that intentionally mutate (`loadPullRequest`, `decodeNullable` in `internal/api/repository_policy.go`).
- Narrow interfaces are declared by the consumer, not the provider: `HealthEnqueuer`, `ReviewRetrier`, `FindingsPublisher` in `internal/api/router.go`.
- Dependency bundles are plain structs (`api.Deps`, `review.Runner`, `syncer.Syncer`) rather than functional options.
- Large orchestrators are decomposed into verb-named helpers in the same file: `execute`, `resumePublication`, `heartbeat`, `requeueInterrupted` in `internal/review/run.go`. Files can be large (`internal/store/review.go` 2962 lines, `internal/review/run.go` 2196 lines), so place new helpers beside the flow they support.

**Frontend:**
- Keep pure logic in plain modules (`qaQueue.ts`, `runPhase.ts`, `status.ts`, `leadPanel.ts`, `dots.ts`) and test it without mounting Vue.
- Components receive data through typed props and expose actions through typed emits; they do not reach into stores when a prop suffices (`web/src/components/PrCard.vue`).
- Shared server state lives in Pinia setup stores; components call store actions (`refresh`, `load`, `setBucket`).

**Test helpers:**
- `testing.T` is first; call `t.Helper()` immediately (`newFixture`, `newAPIFixture`, `assertStatus`).
- Fixture structs bundle `t`, `ctx`, store, and sequence counters: `fixture` in `internal/store/prs_test.go`, `apiFixture` in `internal/api/api_test.go`, `runTestFixture` in `internal/review/run_test.go`.

## Module Design

**Exports:**
- Store methods are the only data-access surface; API and workers receive a `*store.Store` (`internal/store/store.go`).
- Package `main` only wires commands and dependencies (`cmd/qa/main.go`); business logic stays under `internal/`.
- `internal/web` embeds the built SPA and exposes `Handler()` (`internal/web/embed.go`).

**Barrel files:**
- None on either side. Import the concrete file/module directly.

**Authorization layering:**
- Global session middleware plus route-level guards `auth.RequireUser` and `auth.RequireAdmin` in `internal/api/router.go`; finer checks (team lead / QA scope) happen inside handlers (`authorizedPR`, `canActOnPR` in `internal/api/findings.go`).
- The frontend hides admin routes in `web/src/router.ts` but the backend remains the authority; never rely on the route guard alone.

## Test Selectors and Accessibility (Frontend)

- Components expose stable `data-*` hooks for tests: `data-cta` and `data-wait` in `web/src/components/PrCard.vue`, `data-open-blockers` in the same file.
- Role, label, and text queries are preferred where they match the user experience; `aria-*` attributes are part of the component contract (34 occurrences across `web/src/components/`).
- Avoid `data-testid`; the repository uses semantic `data-*` names tied to the feature.

## Configuration Conventions

- Environment variables use the `QA_` prefix and are parsed centrally in `internal/config/config.go`; commands call `config.Load(os.Getenv)`.
- Tests inject a `getenv` function instead of mutating process state where possible (`internal/config/config_test.go`); environment-driven fakes use `t.Setenv` in `internal/review/*_test.go`.
- Secrets are encrypted at rest via `internal/crypto/box.go` and never returned by API DTOs; fields such as sealed keys stay out of `*Response` structs.

---

*Convention analysis: 2026-12-03*
