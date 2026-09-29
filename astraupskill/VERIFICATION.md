# Verification and limits

Run `node --experimental-vm-modules --test tests/job-posting-service-runtime.test.mjs`. Five cases cover actor-derived submission fields, the two-by-two review success matrix, missing/nonreviewable refusals, employer detail scoping arguments and injected review/audit failures. The actual service and ApiError execute; repository and audit persistence are adapters.

No Next route authentication, Prisma query, database constraint, transaction or concurrent reviewer ran. A role on a test actor is not evidence of role enforcement. The service reads status before separate update/audit calls and has no enclosing transaction. Production source remains unchanged; the delivered improvement is a focused executable lab and source-specific teaching material. Provider tests should address audit failure and stale review state separately.

## Astra execution evidence

The captured focused production-source suite executed 5 tests: all passed, zero failed and zero skipped. Read the [captured output](evidence/crud-b06-astra-runtime.log) and [exact command and limits](evidence/results.json). Earlier check records remain preserved in the workspace.
