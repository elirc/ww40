# Answers and assessment

## Answers to 05

1. Submission derives `org-1` and `reviewer-1` from the actor even if an extra `organizationId` appears in the input object (`src/services/jobPostingService.ts:45-46`; asserted at `tests/job-posting-service-runtime.test.mjs:12`).
2. SUBMITTED and FLAGGED allow both decisions; APPROVED and REJECTED yield 409; missing yields 404. DRAFT and ARCHIVED would also 409 but the lab does not exercise them.
3. Approval clears `rejectionReason` to `null`; rejection forwards "Missing details".
4. The employer detail call forwards `job-1`/`org-2` and maps a missing scoped result to 404 (`:76-84`).
5. Review failure preserves the injected error without audit. Audit failure also propagates, after the review attempt. Neither tells you what a real database committed.
6. `moderation-flags/route.ts:21` with `moderationManage` → `PLATFORM_ADMIN`, `MODERATOR`.
7. Analyst: `adminJobsRead` and `savedSearchManage` only (`src/lib/constants/permissions.ts:23-26`).
8. `FLAGGED`, `reviewedById` = flagger, `reviewedAt` = now (`src/repositories/jobPostingRepository.ts:93-96`).
9. Flag created, status unchanged.
10. Snapshot filter has `hasOpenFlags: true` regardless of the stored value.
11. Accepted; audit metadata says `source: "SCHEDULED"` (`src/services/savedSearchService.ts:146-155`).
12. Email-only sign-in. Anyone who knows or guesses a staff email gets a 14-day session (`src/services/authService.ts:24-25`).
13–14. See findings F2, F3 and F6 below.

**Grading:** award credit for exact fields, real status codes and operation prefixes. Do not award authorization or rollback credit for lab results: the service does not check reviewer role or wrap review and audit together.

## Senior review findings

Each finding is from reading the code in this clone; none was reproduced against a database.

| # | Severity | Location | Finding |
|---|---|---|---|
| F1 | Critical | `src/services/authService.ts:17-31`, `src/app/api/auth/session/route.ts:23-26` | Sign-in requires only an email. No password, magic link or SSO. The seeded `admin@jobboard.local` is a `PLATFORM_ADMIN` (`prisma/seed.ts:17-19`). Unknown emails return 404 (`authService.ts:20-22`), which also enables account enumeration. |
| F2 | High | `src/services/jobPostingService.ts:87-102`, `src/repositories/jobPostingRepository.ts:90-91` | Check-then-act: status is read, then updated `where: { id }` only. Concurrent approve and reject both pass the check; last write wins; two contradictory audit rows both claim `previousStatus: SUBMITTED`. |
| F3 | High | `src/services/jobPostingService.ts:97-112` (and every service) | No `$transaction` in `src/`. Review commits, audit can fail; retry then 409s, so the audit gap is permanent. |
| F4 | Medium | `src/services/moderationService.ts:39-44` | Flagging calls `updateReview` with the flagger as `reviewedById` and stamps `reviewedAt`, overwriting who actually approved the posting earlier. Flag create, status change and audit are three non-atomic writes. |
| F5 | Medium | `src/services/moderationService.ts:67-77`, `src/repositories/moderationFlagRepository.ts:33-43` | `resolveFlag` checks `OPEN` then updates `where: { id }`. Two moderators can both resolve; second overwrites `resolvedById` and note; two audit rows. |
| F6 | Medium | `src/services/savedSearchService.ts:171-197` | Digest loop has no per-item error handling. A stored filter that fails `savedSearchFiltersSchema.parse` (`:172`) aborts the batch after earlier runs were already written. No idempotency key, so re-invoking the internal route duplicates runs. |
| F7 | Low | `src/lib/validation/savedSearchSchemas.ts:18` vs `src/lib/queries/jobPostingFilters.ts:13-50` | `reasons` filter is accepted and persisted but never applied. |
| F8 | Low | `src/lib/validation/savedSearchSchemas.ts:34-36` | Manual run route lets the client label a run `SCHEDULED`, polluting run and audit provenance. |
| F9 | Low | `src/app/api/admin/job-postings/route.ts:20-24`, `jobPostingRepository.ts:102-109` | Comment says summary and list stay consistent "for the same filter request", but `getAdminSummary` takes no filters — summary counts are global. |
| F10 | Low | `src/app/api/admin/job-postings/[jobPostingId]/approve/route.ts:22` | `reviewNote` is validated and dropped. |
| F11 | Low | `src/lib/auth/guards.ts:57` | Internal token compared with `!==`, not a constant-time compare. |
| F12 | Info | `src/services/jobPostingService.ts:76-84`; `src/repositories/moderationFlagRepository.ts:45-52`; `.env.example` | `getEmployerJobPosting` and `countOpenByJobPosting` have no callers in `src/app`; `SESSION_SECRET` in `.env.example` is never read. The data-isolation test guards a path no route exposes. |

## Test blind spots

- `npm test` excludes the `.mjs` lab (`vitest.config.ts:7`).
- No test touches `moderationService` or `savedSearchService`; they are not injectable (module-level imports), which is the structural reason.
- No route-level test: the empty-body 500 and the guard-to-service wiring are unverified.
- Nothing exercises concurrency (F2, F5) or partial failure in the digest loop (F6).

## Assessment rubric

- **Pass:** correct matrix, correct prefixes, explicitly separates "attempted" from "persisted".
- **Strong:** also identifies F2 and F3 from code and proposes a predicate plus transaction.
- **Senior:** finds F1 unaided and argues why it outranks everything else in the table.
