# Lambda: Upload Confirmation (`backend/upload-confirmation`)

**Status: Implemented.** Entry point `handler.lambda_handler`. See [[Lambdas]] for the index.

## Purpose

Called by the frontend after the browser has `PUT` the reference image to S3 (against the URL issued by [[Lambda - Presigned URL]]). This Lambda is the **only writer that creates a job item** in the DynamoDB jobs table ([[Data Model]]). It does not trust the frontend's report: it lists S3 itself and refuses to create the job unless exactly one image is present. It does not start generation and does not open the WebSocket — both are separate, frontend-driven steps ([[Lambda - WebSocket Connect]], [[Lambda - Start Job]]).

## Trigger and contract

API Gateway REST, `PUT /jobs` (the frontend calls `PUT {VITE_API_BASE_URL}/jobs`; the module README says `PUT /job`, which does not match the client), Cognito-authorized. Body:

```json
{ "jobId": "<uuid>" }
```

`jobId` is resolved in this order: top-level `jobId` on the event, then `queryStringParameters.jobId`, then the JSON body (base64-decoded when `isBase64Encoded`). Blank or non-string values are rejected. The value is trimmed and is **not** validated as a UUID.

| Status | Body | When |
|---|---|---|
| 201 | `{ "jobId", "jobStatus": "UPLOADED" }` | Job created |
| 200 | `{ "jobId", "jobStatus": "UPLOADED" }` | Duplicate confirmation; existing item left unchanged |
| 400 | `{ "error": "InvalidRequest", "message": "jobId is required" }` | Missing or blank `jobId` |
| 422 | `{ "error": "MissingImages", "message": "Expected 1 image, found N", "imageCount": N }` | Not exactly one image under `uploads/<jobId>/` |
| 500 | `{ "error": "InternalError", "message": "..." }` | `Failed to list uploaded images.`, `Failed to record job.`, `Failed to record job due to race condition.`, or a missing-configuration message |

Responses carry only `Content-Type: application/json` — no CORS headers (unlike [[Lambda - Presigned URL]]), so browser access depends on the API Gateway CORS configuration (Needs verification). Note the duplicate (200) response always reports `"UPLOADED"`, even if the job has since moved on, because the body is built from a constant, not from the existing item.

## Behavior

1. `parse_job_id`.
2. `list_uploaded_images`: paginated `ListObjectsV2` on `UPLOAD_BUCKET_NAME` under `uploads/<jobId>/`; zero-byte objects and the prefix key itself are excluded; returns `s3://<bucket>/<key>` URLs sorted by key. The count must equal `EXPECTED_IMAGE_COUNT = 1`.
3. `put_job_item`: `PutItem` with `ConditionExpression: attribute_not_exists(jobId)`. On `ConditionalCheckFailedException` it does a consistent `GetItem` and returns the existing item (`created = False`); if that finds nothing it raises `RuntimeError` (reported as a 500).

Item written (see [[Data Model]]): `jobId`, `imageUrls` (list of `s3://` URLs), `jobStatus = "UPLOADED"`, `createdAt` and `updatedAt` (same ISO-8601 UTC string), `ttl` (epoch seconds, now + 7 days). No `connectionId` or `instruction` at this point (left absent, not null).

## Environment variables

| Variable | Description |
|---|---|
| `UPLOAD_BUCKET_NAME` | Uploads bucket (see [[S3 Bucket Specification]]) |
| `JOBS_TABLE_NAME` | DynamoDB jobs table |

Both are required. A missing variable is caught and returned as a `500 InternalError` with a "Server misconfiguration" message.

## IAM and deployment

Per `docs/IAM-PERMISSIONS-AMD-ROLES.md` in the main repo: `s3:ListBucket` on the uploads bucket, `dynamodb:PutItem` and `dynamodb:GetItem` on the jobs table, CloudWatch Logs. Deployed by `deploy_upload_confirmation.yml` (function name from `UPLOAD_CONFIRMATION_FUNCTION_NAME`; see [[CI-CD]]). Runtime Python 3.12.

## Testing

From `backend/upload-confirmation/`: `pip install -r requirements.txt -r requirements-dev.txt`, then `pytest`.

## Related Pages

- [[Lambda - Presigned URL]] — issues the upload URL and the `jobId`
- [[Lambda - WebSocket Connect]] — the frontend opens the WebSocket after this call succeeds; `$connect` rejects unknown jobs with 404
- [[Lambda - Start Job]] — next step; requires the item this Lambda creates (`UPLOADED`)
- [[Data Model]] — the item and status values
- [[API Contract]] — endpoint summary
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
