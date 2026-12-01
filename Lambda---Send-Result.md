# Lambda: Send Result (`backend/result`)

**Status: Implemented** as the `result` module (`backend/result/`, entry point `handler.lambda_handler`). The module `README.md` is the detailed reference; this page summarizes it. See [[Lambdas]] for the index.

## Purpose

The pipeline's single delivery point to the browser. Triggered by the result SQS queue ([[Lambda - Paint]] sends `PAINTED` when the painted image is ready and `FAILED` on failure; [[Lambda - Bedrock Generation]] sends `COMPLETED`). A job therefore produces two pushes: the painted image first (`PAINTED`), so the user does not wait for Bedrock, then the colour list (`COMPLETED`). For a `PAINTED` message it only presigns the painted image. For a completed job it enriches the Bedrock colour list with the nearest **Vallejo paints**, groups colours that resolve to the same paint (with a `quantity`), creates presigned download URLs, and pushes the outcome to the client over the API Gateway WebSocket management API.

**Design rule (unchanged from the earlier design)**: this Lambda is not a source of truth. It **never writes DynamoDB** — the producing Lambdas write `jobStatus` first. The earlier design had it clear `connectionId` on `GoneException`; the code does not (a gone connection is logged and the message acknowledged).

## Flow

1. `parse_message`: `Records[0].body` must be a JSON object with non-blank string `jobId` and `status` (one of `PAINTED`, `COMPLETED`, `FAILED`); an optional string `message` is the failure reason. Anything else, including any other status: `ValueError` (DLQ). Only the first record of a batch is processed (use batch size 1).
2. `get_connection_id`: `GetItem` (default, eventually consistent read) on the jobs table. Unknown job: `ValueError` (DLQ). No `connectionId` (client never connected or already disconnected): warning, **message acknowledged, result dropped** — there is no other delivery path.
3. For `status == PAINTED` (image ready): `generate_image_url` creates a presigned GET URL (1 hour) for `image_0.png` only (`imageUrl`). `result.json` and `result_vallejo.json` are not read or written. S3 `ClientError` while presigning: logged at stage `presign` and re-raised (SQS retry). The queue is a standard queue, so `PAINTED` can arrive twice or after `COMPLETED`; the client ignores such late messages.
4. For `status == COMPLETED`:
   - `store_vallejo_result`: reads `painted_images/<jobId>/result.json` from `PAINT_BUCKET_NAME`, runs `find_vallejo_colors`, writes `painted_images/<jobId>/result_vallejo.json` (the original is left untouched, so redelivery is safe).
   - `generate_result_urls`: presigned GET URLs valid for 1 hour for `result_vallejo.json` (`resultUrl`) and `image_0.png` (`imageUrl`).
   - Invalid result data (`ValueError`, e.g. bad hex, non-string `detail`, malformed palette): the client receives `{"jobId", "status": "FAILED", "message": "Result failed: ValueError"}` and the SQS message is acknowledged (a retry cannot fix bad data).
   - S3 `ClientError`: re-raised so SQS retries or routes the message to the DLQ.
5. For `FAILED`, the message is `{"jobId", "status"}` plus the optional failure `message` from the queue body, forwarded unchanged.
6. `send_to_connection`: `post_to_connection` on the management endpoint. HTTP 410 (`GoneException`): returns false, logged, acknowledged. Other `ClientError`: re-raised.

A missing environment variable raises `KeyError`, which propagates unchanged so the deployment problem stays visible.

## Vallejo colour matching

`vallejo/vallejo_colors.csv` in `STATIC_BUCKET_NAME` (columns `reference,Color,name,r,g,b,hex`, parsed once per warm container) is searched for each entry of `colors`: the palette row with the smallest squared Euclidean RGB distance to the entry's `paint` hex (`RRGGBB` or `#RRGGBB`) becomes `vallejo_color`. Entries that resolve to the same palette row (same `vallejo_color.reference`, not the same input hex) are merged: `detail` joins the members' details with `", "`, `quantity` is the member count, and `paint`/`vallejo_color` come from the first member. Groups keep the order of first appearance; other top-level keys of `result.json` are preserved.

```json
{
  "colors": [
    {
      "detail": "helmet trim, chest armor",
      "quantity": 2,
      "paint": "2E4A6B",
      "vallejo_color": { "reference": "70.741", "Color": "70.741", "name": "Cam. Black Green",
                         "r": 42, "g": 45, "b": 40, "hex": "#2A2D28" }
    }
  ]
}
```

## Messages

Input (`RESULT_QUEUE_URL`): `{"jobId": "<uuid>", "status": "PAINTED"}`, `{"jobId": "<uuid>", "status": "COMPLETED"}` or `{"jobId": "<uuid>", "status": "FAILED", "message": "<reason>"}` (for example `Painting failed: <ExceptionClassName>`).

WebSocket output: `{"jobId", "status": "PAINTED", "imageUrl"}` (image only, sent first); `{"jobId", "status": "COMPLETED", "resultUrl", "imageUrl"}`; for `FAILED` `{"jobId", "status", "message"?}` — see [[API Contract]].

## Environment variables

| Variable | Description |
|---|---|
| `PAINT_BUCKET_NAME` | Bucket with `painted_images/<jobId>/result.json` and `image_0.png`; `result_vallejo.json` is written here |
| `STATIC_BUCKET_NAME` | Bucket with `vallejo/vallejo_colors.csv` |
| `JOBS_TABLE_NAME` | DynamoDB jobs table (read for `connectionId`) |
| `VITE_WS_BASE_URL` | The WebSocket base URL shared with the frontend (`wss://<api-id>.execute-api.<region>.amazonaws.com/<stage>`); the Lambda converts it to the `https://` management endpoint |

The queue URL is not an environment variable of this Lambda (it is the trigger). The earlier design's `WEBSOCKET_API_ENDPOINT` does not exist.

## IAM and deployment

The module README has an example policy: `sqs:ReceiveMessage/DeleteMessage/GetQueueAttributes` on the result queue, `dynamodb:GetItem`, `s3:GetObject` on `vallejo/*` of the static bucket, `s3:GetObject`/`PutObject` on `painted_images/*` of the paint bucket (the presigned URLs inherit the `GetObject` permission — without it they return 403), `execute-api:ManageConnections` on `<ws-api-id>/<stage>/POST/@connections/*`, CloudWatch Logs. Function name from `RESULT_FUNCTION_NAME`; deployed by `deploy_result_lambda.yml` ([[CI-CD]]).

## Testing

From `backend/result/`: `pip install -r requirements.txt -r requirements-dev.txt`, then `python -m pytest tests/ -v`.

## Related Pages

- [[Lambda - Bedrock Generation]] — sends `COMPLETED`
- [[Lambda - Paint]] — sends `PAINTED` (image ready) and `FAILED`
- [[Lambda - WebSocket Connect]] / [[Lambda - WebSocket Disconnect]] — write and clear the `connectionId` this Lambda reads
- [[SQS Queue Specification]] — the result queue
- [[S3 Bucket Specification]] — result files and presigned URLs
- [[Data Model]] — the `connectionId` attribute
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
