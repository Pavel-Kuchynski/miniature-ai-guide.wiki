# Lambda: WebSocket `$disconnect` Route Handler

**Status: Planned** — not yet built. See [[Lambdas]] for the full Lambda index and [[High Level Design]] §2/§4 for current design detail on this component.

## Purpose (per [[High Level Design]])

Backs the WebSocket API's `$disconnect` route. Clears/nulls the `connectionId` attribute on the associated DynamoDB job record when a connection closes normally. This is one of two `connectionId`-clearing paths — the other is `GoneException` handling in [[Lambda - PDF Generation]]; the DynamoDB TTL attribute is a backstop for any other staleness neither path catches.

*This page is a placeholder. Fill in with implementation-level detail (DynamoDB update shape, error handling) once this Lambda is built — mirror the structure of [[Lambda - Presigned URL]].*

## Related Pages

- [[Lambdas]] — Lambda function index
- [[Lambda - WebSocket Connect]] — the complementary connect path
- [[Lambda - PDF Generation]] — the other `connectionId`-clearing path (`GoneException`)
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[Home]] — project overview and current status
