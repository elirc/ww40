# Debug with operation prefixes

## Two runners, two suites

The repo has two disjoint test suites, and it is easy to run only one:

| Suite | Runner | Selected by |
|---|---|---|
| `tests/*.test.ts` (4 files, 1 case each) | Vitest — `npm test` → `vitest run` (`package.json:10`) | `include: ["tests/**/*.test.ts"]` (`vitest.config.ts:7`) |
| `tests/job-posting-service-runtime.test.mjs` (5 cases) | `node --experimental-vm-modules --test` | not matched by the Vitest glob |

`npm test` never runs the `.mjs` lab. The lab loads TypeScript through `tests/helpers/load-typescript.mjs` and stubs the two repository imports (`tests/job-posting-service-runtime.test.mjs:3`), so it needs no Prisma client.

## Reading the lab

Run `node --experimental-vm-modules --test tests/job-posting-service-runtime.test.mjs`. Each fixture owns its calls array and injected error (`:4-9`). Expected prefixes:

- Missing or non-reviewable record → `['find']` only (`:21`).
- Successful decision → `['find', 'review', 'audit']` (`:17`).
- Review error → `['find', 'review']`, original error rethrown (`:27`).
- Audit error → `['find', 'review', 'audit']`, original error rethrown.

Inspect actual `ApiError.status` rather than replacing the error class with an approximate double; the lab asserts `e.status === code` (`:21`). For a submission scope failure, compare `actor.organizationId` with the create payload. For an employer detail failure, inspect both id and organization arguments (`:24`).

## Debugging the real app

- **A 500 with body `{"error":"Internal server error"}`** — `handleRoute` swallowed a non-`ApiError`, non-`ZodError` exception (`src/lib/http/handle-route.ts:40-45`). Nothing is logged. Common causes in this codebase: malformed JSON body (`request.json()` throws), Prisma `P2025` when a posting is deleted between `findById` and `update`, or a missing `DATABASE_URL`.
- **401 on every admin call** — cookie name mismatch. The reader uses `process.env.SESSION_COOKIE_NAME ?? "job-board-session"` (`src/lib/auth/session.ts:15`); the writer uses the same constant (`src/app/api/auth/session/route.ts:31`). Check the env var is identical for both.
- **Internal digest route returns 401** — `INTERNAL_JOB_TOKEN` must be set, and the header is `x-internal-job-token` (`src/lib/auth/guards.ts:53-58`). An unset env var always rejects.
- **Saved search "reasons" filter has no effect** — it is accepted by `savedSearchFiltersSchema` (`src/lib/validation/savedSearchSchemas.ts:17-19`) but `buildJobPostingWhereClause` never reads it (`src/lib/queries/jobPostingFilters.ts:13-50`).

## Coverage gaps

None of these checks runs Prisma queries. Not tested at all: `moderationService`, `savedSearchService`, `authService`, any route handler, `buildJobPostingWhereClause`, `parseJobPostingFilters`. A follow-up integration test should verify real organization filtering and what persists when audit insertion fails.

## Exercises

**Goal:** prove to yourself which suite `npm test` runs.
**Check:** you can quote `vitest.config.ts:7` and state that the 5 lab cases are excluded.

**Goal:** predict the response for `POST .../approve` with an empty body.
**Check:** you answer 500 and cite `handle-route.ts:40-45`, because `SyntaxError` is neither `ZodError` nor `ApiError`.
