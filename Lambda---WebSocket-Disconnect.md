# Lambda: WebSocket `$disconnect` Route Handler (`backend/close_connection`)

**Status: Implemented.** Entry point `handler.lambda_handler`. See [[Lambdas]] for the index.

## Purpose

Backs the API Gateway WebSocket API's `$disconnect` route. When a client disconnects it finds the job that owns the connection and removes the connection metadata from that job's item. It does not authenticate (API Gateway ignores the response of `$disconnect` anyway) and does not touch `jobStatus`.

## Flow

1. Read `requestContext.connectionId`. Missing or empty: 400 `{ "error": "InvalidRequest", "message": "connectionId is required" }`.
2. `JOBS_TABLE_NAME` must be set, else 500 `{ "error": "ServerConfiguration", "message": "Failed to initialize handler" }`.
3. Query `connectionId-index` for the job. No matching item returns 200. Multiple matches, a missing job key or a DynamoDB error return 500.
4. Remove `connectionId` and `connectedAt` only if the stored connection still matches. A stale disconnect leaves a newer connection intact and returns 200. Other update errors return 500.

The job retains the `userId` set by [[Lambda ‐ Upload Confirmation]]. See [[Data Model]].

## Why a GSI is needed

`$disconnect` events carry only the `connectionId` (no query string), so the handler cannot read the `jobId` from the event. The earlier design assumed the `jobId` could be propagated through the connection context and that no GSI would be needed; the implemented solution is the `connectionId-index` GSI instead. The table must have this index or step 3 fails with a 500.

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `JOBS_TABLE_NAME` | yes | DynamoDB jobs table with the `connectionId-index` GSI |

## IAM and deployment

`WebSocketApiStack` grants `dynamodb:Query` on `connectionId-index`, `dynamodb:UpdateItem` on the table and log writes. [[CI-CD]] deploys the Python 3.12 function with 256 MB and a 15 s timeout.

## Testing

From `backend/close_connection/`: `pip install -r requirements.txt`, then `python -m unittest discover -s tests`.

## Related Pages

- [[Lambda - WebSocket Connect]] — the complementary connect route; writes the attributes removed here
- [[Lambda - Send Result]] — reads `connectionId`; a result for a job with no `connectionId` is dropped with a warning
- [[Data Model]] — the `connectionId-index` GSI
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
