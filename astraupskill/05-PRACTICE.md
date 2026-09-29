# Exercises before answers

1. Submit a payload containing an untrusted organizationId. Identify the organization and submitter values sent to persistence.
2. Build a matrix for SUBMITTED, FLAGGED, APPROVED, REJECTED and missing records against approve and reject.
3. Predict rejectionReason for approval and for rejection with Missing details.
4. Trace a detail request for job-1 in org-2 when the scoped repository returns null.
5. Inject an error at review, then at audit. Distinguish attempted operations from persisted records.

For a design review, locate the route guard that should authorize moderation. Propose an expected-status update predicate and a transaction or reconciliation strategy for review/audit consistency. Label these proposals as future work rather than guarantees of this service lab.
