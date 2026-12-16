# Lambda: WebSocket `$connect` Route Handler (`backend/open_connection`)

**Implemented.** The entry point is `handler.lambda_handler`. See [[Lambdas]] and the [module README](https://github.com/Pavel-Kuchynski/miniature-ai-guide/blob/main/backend/open_connection/README.md).

## Purpose

Backs the API Gateway WebSocket API's `$connect` route. It (1) authenticates the user by validating a Cognito **ID token** passed in the query string, (2) checks the job exists, and (3) stores the connection on the job's item so [[Lambda - Send Result]] knows where to push the result.

There is no separate Lambda authorizer: authentication happens inside this handler, and any non-200 response rejects the WebSocket handshake.

## Input

The browser opens `<VITE_WS_BASE_URL>?jobId=<jobId>&token=<ID token>&accessToken=<access token>` using both tokens from one Cognito session. API Gateway supplies `requestContext.connectionId`. See [[API Contract]].

## Flow and responses

Checks run in this order; the first failure is returned:

| # | Check | Response |
|---|---|---|
| 1 | `jobId` present and non-blank | 400 `{ "error": "InvalidRequest", "message": "jobId is required" }` |
| 2 | `connectionId` present and non-blank | 400 `{ "error": "InvalidRequest", "message": "Connection ID is required" }` |
| 3 | Required settings present | 500 on missing or blank configuration |
| 4 | Verify Cognito ID token | 401 on invalid credentials, 503 if the signing keys cannot be fetched |
| 5 | Attach the connection with one conditional `UpdateItem` | 200 on success, 404 on a failed condition, 500 on a database error |

The handler validates the RS256 signature, issuer, audience, expiry, `token_use` and `sub`. If the ID token contains `at_hash`, the accompanying access token must match. The JWKS request has a 5 s timeout.

The update sets `connectionId` and `connectedAt` only if `attribute_exists(jobId) AND userId = :userId`. The owner's Cognito `sub` comes from [[Lambda ‐ Upload Confirmation]]. Missing jobs and ownership mismatches return the same 404.

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `COGNITO_REGION` | yes | Region of the Cognito user pool |
| `COGNITO_USER_POOL_ID` | yes | User pool ID (not the app client ID) |
| `COGNITO_CLIENT_ID` | yes | Expected ID token audience |
| `JOBS_TABLE_NAME` | yes | DynamoDB jobs table ([[Data Model]]) |

## IAM and deployment

`WebSocketApiStack` grants `dynamodb:UpdateItem` on the jobs table and log writes. [[CI-CD]] deploys the Python 3.12 function with 256 MB and a 15 s Lambda timeout.

## Testing

From `backend/open_connection/`: `pip install -r requirements.txt`, then `python -m unittest discover -s tests`.

## Related Pages

- [[Lambda - WebSocket Disconnect]] — the complementary cleanup route
- [[Lambda - Send Result]] — reads `connectionId` to push the result
- [[Lambda ‐ Upload Confirmation]] — creates the job item that must exist before connecting
- [[Data Model]] — connection attributes (`connectionId`, `connectedAt`)
- [[API Contract]] — connect URL and message shapes
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
