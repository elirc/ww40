# Job posting review workshop

Study [createJobPostingService](../src/services/jobPostingService.ts) through a portable [five-case runtime lab](../tests/job-posting-service-runtime.test.mjs). The existing service submits employer postings, scopes employer detail reads, and approves or rejects reviewable postings. Production source is unchanged.

The learning sequence combines payload prediction, state matrices, failure injection and review questions. Begin with SUBMITTED and FLAGGED: both permit approval or rejection. Then compare APPROVED, REJECTED and missing records. Finally inspect the gap between a review write and its audit call. Tests execute the real ApiError and service while adapting persistence; they do not certify route authorization, database isolation or audit durability.
