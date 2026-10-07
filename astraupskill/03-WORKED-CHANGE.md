# Worked approval and rejection

## Scenario

Take `job-1` in `FLAGGED` with `reviewer-1`. Walk both decisions through the real code.

### Approval

1. `POST /api/admin/job-postings/job-1/approve` reaches `src/app/api/admin/job-postings/[jobPostingId]/approve/route.ts:16`.
2. `requirePermission(request, "adminJobsReview")` (`:21`) resolves the cookie to a session user (`src/lib/auth/session.ts:17-39`) and checks the matrix. A `SUPPORT_ANALYST` stops here with 403.
3. `approveJobPostingSchema.parse(await request.json())` (`:22`) validates an optional `reviewNote` (`src/lib/validation/jobPostingSchemas.ts:59-61`). The parsed value is discarded — the note never reaches the service. An empty body (not `{}`) makes `request.json()` throw a `SyntaxError`, which `handleRoute` turns into a 500, not a 400.
4. `approveJobPosting("job-1", sessionUser)` (`src/services/jobPostingService.ts:86`) calls `findById` (`:87`), confirms `FLAGGED` is in the Set (`:93`), and calls `updateReview` with `status: "APPROVED"`, `reviewedById: "reviewer-1"`, `rejectionReason: null` (`:97-102`).
5. The repository writes `status`, `reviewedById`, `reviewedAt: new Date()` and `rejectionReason` (`src/repositories/jobPostingRepository.ts:90-99`).
6. Audit: `JOB_POSTING_APPROVED`, `entityId: "job-1"`, `metadata.previousStatus: "FLAGGED"` (`:104-112`).

### Rejection

Same path through `.../reject/route.ts`, except `rejectJobPostingSchema` requires a trimmed non-empty `rejectionReason` of at most 500 chars (`src/lib/validation/jobPostingSchemas.ts:63-65`) and the service forwards it (`src/services/jobPostingService.ts:128-133`). Audit is `JOB_POSTING_REJECTED` with the same `previousStatus` shape (`:135-143`).

### What does *not* happen

- Open moderation flags on `job-1` stay `OPEN`. Approving a flagged posting does not resolve its flags; `moderationService.resolveFlag` (`src/services/moderationService.ts:61-90`) is a separate call, and the senior note at `:97` says resolution intentionally does not restore posting status either. The two lifecycles are independent.
- No notification, no employer-visible message.

## The change the workshop made

The runtime addition verifies both decisions from both permitted states (`tests/job-posting-service-runtime.test.mjs:14-19`). It also exercises actor-derived submission scope (`:10-13`), employer detail arguments (`:23-25`), refusals before writes (`:20-22`) and error propagation (`:26-28`). No new parallel policy module is introduced: the actual service owns the decisions. Compare [the baseline snapshot](snapshots/jobPostingService.ts.original.txt) with the current service — they match, which is the point: production code was not touched.

The fixture (`:4-9`) records every adapter call as `[name, data]` and can throw on a named operation, so the assertions concentrate on payloads and call order rather than merely checking that a promise resolved.

## Extending it yourself

**Goal:** add the missing expected-status guard as a design exercise (do not commit it).
**Check:** your sketch replaces `prisma.jobPosting.update({ where: { id } })` at `jobPostingRepository.ts:90-91` with an `updateMany` whose `where` includes `status: { in: ["SUBMITTED", "FLAGGED"] }`, and the service throws 409 when `count === 0`.

**Goal:** forward `reviewNote` end to end.
**Check:** you can list every file that must change — the approve route (`:22-27`), the service signature (`:86`), `updateReview`'s input type (`jobPostingRepository.ts:84-89`), and the schema, which has no `reviewNote` column on `JobPosting` (`prisma/schema.prisma:119-144`), so audit `metadata` is the only existing home.
