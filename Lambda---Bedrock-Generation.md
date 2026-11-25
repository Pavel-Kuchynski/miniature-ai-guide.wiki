# Lambda: Bedrock Generation (`backend/bedrock`)

**Status: Implemented.** Entry point `handler.lambda_handler`. The module `README.md` is the detailed reference (public functions with their `Raises`, logging stages, example IAM policy); this page summarizes it. See [[Lambdas]] for the index.

## What changed from the earlier design

This page used to describe a planned Lambda that sent **four** reference images to Bedrock, produced a painting-plan JSON plus images in a separate output bucket under `<uuid>/`, wrote `plan.json`, retried 3 times with a 15-second delay, and handed off to a PDF Lambda through a `pdf_generate` queue. None of that is in the code. The implemented Lambda runs *after* [[Lambda - Paint]]: it analyses the **painted image** produced by OpenAI and extracts a colour list. There is no PDF step, no `pdf_generate` queue, no separate Bedrock output bucket and no 3×15 s retry loop.

## Purpose

Triggered by SQS after [[Lambda - Paint]] has stored `painted_images/<jobId>/image_0.png`. It sends that image and a prompt to Amazon Bedrock (Converse API), validates the JSON the model returns, stores it as `result.json` next to the image, notifies the result queue and moves the job from `PAINTED` to `COMPLETED`.

## Flow

1. `parse_job_id` from `Records[0].body` (`{"jobId": "<uuid>"}`). Missing or invalid: `ValueError` (DLQ). Only the first record of a batch is processed, so use batch size 1.
2. `get_job_status` (consistent `GetItem`). Missing job or any status other than `PAINTED`: `ValueError` (DLQ). A DynamoDB error or unset `JOBS_TABLE_NAME` propagates.
3. `_process_painted_image`:
   - `download_painted_image_from_s3`: lists `painted_images/<jobId>/` in `PAINT_BUCKET_NAME`, considers only non-empty `.png` keys, and requires **exactly one** (`result.json` is ignored); `ValueError` otherwise.
   - `fetch_prompt_from_s3`: `prompts/miniature-photo-to-rgb-prompt.md` from `STATIC_BUCKET_NAME`.
   - `invoke_bedrock`: `bedrock-runtime` `converse` with the prompt text and the PNG bytes, `maxTokens` from `BEDROCK_MAX_TOKENS`. The raw reply is logged (stage `bedrock_response`) before validation.
   - `parse_model_output`: tolerates a surrounding markdown code fence, then requires `{"colors": [{"detail": "<name>", "paint": "<RRGGBB>"}, ...]}` — non-empty list, non-empty `detail`, uppercase 6-digit hex without `#`.
   - `upload_result_to_s3`: writes the validated document to `painted_images/<jobId>/result.json` (`application/json`).
4. `notify_result`: `SendMessage` to `RESULT_QUEUE_URL`, body `{"jobId": "<uuid>", "status": "COMPLETED"}`.
5. `update_job_status(COMPLETED)`: conditional on `jobStatus = PAINTED`.

The result notification is sent **before** the `COMPLETED` write; this order is intentional (see the module README).

## Failure handling

| Situation | Behavior |
|---|---|
| Invalid event, unknown job, job not `PAINTED` | `ValueError` — message goes to the DLQ |
| Any error inside step 3 (S3, prompt, Bedrock, validation, upload) | Logged (`bedrock_error`); job set to `FAILED` (conditional on `PAINTED`); handler returns without raising. **No message is sent to the result queue**, so the client is not told that generation failed. |
| Result notification fails | Logged (`notify_error`); handler returns; job stays `PAINTED`; `COMPLETED` is not written |
| `COMPLETED` write fails | Logged; handler returns; the client was already notified |

Because failures of the Bedrock step are only recorded in DynamoDB and logs, the frontend waits on the WebSocket until the user gives up (unlike a failure in [[Lambda - Paint]], which is reported through the result queue).

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `PAINT_BUCKET_NAME` | yes | Bucket with `painted_images/<jobId>/`; `result.json` is written here |
| `STATIC_BUCKET_NAME` | yes | Bucket holding `prompts/miniature-photo-to-rgb-prompt.md` |
| `JOBS_TABLE_NAME` | yes | DynamoDB jobs table |
| `RESULT_QUEUE_URL` | yes | Queue notified on completion |
| `BEDROCK_MODEL_ID` | no | Model or inference profile id; must accept image input through Converse. Default `global.anthropic.claude-sonnet-4-6` |
| `BEDROCK_MAX_TOKENS` | no | Default `4096` |
| `BEDROCK_READ_TIMEOUT_SECONDS` | no | Bedrock client read timeout, default `300` |

Optional values that are blank count as unset; a non-integer or non-positive value raises `ValueError`. The guide-creation queue URL is not read here — it is the queue this Lambda is subscribed to, and [[Lambda - Paint]] sends to it as `GUIDE_CREATION_QUEUE_URL`.

## Timeouts and retries

The Bedrock client makes at most 2 attempts (`BEDROCK_MAX_ATTEMPTS`, standard retry mode, initial call included), each with a read timeout of `BEDROCK_READ_TIMEOUT_SECONDS`. Worst case for one call is about 2 × 300 = 600 s plus S3, SQS and DynamoDB time. The Lambda timeout (set outside the repo) must exceed this with margin (the README says 660 s or more, at most the 900 s Lambda maximum), and the SQS visibility timeout must exceed the Lambda timeout.

## IAM and deployment

Example role is in the module README: `s3:ListBucket`/`GetObject`/`PutObject` on `painted_images/*` of the paint bucket, `s3:GetObject` on the prompt, `dynamodb:GetItem`/`UpdateItem`, `sqs:Receive/Delete/GetQueueAttributes` on the trigger queue, `sqs:SendMessage` on the result queue, `bedrock:InvokeModel` (including the foundation-model ARNs a `global.` inference profile routes to), CloudWatch Logs. Runtime Python 3.12, function name from `BEDROCK_FUNCTION_NAME`; deployed by `deploy_bedrock_lambda.yml` ([[CI-CD]]).

## Testing

From `backend/bedrock/`: `pip install -r requirements.txt -r requirements-dev.txt`, then `pytest` (uses `moto` for S3/DynamoDB and `MagicMock` for Bedrock).

## Related Pages

- [[Lambda - Paint]] — previous stage; sends the trigger message and stores `image_0.png`
- [[Lambda - Send Result]] — consumes the `COMPLETED` message
- [[SQS Queue Specification]] — guide-creation and result queues
- [[S3 Bucket Specification]] — `painted_images/<jobId>/result.json`
- [[Data Model]] — `PAINTED`, `COMPLETED`, `FAILED`
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
