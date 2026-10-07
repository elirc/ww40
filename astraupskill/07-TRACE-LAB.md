# Trace the decision matrix

## Service-level matrix (what the lab executes)

| Input | Calls | Outcome | Lab line |
|---|---|---|---|
| Submission | create, audit | created posting, org from actor | `tests/job-posting-service-runtime.test.mjs:10-13` |
| SUBMITTED / FLAGGED approval | find, review, audit | APPROVED, `rejectionReason: null` | `:14-19` |
| SUBMITTED / FLAGGED rejection | find, review, audit | REJECTED, reason forwarded | `:14-19` |
| APPROVED or REJECTED review | find | 409 | `:20-22` |
| Missing review | find | 404 | `:20-22` |
| Employer detail, missing | scoped | 404 | `:23-25` |
| Review failure | find, review | original error | `:26-28` |
| Audit failure | find, review, audit | original error | `:26-28` |

Annotate each review payload with actor id and rejection reason. The table describes service calls through adapters; it does not show committed rows.

## Full request trace: employer submission

```
POST /api/employer/job-postings            src/app/api/employer/job-postings/route.ts:16
 handleRoute                               src/lib/http/handle-route.ts:16
  requireEmployerMembership                src/lib/auth/guards.ts:42
   requirePermission("employerJobPostingWrite")  guards.ts:34 -> permissions.ts:27
    requireSessionUser -> getRequestSessionUser  guards.ts:24 -> session.ts:17
     sessionRepository.findActiveByTokenHash     sessionRepository.ts:18 (expiresAt > now)
   organizationId null? -> 403             guards.ts:45-47
  employerJobPostingCreateSchema.parse     jobPostingSchemas.ts:27-48 (description >= 50 chars; salaryMin <= salaryMax)
  submitEmployerJobPosting                 jobPostingService.ts:40
   createSubmittedJobPosting               jobPostingRepository.ts:28 (status SUBMITTED, submittedAt now)
   auditLogRepository.create               auditLogRepository.ts:12
 201 { jobPosting }                        route.ts:26
```

## Full request trace: flag, then approve

```
POST .../job-1/moderation-flags  {reason:"SPAM", note:"dup"}
 requirePermission("moderationManage")     moderation-flags/route.ts:21
 moderationService.createFlag              moderationService.ts:16
  findById(job-1)                          :24     status SUBMITTED
  moderationFlag.create                    :30-35  flag OPEN
  updateReview(FLAGGED, reviewedById=flagger)  :39-44
  audit MODERATION_FLAG_CREATED            :47-56
POST .../job-1/approve
 approveJobPosting                         jobPostingService.ts:86
  FLAGGED in reviewableStatuses            :18, :93
  updateReview(APPROVED)                   :97-102
  audit previousStatus FLAGGED             :104-112
State after: posting APPROVED; flag still OPEN; job appears in hasOpenFlags=true searches.
```

## Full request trace: scheduled digest

```
POST /api/internal/saved-search-digests/run   header x-internal-job-token
 requireInternalJobToken                    guards.ts:53-62
 runSavedSearchDigests                      src/jobs/runSavedSearchDigests.ts:11
  listAllWithOwners                         savedSearchRepository.ts:47-53 (all owners, no paging)
  for each search:                          savedSearchService.ts:171
   savedSearchFiltersSchema.parse           :172  <- throws => whole request 400, earlier runs kept
   coerceFiltersForScope                    :173
   listForAdmin                             :174
   createRun(SCHEDULED)                     :176-185
   updateByOwner(lastRunAt, lastMatchCount) :187-190
 200 { results: [{savedSearchId, ownerEmail, matchCount}] }
```

Note the digest path writes no audit row, unlike `runByOwner` (`savedSearchService.ts:146-155`).

## Exercises

**Goal:** draw the race for two concurrent approvals.
**Check:** your timeline shows both `findById` calls returning SUBMITTED before either `updateReview`, and two `JOB_POSTING_APPROVED` audit rows.

**Goal:** explain why a bad filter in the digest yields 400 rather than 500.
**Check:** you cite that `savedSearchFiltersSchema.parse` throws `ZodError`, mapped to 400 at `handle-route.ts:20-28`.

Extend these traces with database observations before claiming atomicity or concurrent-review protection.
