# Job posting review workshop

This workshop studies the job-board admin app through one seam: [createJobPostingService](../src/services/jobPostingService.ts) and its portable [five-case runtime lab](../tests/job-posting-service-runtime.test.mjs). The service submits employer postings, scopes employer detail reads, and approves or rejects reviewable postings. Production source is unchanged by the workshop; the lab and these notes are the delivered material.

## What the app is

A Next.js 15 App Router API (`package.json:21`) over Prisma/PostgreSQL (`prisma/schema.prisma:11-14`). Four roles exist (`prisma/schema.prisma:16-21`): `PLATFORM_ADMIN`, `MODERATOR`, `SUPPORT_ANALYST`, `EMPLOYER`. Employers submit postings; staff approve, reject, flag and resolve flags; staff also keep saved searches that can be run manually or by an internal digest job.

The layering is consistent across features:

```
route (src/app/api/**/route.ts)
  -> guard (src/lib/auth/guards.ts) + Zod schema (src/lib/validation/*)
  -> service (src/services/*)
  -> repository (src/repositories/*) -> Prisma
errors -> handleRoute (src/lib/http/handle-route.ts:16-47)
```

## Suggested order

1. [01-CODEBASE-MAP](01-CODEBASE-MAP.md) — where each layer lives and which routes call which service method.
2. [02-CONCEPTS](02-CONCEPTS.md) — lifecycle eligibility vs authorization, actor-derived ownership, update-then-audit ordering.
3. [03-WORKED-CHANGE](03-WORKED-CHANGE.md) — a FLAGGED posting approved and rejected, line by line.
4. [04-TESTING-AND-DEBUGGING](04-TESTING-AND-DEBUGGING.md) — how the two test runners differ and how to read call prefixes.
5. [05-PRACTICE](05-PRACTICE.md) — exercises with concrete **Check** criteria.
6. [06-SOLUTIONS-AND-REVIEW](06-SOLUTIONS-AND-REVIEW.md) — answers plus a senior review with file:line findings.
7. [07-TRACE-LAB](07-TRACE-LAB.md) — decision matrix and full request traces.
8. [VERIFICATION](VERIFICATION.md) — what was executed, what was not.

## Learning sequence

Begin with SUBMITTED and FLAGGED: both permit approval or rejection (`src/services/jobPostingService.ts:18`). Then compare APPROVED, REJECTED and missing records. Finally inspect the gap between a review write and its audit call (`src/services/jobPostingService.ts:97-112`).

The runtime lab executes the real `ApiError` and service while adapting persistence; it does not certify route authorization, database isolation or audit durability. Where these notes describe routes, guards or repositories, they cite source you can read, not test runs.

## Ground rules for this workshop

- Read before you run. Every claim in these pages names a file and line range; open it.
- Distinguish "the service called `updateReview`" from "a row changed." The lab only proves the former.
- Treat the senior-review findings in 06 as hypotheses grounded in code reading. None was reproduced against a database here.
