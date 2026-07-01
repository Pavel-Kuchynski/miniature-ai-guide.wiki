# Lambda: Start Job

**Status: Planned** — not yet built. See [[Lambdas]] for the full Lambda index and [[High Level Design]] §2/§3.2/§4 for current design detail on this component.

## Purpose (per [[High Level Design]])

Receives the generation request (referencing the `uploads/<uuid>/` prefix from the upload flow), looks up the UUID in DynamoDB to resolve image URLs, validates all 4 images are present in S3, and starts a Step Functions execution. Consumes the UUID prefix produced by [[Lambda - Presigned URL]] — this Lambda is the first downstream reader of that prefix.

*This page is a placeholder. Fill in with implementation-level detail (handler entry point, env vars, error responses, IAM role) once this Lambda is built — mirror the structure of [[Lambda - Presigned URL]].*

## Related Pages

- [[Lambda - Presigned URL]] — the implemented Lambda whose UUID prefix this Lambda consumes
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[Home]] — project overview and current status
