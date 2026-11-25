# Lambda: WebSocket `$disconnect` Route Handler (`backend/close_connection`)

**Status: Implemented.** Entry point `handler.lambda_handler`. See [[Lambdas]] for the index.

## Purpose

Backs the API Gateway WebSocket API's `$disconnect` route. When a client disconnects it finds the job that owns the connection and removes the connection metadata from that job's item. It does not authenticate (API Gateway ignores the response of `$disconnect` anyway) and does not touch `jobStatus`.

## Flow

1. Read `requestContext.connectionId`. Missing or empty: 400 `{ "error": "InvalidRequest", "message": "connectionId is required" }`.
2. `JOBS_TABLE_NAME` must be set, else 500 `{ "error": "ServerConfiguration", "message": "Failed to initialize handler" }`.
3. `Query` the **`connectionId-index` global secondary index** (partition key `connectionId`) to find the job. No item, more than one item, or an item without `jobId`: 404 `{ "error": "NotFound", "message": "No active job found for this connection" }`. A DynamoDB `ClientError`: 500 `{ "error": "DatabaseError", "message": "Failed to query jobs table" }`.
4. `UpdateItem` on the job: `REMOVE connectionId, connectedAt` with `ConditionExpression: attribute_exists(jobId)`. If the condition fails the handler returns **400** `{ "error": "NotFound", "message": "Job not found" }` (status and error name do not match each other); any other `ClientError`: 500 `{ "error": "DatabaseError", "message": "Failed to remove connection" }`.
5. Success: 200 `{ "message": "Connection closed successfully" }`.

Only `connectionId` and `connectedAt` are removed. `userId` and `email`, written at connect time by [[Lambda - WebSocket Connect]], stay on the item until it expires (TTL) — see [[Data Model]].

## Why a GSI is needed

`$disconnect` events carry only the `connectionId` (no query string), so the handler cannot read the `jobId` from the event. The earlier design assumed the `jobId` could be propagated through the connection context and that no GSI would be needed; the implemented solution is the `connectionId-index` GSI instead. The table must have this index or step 3 fails with a 500.

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `JOBS_TABLE_NAME` | yes | DynamoDB jobs table with the `connectionId-index` GSI |

## IAM and deployment

`dynamodb:GetItem`, `dynamodb:UpdateItem` and `dynamodb:Query` on the jobs table **and on `<table-arn>/index/*`** (as in `docs/IAM-PERMISSIONS-AMD-ROLES.md`). The module README lists only `UpdateItem`, which is not enough for the `Query`. Per the README: region `eu-central-1`, Python 3.12, 128 MB, 10 s timeout. Deployed by `deploy_close_connection.yml` (function name from `CLOSE_CONNECTION_FUNCTION_NAME`; see [[CI-CD]]).

## Testing

From `backend/close_connection/`: `pip install -r requirements.txt`, then `python -m unittest discover -s tests`.

## Related Pages

- [[Lambda - WebSocket Connect]] — the complementary connect route; writes the attributes removed here
- [[Lambda - Send Result]] — reads `connectionId`; a result for a job with no `connectionId` is dropped with a warning
- [[Data Model]] — the `connectionId-index` GSI
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
