# Lambda: PDF Generation

**Status: Planned** — not yet built. See [[Lambdas]] for the full Lambda index and [[High Level Design]] §2/§3.2/§4 for current design detail on this component.

## Purpose (per [[High Level Design]])

Renders the validated JSON plan into a PDF painting guide and stores it in the output bucket; updates the DynamoDB job record's status/PDF location; on success, looks up the job's active WebSocket connection ID and pushes the presigned PDF GET URL to the frontend via `apigatewaymanagementapi:PostToConnection`. On pipeline failure (retries exhausted), the same push mechanism (invoked from the Step Functions `Catch` path rather than this Lambda) delivers the error instead.

If `PostToConnection` raises `GoneException` (connection already gone), the `connectionId` attribute is cleared/nulled on that job's DynamoDB record immediately as part of handling the exception — treated as a soft failure, not a job failure. The DynamoDB TTL attribute is a backstop for any other staleness, not the primary cleanup mechanism for the `GoneException` case (see [[Lambda - WebSocket Disconnect]] for the complementary cleanup path).

*This page is a placeholder. Fill in with implementation-level detail (PDF rendering library, S3 write shape, `PostToConnection` error handling) once this Lambda is built — mirror the structure of [[Lambda - Presigned URL]].*

## Related Pages

- [[Lambdas]] — Lambda function index
- [[Lambda - WebSocket Disconnect]] — the complementary `connectionId`-clearing path
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[Home]] — project overview and current status
