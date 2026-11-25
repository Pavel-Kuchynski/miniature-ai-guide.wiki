# Lambda: Paint (`backend/paint`)

**Status: Implemented.** Entry point `handler.lambda_handler`. The module `README.md` is the detailed reference (public functions with their `Raises`, key-cache behaviour, packaging); this page summarizes it. See [[Lambdas]] for the index.

## Purpose

Generates the painted version of the reference image with OpenAI and stores it in S3. Triggered by SQS ([[Lambda - Start Job]] sends `{"jobId": "<uuid>"}` to the paint queue). On success it moves the job to `PAINTED` and notifies the guide-creation queue that [[Lambda - Bedrock Generation]] consumes.

## Flow

1. `parse_job_id` reads `jobId` from `Records[0].body`. Missing or invalid: `ValueError` (the message goes to the dead-letter queue, if one is configured). Only the **first record** of a batch is processed, so the event source mapping must use batch size 1.
2. `get_job`: one `GetItem` with `ConsistentRead` returning `jobStatus` and the optional `instruction`. No item: `ValueError` (DLQ). Status other than `IN_PROGRESS`: `ValueError` (DLQ). An unknown stored status also raises `ValueError`.
3. `download_reference_image`: lists `uploads/<jobId>/` in `UPLOAD_BUCKET_NAME`, skips zero-byte objects, downloads only the first key in lexicographic order (extra objects are ignored with a warning), `ValueError` if none.
4. `fetch_prompt_from_s3`: reads `prompts/paint_images_prompt.txt` from `STATIC_BUCKET_NAME`. With an `instruction` the prompt becomes `Instruction: <instruction> + Prompt: <prompt>`.
5. `generate_painted_images`: OpenAI `images.edit`. The reference image is first downscaled so its longer side is at most 1024 px (aspect ratio kept, never upscaled), EXIF-rotated and re-encoded as PNG; request: `n=1`, `output_format="png"`, `quality="medium"`. Exactly one image must come back (`REQUESTED_OUTPUT_COUNT = 1`), otherwise `ValueError`.
6. `upload_painted_images`: for each image the Lambda signs a presigned PUT URL (5-minute expiry, `Content-Type: image/png`) for `painted_images/<jobId>/image_<n>.png` in `PAINT_BUCKET_NAME` and uploads the bytes to it with `urllib` (60 s timeout). With one image the key is `painted_images/<jobId>/image_0.png`.
7. `update_job_status(PAINTED)`: conditional on `jobStatus = IN_PROGRESS`.
8. `notify_guide_creation`: `SendMessage` to `GUIDE_CREATION_QUEUE_URL`, body `{"jobId": "<uuid>"}`.

**OpenAI key**: read from Secrets Manager (JSON secret with an `OPENAI_API_KEY` field), cached in memory per secret name for 300 s. If OpenAI answers `AuthenticationError` or `PermissionDeniedError`, the key is re-read bypassing the cache and the request is retried **once**. The client uses a 120 s timeout and 2 SDK retries (worst case about 6 minutes plus backoff, so the Lambda timeout must be larger — set in infrastructure, not in the repo).

## Failure handling

- Any exception in steps 3–6: the job is set to `FAILED` (conditional on `IN_PROGRESS`), then `{"jobId", "status": "FAILED", "message": "Painting failed: <ExceptionClassName>"}` is sent to `RESULT_QUEUE_URL` (class name only — raw messages can echo secrets), and the handler **returns without raising** (the SQS message is consumed). Failed writes or sends here are logged and swallowed.
- If the `PAINTED` write fails, the error is logged, no notification is sent, the job is **not** set to `FAILED`, and the handler returns (the job stays `IN_PROGRESS`; the client is not notified).
- If the guide-creation notification fails, the error is logged and the handler returns (the job stays `PAINTED`; nothing downstream runs and the client is not notified).

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `UPLOAD_BUCKET_NAME` | yes | Uploads bucket (`uploads/<jobId>/`) |
| `STATIC_BUCKET_NAME` | yes | Bucket holding `prompts/paint_images_prompt.txt` |
| `PAINT_BUCKET_NAME` | yes | Bucket for `painted_images/<jobId>/…` |
| `JOBS_TABLE_NAME` | yes | DynamoDB jobs table |
| `GUIDE_CREATION_QUEUE_URL` | yes | Queue notified on success (consumed by [[Lambda - Bedrock Generation]]) |
| `RESULT_QUEUE_URL` | yes | Queue that receives the `FAILED` message |
| `OPENAI_API_KEY_SECRET_NAME` | no | Secrets Manager secret id, default `miniature-guide/openai/api-key` |
| `OPENAI_MODEL` | no | Image model, default `gpt-image-1` |

The paint queue URL is **not** an environment variable of this Lambda: the SQS trigger is wired in infrastructure. The OpenAI key is **not** an environment variable either (earlier drafts of this page said `OPENAI_API_KEY`). Dependencies: `boto3`, `openai`, `pydantic`, `pydantic-core`, `Pillow` (native wheels; the deploy workflow packages for `manylinux2014_x86_64`, CPython 3.12 and verifies the extensions are present).

## IAM and deployment

Needs `s3:ListBucket`/`s3:GetObject` on the uploads bucket, `s3:GetObject` on the static prompt, `s3:PutObject` on `painted_images/*` of the paint bucket (the presigned PUT inherits the role's permission), `dynamodb:GetItem`/`UpdateItem` on the jobs table, `sqs:ReceiveMessage`/`DeleteMessage`/`GetQueueAttributes` on the paint queue, `sqs:SendMessage` on the guide-creation and result queues, `secretsmanager:GetSecretValue` on the OpenAI secret, and CloudWatch Logs (derived from the code; no policy for this Lambda is in the repo). Region `eu-central-1`, runtime Python 3.12, function name from `PAINT_FUNCTION_NAME`; deployed by `deploy_paint_lambda.yml` ([[CI-CD]]).

## Testing

From `backend/paint/`: `pip install -r requirements.txt -r requirements-dev.txt`, then `pytest`. The tests are plain pytest classes, so `python -m unittest` collects nothing.

## Related Pages

- [[Lambda - Start Job]] — producer of the paint queue message
- [[Lambda - Bedrock Generation]] — next stage, consumes the guide-creation queue
- [[Lambda - Send Result]] — relays the `FAILED` message to the client
- [[SQS Queue Specification]] — queue overview
- [[S3 Bucket Specification]] — `painted_images/<jobId>/image_0.png`
- [[Data Model]] — `PAINTED` and `FAILED`
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
