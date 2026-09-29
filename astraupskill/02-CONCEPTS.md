# State eligibility differs from authorization

A posting can be reviewable without every caller being authorized to review it. The service's SUBMITTED/FLAGGED Set controls lifecycle eligibility. It does not check reviewer.role. Passing a MODERATOR fixture therefore does not demonstrate authentication or role enforcement.

Submission ownership is another boundary: the service explicitly derives organization and submitter fields from the actor instead of copying arbitrary input keys. A tenant-scoped detail read forwards the organization to the repository; only a repository or database test can establish actual filtering.

Update then audit is not an atomic transaction in this service. If audit fails, a review write may already have occurred. The failure lab observes that ordering without simulating rollback. This distinction matters for retry policy and operational history.
