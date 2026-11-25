# Lambda: Periodic Cleanup (S3 lifecycle backstop)

**Status: Planned — not implemented.** There is no `backend/` module or workflow for this Lambda. See [[Lambdas]] for the index and [[High Level Design]] for context.

## Purpose (planned)

A backstop for S3 expiry: on an EventBridge schedule, remove `uploads/<uuid>/` objects (written via [[Lambda - Presigned URL]]) that an S3 Lifecycle rule missed. The primary expiry mechanism would be the Lifecycle rule itself on the uploads bucket. An earlier design note put the uploads expiry at 24 hours; no bucket configuration is stored in this repository, so whether any rule is actually in place is Needs verification ([[S3 Bucket Specification]]).

Nothing in the code deletes uploaded images, painted images or result files today. Job items in DynamoDB carry a `ttl` attribute (creation time + 7 days, see [[Data Model]]) and are expected to expire through DynamoDB's native TTL, not through this Lambda.

*This page stays a placeholder until the Lambda is built; add the schedule expression, deletion logic and IAM role then.*

## Related Pages

- [[Lambda - Presigned URL]] — writes the uploads this backstop would clean up
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[S3 Bucket Specification]] — bucket layout and lifecycle status
- [[Home]] — project overview
