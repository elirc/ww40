# State eligibility differs from authorization

## 1. Eligibility is a service rule; authorization is a route rule

A posting can be reviewable without every caller being authorized to review it. The service's `reviewableStatuses` Set (`src/services/jobPostingService.ts:18`) controls lifecycle eligibility. It does not check `reviewer.role`. Passing a `MODERATOR` fixture to the lab therefore does not demonstrate authentication or role enforcement.

Authorization lives in two files:

- `src/lib/constants/permissions.ts:22-29` maps each permission to roles. `adminJobsReview` allows only `PLATFORM_ADMIN` and `MODERATOR` (`:24`).
- `src/lib/auth/guards.ts:34-40` (`requirePermission`) loads the session user then calls `assertPermissionForUser` (`:16-22`), which throws `ApiError(403)`.

The consequence: any future caller of `approveJobPosting` that is not one of the two guarded routes (a script, a new route, a job) gets no role protection. That is a deliberate design trade-off, not a bug, but it must be known.

## 2. Ownership is derived, never copied

Submission ownership is another boundary: the service explicitly derives organization and submitter fields from the actor (`src/services/jobPostingService.ts:45-46`) instead of spreading input. Even if a client smuggles an `organizationId` into the body, Zod's default object parsing strips unknown keys at the route (`src/app/api/employer/job-postings/route.ts:19`), and the service would ignore it anyway. The lab proves the second layer by passing `organizationId: 'untrusted'` directly to the service (`tests/job-posting-service-runtime.test.mjs:11-12`).

The guard that supplies the actor's org is `requireEmployerMembership` (`src/lib/auth/guards.ts:42-51`): role `EMPLOYER` plus a non-null `organizationId`, else 403.

A tenant-scoped detail read forwards the organization to the repository; only a repository or database test can establish actual filtering. Reading `src/repositories/jobPostingRepository.ts:64-70` shows `findFirst({ where: { id, organizationId } })`, which is the right shape.

## 3. Update then audit is not atomic

There is no `$transaction` anywhere in `src/`. `approveJobPosting` awaits `updateReview` (`:97-102`) and then awaits `auditLogRepository.create` (`:104-112`) as separate Prisma calls. If audit fails, the review write may already have committed and the client sees a 500 (`src/lib/http/handle-route.ts:40-45`). A retry then hits the 409 branch because the posting is now APPROVED — so the audit row is permanently missing.

## 4. Check-then-act on status

The status check (`:93`) reads a snapshot; the write (`src/repositories/jobPostingRepository.ts:90-91`) updates `where: { id }` only. Two reviewers acting concurrently can both pass the check. Last writer wins and both audit rows claim `previousStatus: SUBMITTED`. An expected-status predicate (`updateMany({ where: { id, status: { in: [...] } } })` and checking `count`) closes this.

## 5. Session tokens are hashed at rest

`createSessionToken` returns 32 random bytes as hex and `hashSessionToken` stores a SHA-256 of it (`src/lib/auth/session-cookie.ts:11-17`). Expiry is enforced in the query (`src/repositories/sessionRepository.ts:18-30`), not by trusting cookie expiry. Note what is missing: sign-in takes only an email (`src/lib/validation/authSchemas.ts:13-15`) — there is no password or second factor.

## Exercises

**Goal:** explain why the lab's MODERATOR actor proves nothing about roles.
**Check:** you point to the absence of any `role` read in `src/services/jobPostingService.ts` and to `permissions.ts:24` as the real gate.

**Goal:** describe the audit-loss scenario precisely.
**Check:** your description ends with "the retry returns 409 from `jobPostingService.ts:94` and no `JOB_POSTING_APPROVED` row exists."
