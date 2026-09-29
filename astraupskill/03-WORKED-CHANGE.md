# Worked approval and rejection

Take job-1 in FLAGGED with reviewer-1. Approval sends status APPROVED, reviewedById reviewer-1 and rejectionReason null. Rejection sends REJECTED and the supplied reason. Both audit the prior FLAGGED state after the repository returns.

The runtime addition verifies both decisions from both permitted states. It also exercises actor-derived submission scope, employer detail arguments and error propagation. No new parallel policy module is introduced: the actual service owns the decisions. Compare [the baseline snapshot](snapshots/jobPostingService.ts.original.txt) with [the test](../tests/job-posting-service-runtime.test.mjs). The fixture returns deterministic records so the assertions can concentrate on meaningful payloads and call order rather than merely checking that a promise exists.
