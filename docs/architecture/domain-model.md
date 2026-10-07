# Domain Model

```mermaid
erDiagram
  Organization ||--o{ User : has
  Organization ||--o{ JobPosting : owns
  User ||--o{ Session : authenticates
  User ||--o{ SavedSearch : owns
  User ||--o{ SavedSearchRun : triggers
  User ||--o{ JobPosting : submits
  User ||--o{ JobPosting : reviews
  User ||--o{ ModerationFlag : raises
  User ||--o{ ModerationFlag : resolves
  JobPosting ||--o{ ModerationFlag : has
  SavedSearch ||--o{ SavedSearchRun : records
  User ||--o{ AuditLog : writes
```

## Organization

- Schema/model: `prisma/schema.prisma` — `model Organization`
- Primary service owner: `src/services/jobPostingService.ts` because organization ownership is applied when `submitEmployerJobPosting()` creates a job posting and when `getEmployerJobPosting()` resolves organization-scoped reads.

## User

- Schema/model: `prisma/schema.prisma` — `model User`
- Primary service owner: `src/services/authService.ts` because `signIn()` resolves a user record and issues a session tied to that identity.

## Session

- Schema/model: `prisma/schema.prisma` — `model Session`
- Primary service owner: `src/services/authService.ts` because `signIn()` writes the session and `src/lib/auth/session.ts` later resolves it into a `SessionUser`.

## JobPosting

- Schema/model: `prisma/schema.prisma` — `model JobPosting`
- Primary service owner: `src/services/jobPostingService.ts` because `submitEmployerJobPosting()`, `approveJobPosting()`, and `rejectJobPosting()` own the posting lifecycle.
- Lifecycle as implemented: the schema default is `DRAFT` (`prisma/schema.prisma:130`), but `createSubmittedJobPosting()` always writes `SUBMITTED` (`src/repositories/jobPostingRepository.ts:41`), so `DRAFT` and `ARCHIVED` are never produced by any code path. Reviewable states are `SUBMITTED` and `FLAGGED` (`src/services/jobPostingService.ts:18`).
- Second status writer: `moderationService.createFlag()` also sets `FLAGGED` through `updateReview()` (`src/services/moderationService.ts:37-45`) and in doing so overwrites `reviewedById`/`reviewedAt` with the flagger, so those columns mean "last person to touch status" rather than "approver".

## ModerationFlag

- Schema/model: `prisma/schema.prisma` — `model ModerationFlag`
- Primary service owner: `src/services/moderationService.ts` because `createFlag()` and `resolveFlag()` own the child-entity moderation workflow. Resolving a flag does not change the parent posting's status (senior note at `src/services/moderationService.ts:97`).

## SavedSearch

- Schema/model: `prisma/schema.prisma` — `model SavedSearch`
- Primary service owner: `src/services/savedSearchService.ts` because `create()`, `update()`, `delete()`, and `runByOwner()` own the filter persistence and execution rules.

## SavedSearchRun

- Schema/model: `prisma/schema.prisma` — `model SavedSearchRun`
- Primary service owner: `src/services/savedSearchService.ts` because `runByOwner()` and `runScheduledDigests()` create run snapshots after search execution.

## AuditLog

- Schema/model: `prisma/schema.prisma` — `model AuditLog`
- Primary service owner: `src/repositories/auditLogRepository.ts` is the write boundary, but the actual business ownership is distributed across `src/services/authService.ts`, `src/services/jobPostingService.ts`, `src/services/moderationService.ts`, and `src/services/savedSearchService.ts` because each service writes its own audit records immediately after state changes. "Immediately after" means a separate, non-transactional Prisma call — there is no `$transaction` anywhere in `src/` — and the scheduled digest path (`runScheduledDigests()`) writes no audit row at all, although the `SAVED_SEARCH_RUN` action exists. `JOB_POSTING_CREATED` is declared in the enum (`prisma/schema.prisma:66`) but never written.
