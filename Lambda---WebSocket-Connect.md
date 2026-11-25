# Lambda: WebSocket `$connect` Route Handler (`backend/open_connection`)

**Status: Implemented.** Entry point `handler.lambda_handler`. See [[Lambdas]] for the index. The module `README.md` has the full event payload and JWT-validation detail; this page summarizes it and corrects points where the README and the code differ.

## Purpose

Backs the API Gateway WebSocket API's `$connect` route. It (1) authenticates the user by validating a Cognito **ID token** passed in the query string, (2) checks the job exists, and (3) stores the connection on the job's item so [[Lambda - Send Result]] knows where to push the result.

There is no separate Lambda authorizer: authentication happens inside this handler, and any non-200 response rejects the WebSocket handshake.

## Input

The browser connects to `wss://<api-id>.execute-api.<region>.amazonaws.com/<stage>?jobId=<jobId>&token=<Cognito ID token>` (see [[API Contract]]). The handler reads `queryStringParameters.jobId`, `queryStringParameters.token` and `requestContext.connectionId`.

## Flow and responses

Checks run in this order; the first failure is returned:

| # | Check | Response |
|---|---|---|
| 1 | `jobId` present and non-blank | 400 `{ "error": "InvalidRequest", "message": "jobId is required" }` |
| 2 | `connectionId` present and non-blank | 400 `{ "error": "InvalidRequest", "message": "Connection ID is required" }` |
| 3 | JWT valid (see below) | 401 `{ "error": "Unauthorized", "message": "Invalid or missing JWT token" }` |
| 4 | `JOBS_TABLE_NAME` set | 500 `{ "error": "ServerConfiguration", "message": "Failed to initialize handler" }` |
| 5 | `GetItem` on the jobs table succeeds | 500 `{ "error": "DatabaseError", "message": "Failed to query JOBS table" }` on `ClientError` |
| 6 | Item exists | 404 `{ "error": "NotFound", "message": "jobId does not exist" }` |
| 7 | `UpdateItem` stores the connection | 500 `{ "error": "DatabaseError", "message": "Failed to store connection" }` on `ClientError`; otherwise 200 `{ "message": "Connection established successfully" }` |

**JWT validation** (`python-jose`): the signing key is looked up by the token's `kid` in the user pool's public JWKS (`https://cognito-idp.<COGNITO_REGION>.amazonaws.com/<COGNITO_USER_POOL_ID>/.well-known/jwks.json`, fetched with a 5 s timeout and cached in memory for 1 hour); RS256 signature; `iss` must equal the user pool issuer; `token_use` must be `id`; `exp` must be in the future; `sub` must be non-empty. Audience and `at_hash` are deliberately **not** verified. A missing `COGNITO_REGION` or `COGNITO_USER_POOL_ID` is also reported as 401 (not 500).

**What is written** (`UpdateItem`, no `ConditionExpression`): `connectionId`, `connectedAt` (epoch seconds), `userId` (the `sub` claim), `email` (claim or empty string). Because the existence check (step 5) and the write (step 7) are separate calls and the write is unconditional, a job item deleted in between (for example by TTL expiry) would be recreated as a partial item. A WebSocket connection is expected to be opened only after [[Lambda ‐ Upload Confirmation]] has succeeded; the frontend does exactly that.

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `COGNITO_REGION` | yes | Region of the Cognito user pool |
| `COGNITO_USER_POOL_ID` | yes | User pool ID (not the app client ID) |
| `JOBS_TABLE_NAME` | yes | DynamoDB jobs table ([[Data Model]]) |

The module README also lists `COGNITO_CLIENT_ID` as required; the handler never reads it (audience is not validated), so it has no effect. `AWS_REGION` is supplied by the Lambda runtime.

## IAM and deployment

`dynamodb:GetItem` and `dynamodb:UpdateItem` on the jobs table plus CloudWatch Logs (see `docs/IAM-PERMISSIONS-AMD-ROLES.md`). Dependencies: `boto3`, `python-jose[cryptography]`, `requests`; the deploy workflow installs them with plain `pip install -t` on the Ubuntu runner (unlike [[Lambda - Paint]], which pins the Lambda platform and Python version). Function name from `OPEN_CONNECTION_FUNCTION_NAME`. **The workflow's `paths` filter points at `backend/lambda_open_connection/**`, which does not exist** (the module is `backend/open_connection/`), so pushes to the module do not trigger a deploy — see [[CI-CD]].

## Testing

From `backend/open_connection/`: `pip install -r requirements.txt`, then `python -m unittest discover -s tests`.

## Related Pages

- [[Lambda - WebSocket Disconnect]] — the complementary cleanup route
- [[Lambda - Send Result]] — reads `connectionId` to push the result
- [[Lambda ‐ Upload Confirmation]] — creates the job item that must exist before connecting
- [[Data Model]] — attributes written here (`connectionId`, `connectedAt`, `userId`, `email`)
- [[API Contract]] — connect URL and message shapes
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
