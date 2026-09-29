# Trace the decision matrix

| Input | Calls | Outcome |
|---|---|---|
| Submission | create, audit | created posting |
| FLAGGED approval | find, review, audit | APPROVED |
| SUBMITTED rejection | find, review, audit | REJECTED |
| APPROVED review | find |409 |
| Missing review | find |404 |
| Review failure | find, review | original error |
| Audit failure | find, review, audit | original error |

Annotate each review payload with actor id and rejection reason. Then draw a separate employer detail trace containing organization scope. The table describes service calls through adapters; it does not show committed rows. Extend it with database observations before claiming atomicity or concurrent-review protection.
