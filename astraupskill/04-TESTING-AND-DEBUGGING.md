# Debug with operation prefixes

Run `node --experimental-vm-modules --test tests/job-posting-service-runtime.test.mjs`. Each fixture owns its calls and injected error. Missing or nonreviewable records should record find only. A successful decision records find, review, audit. A review error stops before audit; an audit error follows the attempted review.

Inspect actual ApiError.status rather than replacing the error class with an approximate double. For a submission scope failure, compare actor.organizationId with the create payload. For an employer detail failure, inspect both id and organization arguments. None of these checks runs Prisma queries. A follow-up integration test should verify real organization filtering and what persists when audit insertion fails.
