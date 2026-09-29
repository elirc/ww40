# Follow the service boundary

submitEmployerJobPosting builds an explicit repository payload. organizationId and submittedById come from the actor, while title, description, location, employment type and salary fields come from input. It audits the returned id with JOB_POSTING_SUBMITTED.

approveJobPosting and rejectJobPosting first call findById, reject missing records404 and reject states outside the reviewableStatuses Set409. updateReview then receives reviewer id, target status and a null or supplied rejection reason. Audit follows the update. getEmployerJobPosting instead calls findByIdForOrganization with both identifiers. The service receives trusted actor context but does not itself assert reviewer role; route guards must be reviewed separately. All these persistence calls are distinct adapter operations in the lab.
