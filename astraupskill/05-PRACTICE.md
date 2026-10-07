# Exercises before answers

Work each exercise from source first. Answers are in [06](06-SOLUTIONS-AND-REVIEW.md).

## Service lab

1. **Goal:** submit a payload containing an untrusted `organizationId` and identify the organization and submitter values sent to persistence.
   **Check:** you name `org-1` and `reviewer-1` and cite `src/services/jobPostingService.ts:45-46`.
2. **Goal:** build a matrix for SUBMITTED, FLAGGED, APPROVED, REJECTED and missing records against approve and reject.
   **Check:** ten cells; four successes, four 409s, two 404s.
3. **Goal:** predict `rejectionReason` for approval and for rejection with "Missing details".
   **Check:** `null` vs `"Missing details"`, matching `tests/job-posting-service-runtime.test.mjs:16`.
4. **Goal:** trace a detail request for `job-1` in `org-2` when the scoped repository returns null.
   **Check:** calls array is exactly `[['scoped', {id:'job-1', org:'org-2'}]]` and status 404.
5. **Goal:** inject an error at review, then at audit. Distinguish attempted operations from persisted records.
   **Check:** you say the lab records *attempts*; whether a row persisted when audit failed is unknowable from the lab.

## Beyond the service

6. **Goal:** locate the route guard that authorizes moderation actions.
   **Check:** `requirePermission(request, "moderationManage")` at `src/app/api/admin/job-postings/[jobPostingId]/moderation-flags/route.ts:21`, matrix entry at `src/lib/constants/permissions.ts:25`.
7. **Goal:** decide what a `SUPPORT_ANALYST` can and cannot do.
   **Check:** a table showing read admin postings, read the moderation queue (it uses `adminJobsRead`, `src/app/api/admin/moderation-queue/route.ts:17`), manage own saved searches — but not approve, reject, flag or resolve.
8. **Goal:** flag a posting that is `APPROVED`. What status results and who becomes `reviewedById`?
   **Check:** `FLAGGED`, and the *flagger* — `src/services/moderationService.ts:37-44` passes `reviewedById: actor.id`.
9. **Goal:** flag a posting that is `REJECTED`.
   **Check:** a flag row is created (`:30-35`) but status stays `REJECTED` (`:37`).
10. **Goal:** create a saved search with `scope: "MODERATION_QUEUE"` and `filters: { hasOpenFlags: false }`, then run it.
    **Check:** the run forces `hasOpenFlags: true` (`src/services/savedSearchService.ts:25-29`), so the stored snapshot filter differs from what the user saved.
11. **Goal:** call the manual run route with `{"source":"SCHEDULED"}`.
    **Check:** it is accepted (`src/lib/validation/savedSearchSchemas.ts:34-36`) and the run and audit are labelled `SCHEDULED`.
12. **Goal:** sign in as the seeded admin.
    **Check:** you realise only `{"email":"admin@jobboard.local"}` is needed (`src/lib/validation/authSchemas.ts:13-15`, `prisma/seed.ts:17-19`), and you write down why that matters.

## Design review

13. **Goal:** propose an expected-status update predicate and a transaction or reconciliation strategy for review/audit consistency.
    **Check:** your proposal names `jobPostingRepository.ts:90-91` and `jobPostingService.ts:97-112`, and is labelled future work, not a property of this service.
14. **Goal:** make one bad saved search unable to break the digest batch.
    **Check:** you identify the throw site `src/services/savedSearchService.ts:172` and wrap per-iteration work so other searches still run.
