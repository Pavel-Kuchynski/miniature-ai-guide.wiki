# SQS Queue Specification

Reference for the SQS queues that connect the pipeline stages, rebuilt from the producer and consumer code. The queues themselves (names, type, visibility timeout, DLQs, event source mappings) are defined in infrastructure outside the repo, so those settings are Needs verification; this page records what the code *requires* of them. See [[Lambdas]] for the Lambda index and [[Data Model]] for the DynamoDB side.

## 1. Overview

The earlier design had `bedrock_generate`, `pdf_generate` and `result` queues. Three queues exist in the implemented pipeline, and none is called `bedrock_generate` or `pdf_generate`:

| Queue (role) | Producer(s) | Consumer | Message body |
|---|---|---|---|
| **Paint queue** | [[Lambda - Start Job]] (`PAINT_QUEUE_URL`) | [[Lambda - Paint]] | `{"jobId": "<uuid>"}` |
| **Guide-creation queue** | [[Lambda - Paint]] (`GUIDE_CREATION_QUEUE_URL`) | [[Lambda - Bedrock Generation]] | `{"jobId": "<uuid>"}` |
| **Result queue** | [[Lambda - Paint]] when the image is ready (`PAINTED`) and on failure, and [[Lambda - Bedrock Generation]] on success (both `RESULT_QUEUE_URL`) | [[Lambda - Send Result]] | `{"jobId", "status", "message"?}` |

The actual queue names are not in the repo, and repo docs use different labels for the same queues (the Bedrock README calls its trigger "the paint queue"; `docs/IAM-PERMISSIONS-AMD-ROLES.md` calls the one Start Job sends to the "bedrock-generate queue"). By the code, Start Job sends to the queue named by its `PAINT_QUEUE_URL`, and the Bedrock Lambda consumes the queue the Paint Lambda names in `GUIDE_CREATION_QUEUE_URL`.

Producers write **DynamoDB first** and send the next message after, with one exception: [[Lambda - Bedrock Generation]] sends the `COMPLETED` result message *before* it writes `COMPLETED` (deliberately, per its README). The queues carry hand-offs and client notifications; DynamoDB status is the record of truth ([[Data Model]]).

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

All consumers parse `Records[0].body` as JSON. `jobId` must be a non-blank string; the result consumer additionally requires a non-blank string `status` and treats a non-string or blank `message` as absent. Unparseable messages raise `ValueError`.

## 3. Requirements the code puts on the queues

| Topic | Requirement |
|---|---|
| Batch size | **1** for all three event source mappings. Every consumer reads only `Records[0]`; extra records in a batch would be acknowledged without being processed |
| Dead-letter queue | Paint, Bedrock and Send Result raise `ValueError` for an unparseable message, an unknown job, or (paint, bedrock) a job in the wrong status, and rely on SQS redelivery/DLQ routing for these; a DLQ with a redrive policy is therefore expected on each queue (Needs verification) |
| Visibility timeout | Must exceed the consumer Lambda's timeout. Paint's worst case for one OpenAI call is about 6 minutes plus backoff; Bedrock's is about 600 s plus overhead (README: Lambda timeout ≥ 660 s, ≤ 900 s) |
| Message size | Bodies are a few dozen bytes; no concern |
| Ordering and duplicates | Standard queues are sufficient: every status write is conditional on the previous status, so a redelivered paint or Bedrock message fails the condition or the status check instead of re-running the stage. A duplicate result message only re-sends the WebSocket message and rewrites the same `result_vallejo.json`. The result queue carries two messages per job (`PAINTED`, then `COMPLETED`) with no ordering guarantee, so `PAINTED` can arrive after `COMPLETED` or twice (also after a redelivery of the paint message); the frontend ignores a late or duplicate `PAINTED` |

## 4. Failure behavior to know about

- [[Lambda - Paint]] and [[Lambda - Bedrock Generation]] **consume the message** (return without raising) when processing fails after the job was validated; they set `FAILED` and do not rely on redelivery. Only malformed input and wrong job state reach the DLQ.
- Paint sends the `FAILED` message to the result queue after writing `FAILED`; **Bedrock does not** — a Bedrock failure never reaches the client.
- If Paint's guide-creation send fails, or Bedrock's result send fails, the error is logged and the message is consumed: the job stays `PAINTED` (paint case) or `PAINTED` without `COMPLETED` (bedrock case) and the client gets nothing.
- Paint's `PAINTED` (image ready) message is **best-effort**: a failed send (or a missing `RESULT_QUEUE_URL`) is logged at `notify_image_ready_error` and swallowed, never retried, because a retry would re-send the guide-creation message. The pipeline continues and the client gets the image with the final `COMPLETED` message. It is sent only after the guide-creation message succeeded, never when painting fails.
- [[Lambda - Start Job]] reverts the job to `UPLOADED` when its own send to the paint queue fails, so the client can retry.

## 5. Observability

No alarms are defined in the repo. Queue depth and `ApproximateAgeOfOldestMessage` on the three queues and DLQ depth are the system-wide signals for a stuck pipeline (there is no Step Functions history); each Lambda logs structured JSON with `jobId` and `stage` to CloudWatch.

## 6. Related Pages

- [[Lambda - Start Job]], [[Lambda - Paint]], [[Lambda - Bedrock Generation]], [[Lambda - Send Result]] — producers and consumers
- [[S3 Bucket Specification]] — the equivalent reference for buckets
- [[Data Model]] — status transitions behind these messages
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
