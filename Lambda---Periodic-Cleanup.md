# Lambda: Periodic Cleanup (S3 lifecycle backstop)

**Status: Planned** — not yet built. See [[Lambdas]] for the full Lambda index and [[High Level Design]] §2/§4 for current design detail on this component.

## Purpose (per [[High Level Design]])

Runs on an EventBridge schedule to catch any `uploads/` objects the S3 Lifecycle rule misses (clock skew, rule misconfiguration, objects written just before a rule change). Backstop only — the primary expiry mechanism is the S3 Lifecycle policy itself. Cleans up objects written by [[Lambda - Presigned URL]] under `uploads/<uuid>/`.

*This page is a placeholder. Fill in with implementation-level detail (schedule expression, deletion logic, IAM role) once this Lambda is built — mirror the structure of [[Lambda - Presigned URL]].*

## Related Pages

- [[Lambda - Presigned URL]] — the implemented Lambda whose uploaded objects this backstop cleans up
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[S3 Bucket Specification]] — the uploads bucket's 24h lifecycle policy this Lambda backstops
- [[Home]] — project overview and current status
