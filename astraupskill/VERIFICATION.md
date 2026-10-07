# Verification and limits

## What the lab covers

Command: `node --experimental-vm-modules --test tests/job-posting-service-runtime.test.mjs`. This is not part of `npm test`; Vitest only collects `tests/**/*.test.ts` (`vitest.config.ts:7`).

Five cases cover:

1. Actor-derived submission fields and create-then-audit ordering (`tests/job-posting-service-runtime.test.mjs:10-13`).
2. The two-by-two review success matrix with exact payloads (`:14-19`).
3. Missing/non-reviewable refusals before any write (`:20-22`).
4. Employer detail scoping arguments (`:23-25`).
5. Injected review and audit failures (`:26-28`).

The actual service and `ApiError` execute; repository and audit persistence are adapters (`:7-8`).

## What was not verified

- No Next route handler, cookie, guard or `handleRoute` mapping ran.
- No Prisma query, generated client, database constraint or transaction ran.
- No concurrent reviewer. The service reads status before separate update/audit calls (`src/services/jobPostingService.ts:87-112`) and the update has no expected-status predicate (`src/repositories/jobPostingRepository.ts:90-91`).
- A role on a test actor is not evidence of role enforcement; enforcement is in `src/lib/auth/guards.ts:34-40` and was only read, not run.
- `moderationService`, `savedSearchService` and `authService` have no tests of any kind.

Production source remains unchanged; `snapshots/jobPostingService.ts.original.txt` is the baseline copy. The delivered improvement is a focused executable lab and source-specific teaching material. Provider tests should address audit failure and stale review state separately.

## Recorded evidence

[`evidence/results.json`](evidence/results.json) records a run of the lab command with `exitCode: 0`, `passed: true` and `executedTests: 5`, timestamped 2026-09-22, executed from a staging directory outside this repo. It also lists its own limits: no route authentication, generated Prisma, SQL scoping or concurrency. The log file it names (`crud-b06-astra-runtime.log`) is not committed to this repository, so only the JSON summary can be inspected here. These docs did not re-run the command.

## How to verify yourself

**Goal:** reproduce the recorded result.
**Check:** after installing dependencies, the node test runner reports 5 passing tests and 0 failing for the file above.

**Goal:** confirm the Vitest suite is separate.
**Check:** `npm test` reports 4 test files, none of them the `.mjs` lab.
