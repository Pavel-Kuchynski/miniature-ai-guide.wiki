# Lambda: Bedrock Generation (`backend/bedrock`)

**Status: Implemented.** Entry point `handler.lambda_handler`. The module `README.md` is the detailed reference (public functions with their `Raises`, logging stages, example IAM policy); this page summarizes it. See [[Lambdas]] for the index.

## What changed from the earlier design

This page used to describe a planned Lambda that sent **four** reference images to Bedrock, produced a painting-plan JSON plus images in a separate output bucket under `<uuid>/`, wrote `plan.json`, retried 3 times with a 15-second delay, and handed off to a PDF Lambda through a `pdf_generate` queue. None of that is in the code. The implemented Lambda runs *after* [[Lambda - Paint]]: it analyses the **painted image** produced by OpenAI and extracts a colour list. There is no PDF step, no `pdf_generate` queue, no separate Bedrock output bucket and no 3×15 s retry loop.

## Purpose

Triggered by the guide-creation SQS queue after [[Lambda - Paint]] has stored `painted_images/<jobId>/image_0.png`. It sends that image and a prompt to Amazon Bedrock (Converse API), validates the JSON the model returns, stores it as `result.json` next to the image, notifies the result queue and moves the job from `PAINTED` to `COMPLETED`.

## Flow

1. Parse `jobId` from the single SQS record. Invalid input raises `ValueError`.
2. Read the job with a consistent `GetItem`. If the job is already `COMPLETED`, resend the completion notification and return. A missing job or any other status besides `PAINTED` raises `ValueError`.
3. If `result.json` exists, skip to step 4. Otherwise run `_process_painted_image`.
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
| Invalid event, unknown job or unexpected state | Raises `ValueError`. |
| Missing configuration, failed status read or failed result existence check | The error propagates for retry. |
| Processing error in step 3 other than `KeyError` | Attempts a conditional update to `FAILED` and sends `Guide generation failed: <ExceptionClassName>` on the result queue. A failed report is logged. The handler returns normally. |
| Completion notification or `COMPLETED` write fails | Raises for retry. The stored result lets the next invocation skip the model call. |

After three unsuccessful receives, SQS moves the message to the guide-creation DLQ. See [[SQS Queue Specification]].

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `PAINT_BUCKET_NAME` | yes | Bucket with `painted_images/<jobId>/`; `result.json` is written here |
| `STATIC_BUCKET_NAME` | yes | Bucket holding `prompts/miniature-photo-to-rgb-prompt.md` |
| `JOBS_TABLE_NAME` | yes | DynamoDB jobs table |
| `RESULT_QUEUE_URL` | yes | Queue notified on completion or failure |
| `BEDROCK_MODEL_ID` | no | Model or inference profile id; must accept image input through Converse. Default `global.anthropic.claude-sonnet-4-6` |
| `BEDROCK_MAX_TOKENS` | no | Default `4096` |
| `BEDROCK_READ_TIMEOUT_SECONDS` | no | Bedrock client read timeout, default `300` |

Optional values that are blank count as unset; a non-integer or non-positive value raises `ValueError`. The guide-creation queue URL is not read here — it is the queue this Lambda is subscribed to, and [[Lambda - Paint]] sends to it as `GUIDE_CREATION_QUEUE_URL`.

## Timeouts and retries

`PipelineStack` sets a 900 s Lambda timeout. The Bedrock client allows two attempts including the initial call, with a default 300 s read timeout each. Two full reads leave 300 s for connections, retry backoff and other AWS calls. `FoundationStack` sets queue visibility to 1800 s.

## IAM and deployment

`PipelineStack` grants access to the paint bucket prefix, the static prompt, the jobs table, the Bedrock model and its inference profile, and CloudWatch Logs. The role consumes the guide-creation queue and sends to the result queue. [[CI-CD]] deploys the Python 3.12 function.

## Testing

From `backend/bedrock/`: `pip install -r requirements.txt -r requirements-dev.txt`, then `pytest` (uses `moto` for S3/DynamoDB and `MagicMock` for Bedrock).

## Related Pages

- [[Lambda - Paint]] — previous stage; sends the trigger message and stores `image_0.png`
- [[Lambda - Send Result]] — consumes `COMPLETED` and `FAILED` messages
- [[SQS Queue Specification]] — guide-creation and result queues
- [[S3 Bucket Specification]] — `painted_images/<jobId>/result.json`
- [[Data Model]] — `PAINTED`, `COMPLETED`, `FAILED`
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
