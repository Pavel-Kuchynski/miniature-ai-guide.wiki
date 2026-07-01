# Lambda: WebSocket `$connect` Route Handler

**Status: Planned** — not yet built. See [[Lambdas]] for the full Lambda index and [[High Level Design]] §2/§3.2/§4 for current design detail on this component.

## Purpose (per [[High Level Design]])

Backs the WebSocket API's `$connect` route. Acts as the Lambda authorizer validating the Cognito token (so only authenticated users can open a connection), and on success stores `{ connectionId, uuid/jobId }` in the DynamoDB jobs/correlation table.

*This page is a placeholder. Fill in with implementation-level detail (authorizer wiring, DynamoDB write shape, error handling) once this Lambda is built — mirror the structure of [[Lambda - Presigned URL]].*

## Related Pages

- [[Lambdas]] — Lambda function index
- [[Lambda - WebSocket Disconnect]] — the complementary cleanup path
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[Home]] — project overview and current status
