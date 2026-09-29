# Answers and assessment

Submission derives org-1 and reviewer-1 from the actor even if an extra organizationId appears in the input object. SUBMITTED and FLAGGED allow both decisions; APPROVED and REJECTED yield409, while missing yields404. Approval clears rejectionReason to null; rejection forwards Missing details.

The employer detail call forwards job-1/org-2 and maps a missing scoped result to404. Review failure preserves the injected error without audit. Audit failure also propagates, after the review attempt. Grade answers on exact fields, real status codes and operation prefixes. Do not award authorization or rollback credit: the service does not check reviewer role or wrap review and audit together. Those require separate route and persistence verification.
