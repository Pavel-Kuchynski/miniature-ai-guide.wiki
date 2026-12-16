# Lambda: Periodic Cleanup (S3 lifecycle backstop)

**Status: Planned — not implemented.** There is no `backend/` module or workflow for this Lambda. See [[Lambdas]] for the index and [[High Level Design]] for context.

## Purpose (planned)

The planned cleanup Lambda would remove expired uploads missed by S3 Lifecycle. `FoundationStack` already configures one-day expiration on the uploads bucket. See [[S3 Bucket Specification]].

Nothing in the code deletes uploaded images, painted images or result files today. Job items in DynamoDB carry a `ttl` attribute (creation time + 7 days, see [[Data Model]]) and are expected to expire through DynamoDB's native TTL, not through this Lambda.

*This page stays a placeholder until the Lambda is built; add the schedule expression, deletion logic and IAM role then.*

## Related Pages

- [[Lambda - Presigned URL]] — writes the uploads this backstop would clean up
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[S3 Bucket Specification]] — bucket layout and lifecycle status
- [[Home]] — project overview
