# Lambda: Periodic Cleanup (S3 lifecycle backstop)

**Status: Planned** — not yet built. See [[Lambdas]] for the full Lambda index and [[High Level Design]] §2/§4 for current design detail on this component.

## Purpose (per [[High Level Design]])

Runs on an EventBridge schedule to catch any `uploads/` objects the S3 Lifecycle rule misses (clock skew, rule misconfiguration, objects written just before a rule change). Backstop only — the primary expiry mechanism is the S3 Lifecycle policy itself.

*This page is a placeholder. Fill in with implementation-level detail (schedule expression, deletion logic, IAM role) once this Lambda is built — mirror the structure of [[Lambda - Presigned URL]].*

## Related Pages

- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[Home]] — project overview and current status
