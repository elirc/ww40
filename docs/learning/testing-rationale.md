# Testing Rationale

`tests/auth-authorization.test.ts` — `rejects a support analyst from a review-only action with 403`

This is worth testing because role drift is one of the easiest ways to create a privilege escalation bug in an internal tool. The test targets `assertPermissionForUser()` in `src/lib/auth/guards.ts`, which is the reusable authorization seam behind protected routes. A more complete production suite would add request-level coverage for `src/app/api/admin/job-postings/[jobPostingId]/approve/route.ts`, plus session-backed tests proving the same `403` is returned over HTTP and not just from the guard helper.

`tests/job-posting-validation.test.ts` — `rejects salary ranges where the minimum exceeds the maximum`

This matters because malformed employer submissions should fail before they can enter the review queue or corrupt reporting assumptions. The test targets `employerJobPostingCreateSchema` in `src/lib/validation/jobPostingSchemas.ts`, which is the real validation boundary for every caller. A more complete production suite would add more bad-input cases: missing description length, unknown employment types, and malformed JSON payloads at the route level.

`tests/job-posting-state-transition.test.ts` — `rejects approving a posting that is already approved`

This guards against duplicate processing and retry bugs, especially when users double-click buttons or clients retry failed requests. The test hits `approveJobPosting()` in `src/services/jobPostingService.ts`, which is where the state machine actually lives. A more complete production suite would test every allowed and disallowed transition pair, plus concurrent review attempts against the same posting.

`tests/job-posting-data-isolation.test.ts` — `does not return a posting when an employer asks for another organization's job`

This matters because ownership leaks are quiet and severe: the system can appear functional while returning someone else's data. The test targets `getEmployerJobPosting()` in `src/services/jobPostingService.ts`, which depends on the scoped repository method `findByIdForOrganization()` in `src/repositories/jobPostingRepository.ts`. A more complete production suite would include repository-level integration tests against a real database and route-level tests proving an authenticated employer still gets `404` or `403` when reaching across organization boundaries. Be aware that no route currently calls `getEmployerJobPosting()`, so this test protects a service method that is not yet reachable over HTTP.

`tests/job-posting-service-runtime.test.mjs` — five `node:test` cases

This file is a separate suite run with `node --experimental-vm-modules --test`; it is not collected by `npm test` because `vitest.config.ts:7` includes only `tests/**/*.test.ts`. It loads the real `src/services/jobPostingService.ts` through `tests/helpers/load-typescript.mjs` with stubbed repositories and records every adapter call, which lets it assert call order (`find`, `review`, `audit`), exact review payloads for both SUBMITTED and FLAGGED, refusal before any write for APPROVED/REJECTED/missing, and what happens when the review or audit write throws. It still runs no Prisma query and no route.

## What no test covers

- `src/services/moderationService.ts` and `src/services/savedSearchService.ts` have no tests. Both import repository singletons directly instead of accepting injected dependencies the way `createJobPostingService()` does (`src/services/jobPostingService.ts:38`), so they cannot be faked without module mocking.
- `src/services/authService.ts` (email-only sign-in) and the session cookie round-trip are untested.
- `buildJobPostingWhereClause()` in `src/lib/queries/jobPostingFilters.ts` is untested; it silently ignores the `reasons` filter that `savedSearchFiltersSchema` accepts (`src/lib/validation/savedSearchSchemas.ts:18`).
- Concurrency: two reviewers on the same posting, or two moderators resolving the same flag, both pass a read-then-write check (`src/services/jobPostingService.ts:87-102`, `src/services/moderationService.ts:67-77`). No test can catch this without a real database.
- Partial failure in `runScheduledDigests()` (`src/services/savedSearchService.ts:167-200`): one invalid stored filter aborts the remaining searches after earlier runs were written.
