# SQS Queue Specification

[FoundationStack](https://github.com/Pavel-Kuchynski/miniature-ai-guide/blob/main/infra/foundation_stack.py) creates three standard queues and one dead-letter queue (DLQ) for each. [PipelineStack](https://github.com/Pavel-Kuchynski/miniature-ai-guide/blob/main/infra/pipeline_stack.py) connects each source queue to its consumer. See [[Lambdas]] and [[Data Model]].

## 1. Overview

Only producers need queue URLs. Consumer Lambda functions receive one SQS record per invocation.

| Queue (role) | Producer(s) | Consumer | Message body |
|---|---|---|---|
| **Paint queue** | [[Lambda - Start Job]] (`PAINT_QUEUE_URL`) | [[Lambda - Paint]] | `{"jobId": "<uuid>"}` |
| **Guide-creation queue** | [[Lambda - Paint]] (`GUIDE_CREATION_QUEUE_URL`) | [[Lambda - Bedrock Generation]] | `{"jobId": "<uuid>"}` |
| **Result queue** | [[Lambda - Paint]] sends `PAINTED` or `FAILED`. [[Lambda - Bedrock Generation]] sends `COMPLETED` or `FAILED`. Both use `RESULT_QUEUE_URL`. | [[Lambda - Send Result]] | `jobId`, `status`, optional `message` |

For a stage prefix of `<prefix>`, the source queues are `<prefix>-paint`, `<prefix>-guide-creation` and `<prefix>-result`. Each DLQ adds the suffix `-dlq`.

DynamoDB records job status. Bedrock sends `COMPLETED` before updating the job so a failed send can be retried.

## 2. Message formats

Paint queue and guide-creation queue:

```json
{ "jobId": "<uuid>" }
```

Result queue, image ready (sent by Paint after the guide-creation message, best-effort; the client shows the painted image on it):

```json
{ "jobId": "<uuid>", "status": "PAINTED" }
```

Result queue, on success (sent by Bedrock Generation, before it writes `COMPLETED`):

```json
{ "jobId": "<uuid>", "status": "COMPLETED" }
```

Result queue, on a paint failure:

```json
{ "jobId": "<uuid>", "status": "FAILED", "message": "Painting failed: <ExceptionClassName>" }
```

Result queue, on a Bedrock processing failure

```json
{ "jobId": "<uuid>", "status": "FAILED", "message": "Guide generation failed: <ExceptionClassName>" }
```

Consumers parse `Records[0].body` as JSON. Each message requires a non-blank `jobId`. Send Result accepts `PAINTED`, `COMPLETED` or `FAILED`.

## 3. Queue configuration

| Setting | CDK configuration |
|---|---|
| Batch size | One message per invocation |
| Visibility timeout | 1800 s for all three queues. Paint and Bedrock time out at 900 s, Send Result at 60 s. |
| Redrive policy | Each source queue has `maxReceiveCount = 3`. After three unsuccessful receives, SQS moves the message to that queue's DLQ. |
| DLQ retention | 14 days |
| Ordering | Standard queues can deliver duplicates or reorder messages. The frontend ignores duplicate or late `PAINTED` messages. |

## 4. Failure handling

A normal return acknowledges the message, including when the handler reports a failed job. An uncaught exception leaves the message available for retry after the visibility timeout. This applies to malformed messages, unknown jobs and transient AWS failures.

- Paint and Bedrock attempt to mark processing failures as `FAILED` and notify the result queue. If that notification fails, they log the error and return normally.
- Paint retries transient guide-creation sends through SQS redelivery. A missing queue or access denial causes Paint to report a failed job instead.
- Bedrock raises on a failed completion notification or status write. On redelivery, it reuses an existing `result.json`. A completed job only needs the notification resent.
- Paint's `PAINTED` (image ready) message is **best-effort**: a failed send (or a missing `RESULT_QUEUE_URL`) is logged at `notify_image_ready_error` and swallowed, never retried, because a retry would re-send the guide-creation message. The pipeline continues and the client gets the image with the final `COMPLETED` message. It is sent only after the guide-creation message succeeded, never when painting fails.
- [[Lambda - Start Job]] reverts the job to `UPLOADED` when its own send to the paint queue fails, so the client can retry.

## 5. Observability

[MonitoringStack](https://github.com/Pavel-Kuchynski/miniature-ai-guide/blob/main/infra/monitoring_stack.py) defines **10 CloudWatch alarms**. Each row below has one alarm per listed queue or function.

| Count | Resource | Metric | Alarm condition |
|---|---|---|---|
| 3 | Paint, guide-creation and result DLQs | `ApproximateNumberOfMessagesVisible` | Maximum of at least 1 visible message in 1 minute |
| 3 | Paint, Bedrock and Send Result Lambdas | `Errors` | At least 1 error in 5 minutes |
| 3 | Paint, Bedrock and Send Result Lambdas | `Throttles` | At least 1 throttle in 5 minutes |
| 1 | Paint queue | `ApproximateAgeOfOldestMessage` | Maximum age over 5 minutes exceeds 1800 seconds (30 minutes) |

Each alarm evaluates one period. Missing data counts as non-breaching.

**No actions are configured.** Check alarm states in CloudWatch and use `jobId` and `stage` in the Lambda logs to trace a job. [Issue #130](https://github.com/Pavel-Kuchynski/miniature-ai-guide/issues/130) tracks email notifications through SNS.

## 6. Related Pages

- [[Lambda - Start Job]], [[Lambda - Paint]], [[Lambda - Bedrock Generation]], [[Lambda - Send Result]] — producers and consumers
- [[S3 Bucket Specification]] — the equivalent reference for buckets
- [[Data Model]] — status transitions behind these messages
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
