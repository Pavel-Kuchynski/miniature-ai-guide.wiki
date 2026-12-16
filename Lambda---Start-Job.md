# Lambda: Start Job (`backend/start_job`)

**Status: Implemented.** Entry point `handler.lambda_handler`. See [[Lambdas]] for the index and [[Data Model]] for the status values it reads and writes.

## Purpose

Starts the generation pipeline for an uploaded job. It checks that the job is `UPLOADED` and that exactly one image is in S3, moves the job to `IN_PROGRESS` with a conditional write (optionally storing the user's free-text `instruction`), and hands the job to [[Lambda - Paint]] by sending `{"jobId": ...}` to the paint SQS queue. It is the first Lambda that *reads* the job item; the item is created by [[Lambda ‐ Upload Confirmation]]. Result delivery is asynchronous over WebSocket ([[Lambda - Send Result]]), not via this response.

## Trigger and contract

API Gateway HTTP API, `POST /jobs/{jobId}/instruction`, Cognito-authorized. `jobId` comes from `pathParameters` only. Optional JSON body:

```json
{ "instruction": "Paint the cloak red" }
```

An absent body, absent `instruction`, or blank `instruction` stores nothing; otherwise the trimmed text is saved in the job's `instruction` attribute in the same write that sets `IN_PROGRESS`, and [[Lambda - Paint]] prepends it to its prompt.

| Status | Body | When |
|---|---|---|
| 200 | `{ "jobId", "jobStatus": "IN_PROGRESS" }` | Job started and paint message sent |
| 400 | `{ "error": "InvalidRequest", "message": ... }` | `jobId is required`, `jobId must be a canonical UUID`, `Request body must be valid JSON`; `Request body must be a JSON object`; `instruction must be a string` |
| 401 | `Unauthorized` | Missing caller identity |
| 404 | `NotFound` | Missing job or owner mismatch |
| 409 | `{ "error": "Conflict", "message": "jobId is already in progress or completed" }` | Status is not `UPLOADED`, or a concurrent request started the job between the read and the conditional write (no second SQS message is sent) |
| 422 | `{ "error": "InvalidImageCount", "message": "Exactly 1 image is required for jobId <id>", "imageCount": N }` | Not exactly one image under `uploads/<jobId>/` |
| 500 | `{ "error": "InternalError", "message": <fixed text> }` | `Failed to check job status.`, `Failed to list uploaded images.`, `Failed to record job.`, `Failed to trigger guide creation.`, or a "Server misconfiguration: missing ..." text. Messages never include exception text. |

`ApiStack` configures HTTP API CORS for local development and the CloudFront origin.

## Flow

1. Read the caller’s identity, validate `jobId` as a canonical UUID and parse the optional instruction.
2. `get_owned_job_status` reads the item consistently. Missing or unowned jobs return 404. A status other than `UPLOADED` returns 409.
3. `list_uploaded_images`: paginated `ListObjectsV2` under `uploads/<jobId>/`, skipping zero-byte objects. Count must equal `EXPECTED_IMAGE_COUNT = 1` (the paint Lambda sends exactly one image to the model to keep cost down), else 422.
4. `update_job_item`: `UpdateItem` setting `jobStatus = IN_PROGRESS`, `updatedAt` (+ `instruction`), conditional on `jobStatus = UPLOADED` and ownership. `ConditionalCheckFailedException`: 409.
5. `trigger_guide_creation`: `SendMessage` to `PAINT_QUEUE_URL`, body `{"jobId": "<uuid>"}` — only the id is sent; the consumer reads everything else from DynamoDB and S3.
6. **If the SQS send fails** (or `PAINT_QUEUE_URL` is unset), the handler reverts the job to `UPLOADED` (`revert_job_item`, conditional on `IN_PROGRESS`, and removes the `instruction` this request stored) so the client can retry instead of getting 409 forever, then returns 500. If the revert itself fails it is only logged (`revert_status_error`) and the job stays `IN_PROGRESS`.

The earlier design wrote `FAILED` on a failed SQS send and also sent a progress message to a `result` queue from this Lambda. Neither happens in the code: the failure path is the revert to `UPLOADED`, and this Lambda sends nothing to the result queue.

## Environment variables

All required, read at call time; a missing one is logged and returns a 500.

| Variable | Description |
|---|---|
| `JOBS_TABLE_NAME` | DynamoDB jobs table |
| `UPLOAD_BUCKET_NAME` | Uploads bucket (`uploads/<jobId>/`) |
| `PAINT_QUEUE_URL` | SQS queue consumed by [[Lambda - Paint]] |

## IAM and deployment

`ApiStack` grants read and update access to the jobs table, listing under the uploads prefix, sending to the paint queue and writing logs. [[CI-CD]] deploys the Python 3.12 function with 256 MB and a 15 s timeout.

## Known gaps

- No idempotency keys. The conditional write prevents two concurrent requests from both starting the job, but a duplicate request after the job moved on simply gets 409.
- A job that is `IN_PROGRESS` with its paint message lost (for example a failed revert) has no automatic recovery.

## Testing

From `backend/start_job/`: `pip install -r requirements.txt -r requirements-dev.txt`, then `pytest`.

## Related Pages

- [[Lambda ‐ Upload Confirmation]] — creates the `UPLOADED` item this Lambda reads
- [[Lambda - Paint]] — consumer of the paint queue
- [[SQS Queue Specification]] — the paint queue
- [[Data Model]] — `jobStatus`, `instruction`
- [[API Contract]] — endpoint summary
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
