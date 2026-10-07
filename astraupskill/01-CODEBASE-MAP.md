# Follow the service boundary

## The job posting service in detail

`createJobPostingService(deps)` (`src/services/jobPostingService.ts:38-148`) takes a `JobPostingServiceDeps` object (`:20-31`) that narrows the repository to six methods via `Pick`. The module also exports a default instance built from the real Prisma-backed repositories (`:33-36`, `:150`). That factory is why this service, and only this service, has unit tests: `moderationService` and `savedSearchService` import repository singletons directly (`src/services/moderationService.ts:11-13`, `src/services/savedSearchService.ts:10-13`) and cannot be handed fakes without module mocking.

- **`submitEmployerJobPosting`** (`:40-66`) builds an explicit repository payload. `organizationId` and `submittedById` come from the actor (`:45-46`), while title, description, location, employment type and salary fields come from input (`:47-52`). It audits the returned id with `JOB_POSTING_SUBMITTED` (`:55-63`). The repository forces `status: "SUBMITTED"` and stamps `submittedAt` (`src/repositories/jobPostingRepository.ts:41-42`), so the schema default of `DRAFT` (`prisma/schema.prisma:130`) is never used by this code path.
- **`approveJobPosting` / `rejectJobPosting`** (`:86-115`, `:117-146`) first call `findById`, reject missing records with 404 (`:89-91`) and states outside the `reviewableStatuses` Set with 409 (`:93-95`). `updateReview` then receives reviewer id, target status and a null or supplied rejection reason (`:97-102`, `:128-133`). Audit follows the update and records `previousStatus` (`:104-112`).
- **`getEmployerJobPosting`** (`:76-84`) calls `findByIdForOrganization` with both identifiers; the repository puts both in the `where` clause (`src/repositories/jobPostingRepository.ts:62-71`). Note: no route in `src/app/api` calls this method today — only the tests do.
- **`listAdminJobPostings` / `getAdminSummary`** (`:68-74`) are pass-throughs.

The service receives trusted actor context but does not itself assert reviewer role.

## Who calls the service

| Route | Guard | Service call |
|---|---|---|
| `POST /api/employer/job-postings` | `requireEmployerMembership` (`route.ts:18`) | `submitEmployerJobPosting` (`:21-24`) |
| `GET /api/admin/job-postings` | `requirePermission(..., "adminJobsRead")` (`route.ts:18`) | list + summary in `Promise.all` (`:21-24`) |
| `POST .../[jobPostingId]/approve` | `adminJobsReview` (`route.ts:21`) | `approveJobPosting` (`:24-27`) |
| `POST .../[jobPostingId]/reject` | `adminJobsReview` (`route.ts:21`) | `rejectJobPosting` (`:24-28`) |
| `GET .../[jobPostingId]` | `adminJobsRead` (`route.ts:21`) | bypasses the service, calls `jobPostingRepository.findById` directly (`:23`) |

So the role check for review does exist — one layer up, in `src/lib/auth/guards.ts:34-40` backed by the matrix at `src/lib/constants/permissions.ts:22-29`.

## Neighbouring modules you will meet

- `src/lib/http/handle-route.ts:16-47` — maps `ZodError` to 400, `ApiError` to its status, anything else to a generic 500.
- `src/services/moderationService.ts:16-59` — `createFlag` also calls `jobPostingRepository.updateReview` to set `FLAGGED`, the second writer of posting status.
- `src/lib/queries/jobPostingFilters.ts:13-50` — the only translation from filter objects to Prisma `where`.
- `src/jobs/runSavedSearchDigests.ts:11-13` — a one-line wrapper the internal route calls.

## Exercises

**Goal:** find every writer of `JobPosting.status`.
**Check:** your list contains exactly three call sites — `jobPostingRepository.createSubmittedJobPosting` (`:41`), `jobPostingService` via `updateReview` (`:97`, `:128`), and `moderationService.createFlag` via `updateReview` (`src/services/moderationService.ts:39-44`).

**Goal:** confirm which admin read path skips the service.
**Check:** you can name `src/app/api/admin/job-postings/[jobPostingId]/route.ts:23` and explain that it still enforces `adminJobsRead` at `:21`.
