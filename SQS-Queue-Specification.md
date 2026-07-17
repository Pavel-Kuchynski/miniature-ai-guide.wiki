# SQS Queue Specification

**Status: Planned** — none of these queues exist yet in any CDK stack or AWS account. This page consolidates the queue-level decisions already made piecemeal across [[Lambda - Start Job]], [[Lambda - Bedrock Generation]], [[Lambda - PDF Generation]], and [[Lambda - Send Result]] into one reference, the same way [[S3 Bucket Specification]] consolidates the buckets. See [[Lambdas]] for the full Lambda index and [[Data Model]] for the DynamoDB side.

> **Note**: this page is newly written. If a fuller version already exists elsewhere in this vault, reconcile rather than overwrite — treat this as a merge candidate.

## Overview — three queues, two different roles

| Queue | Producer(s) | Consumer | Role |
|---|---|---|---|
| `bedrock_generate` | [[Lambda - Start Job]] | [[Lambda - Bedrock Generation]] | **Work queue** — a message here *is* the job; losing it stalls the pipeline. |
| `pdf_generate` | [[Lambda - Bedrock Generation]] | [[Lambda - PDF Generation]] | **Work queue** — same as above, one stage later. |
| `result` (a.k.a. "events") | [[Lambda - Start Job]], [[Lambda - Bedrock Generation]], [[Lambda - PDF Generation]] | [[Lambda - Send Result]] | **Notification queue** — UI-only, best-effort. DynamoDB is always written first and independently by the producer; this queue is never the source of truth (see [[Data Model]] §3.9). |

This distinction drives most of the parameter choices below: the two work queues are tuned for **not losing a job**, the notification queue is tuned for **not blocking or corrupting anything if a message is lost**.

## 1. `bedrock_generate` queue

**Purpose**: hands a job off from [[Lambda - Start Job]] to [[Lambda - Bedrock Generation]] once Start Job has validated the 4 uploaded images and flipped `jobStatus = IN_PROGRESS`. Confirmed in [[Lambda - Start Job]]'s SQS send failure handling and [[Lambda - Bedrock Generation]]'s Architecture change note.

| Parameter | Value (proposed) | Rationale |
|---|---|---|
| Type | Standard | No ordering requirement between distinct jobs; FIFO would only add per-`MessageGroupId` overhead with no benefit here — each message is an independent, self-contained job start. |
| Visibility timeout | ≥ 6× the Bedrock Generation Lambda's configured timeout (AWS's general guidance for Lambda-behind-SQS). Bedrock Generation's own retry policy is 3 attempts × 15s delay (confirmed on [[Lambda - Bedrock Generation]]) plus the Bedrock call and JSON-validation time itself — budget the Lambda timeout generously (e.g. 5 minutes) and set queue visibility timeout to ~30 minutes accordingly. Exact numbers not pinned — tune once real Bedrock latency is measured. | Must comfortably exceed worst-case processing time (including this Lambda's own in-function retries) so SQS doesn't redeliver a message that's still legitimately being worked. |
| Message retention period | 4 days (SQS default) | No reason identified yet to deviate; revisit if operational experience shows jobs need to survive longer outages. |
| Delivery delay | 0 (none) | No reason to delay hand-off — Start Job has already done its synchronous validation before sending. |
| Max message size | Default (256 KB) | Message body is just `{ jobId }` — far under any limit. |
| Dead-letter queue | Yes — `bedrock_generate-dlq`, `maxReceiveCount = 3` | Bedrock Generation already retries internally (3× at the Bedrock-call level); a message that still can't be processed after redelivery indicates something is wrong with the message itself or the Lambda, not a transient Bedrock throttle — worth routing to a DLQ for manual inspection rather than looping forever or silently vanishing. |
| Encryption | SSE-SQS (default AWS-managed) unless a project-wide KMS CMK policy says otherwise | No sensitive data in the message body (`{ jobId }` is a UUID, not PII) — default encryption is sufficient. |
| Message body schema | `{ "jobId": "<uuid>" }` (confirmed, per [[Lambda - Start Job]] / [[Lambda - Bedrock Generation]]) | |
| Producer(s) | [[Lambda - Start Job]] — `sqs:SendMessage` only | |
| Consumer | [[Lambda - Bedrock Generation]] — `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` | Event source mapping (Lambda-SQS trigger), batch size 1 recommended (each job is an independent, potentially long-running Bedrock call — no benefit to batching, and batching would multiply the visibility-timeout budget needed per invocation). |
| Env var | `BEDROCK_GENERATION_QUEUE_URL` (read by [[Lambda - Start Job]] as the send target; the consuming Lambda gets its queue via the trigger, not typically an env var, but see that Lambda's own config table) | |

## 2. `pdf_generate` queue

**Purpose**: hands a job off from [[Lambda - Bedrock Generation]] to [[Lambda - PDF Generation]], once the plan JSON and result images have been validated and written to the generation output S3 bucket. **Confirmed to replace an earlier `s3:ObjectCreated` candidate design** — see [[Lambda - Bedrock Generation]]'s Architecture change note for the rationale (an S3 event would fire once per object, and this Lambda writes multiple objects per job).

| Parameter | Value (proposed) | Rationale |
|---|---|---|
| Type | Standard | Same reasoning as `bedrock_generate` — no cross-job ordering requirement. |
| Visibility timeout | ≥ 6× the PDF Generation Lambda's configured timeout. PDF rendering time is currently unestimated (no rendering library has been chosen yet — see [[Lambda - PDF Generation]]'s Open Questions) — placeholder budget of 2–3 minutes Lambda timeout, ~15–20 minutes queue visibility timeout, to be revisited once a rendering approach is picked. | Same principle as above: must exceed worst-case single-attempt processing time. |
| Message retention period | 4 days (SQS default) | Same as above. |
| Delivery delay | 0 (none) | Bedrock Generation only sends this message after all of its own output objects have successfully landed in S3 — no need to delay further. |
| Max message size | Default (256 KB) | Message body is just `{ jobId }`. |
| Dead-letter queue | Yes — `pdf_generate-dlq`, `maxReceiveCount = 3` | [[Lambda - PDF Generation]]'s own retry policy on rendering failure is an open question (see that page) — until it's decided, a DLQ at the queue level is the safety net that prevents an infinitely-redelivered or silently-dropped message. Revisit `maxReceiveCount` once that Lambda's internal retry policy is confirmed, to avoid double-retrying (in-function retries × queue redeliveries). |
| Encryption | SSE-SQS (default) | Same reasoning as above — no PII in the message body. |
| Message body schema | `{ "jobId": "<uuid>" }` (confirmed, per [[Lambda - Bedrock Generation]] / [[Lambda - PDF Generation]]) | |
| Producer | [[Lambda - Bedrock Generation]] — `sqs:SendMessage` only | |
| Consumer | [[Lambda - PDF Generation]] — `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` | Event source mapping, batch size 1 recommended (same reasoning as `bedrock_generate`). |
| Env var | `PDF_GENERATION_QUEUE_URL` (read by [[Lambda - Bedrock Generation]] as the send target; also listed on [[Lambda - PDF Generation]]'s own config table for the consumer side) | |

## 3. `result` queue (a.k.a. "events")

**Purpose**: the single UI-notification channel. [[Lambda - Start Job]], [[Lambda - Bedrock Generation]], and [[Lambda - PDF Generation]] each send a best-effort message here **after** writing their own outcome directly to DynamoDB; [[Lambda - Send Result]] consumes it and relays to the frontend over WebSocket. **Confirmed: this queue is never a source of truth** — see [[Data Model]] §3.9.

| Parameter | Value (proposed) | Rationale |
|---|---|---|
| Type | **Open question — no preference set yet.** Standard is the simpler default and is safe here specifically *because* this queue never writes DynamoDB state (out-of-order delivery is a cosmetic UI risk only, not a correctness risk — see [[Data Model]] §3.9). FIFO with `MessageGroupId = jobId` is a reasonable upgrade if even momentary out-of-order progress messages in the UI are undesirable, at the cost of FIFO's lower throughput ceiling (a non-issue at this project's scale) and slightly different queue-creation/IAM syntax. **Recommendation: start with Standard; revisit only if out-of-order progress messages are observed to bother users in practice.** | |
| Visibility timeout | Short — 30–60 seconds is plenty. [[Lambda - Send Result]]'s own work per message is a `GetItem`, a `PostToConnection` call, and (rarely) an `UpdateItem` on `GoneException` — all fast, synchronous AWS API calls, no Bedrock/rendering wait involved. | Keep redelivery latency low if this Lambda does transiently fail, since there's no reason to hold a message in flight for minutes. |
| Message retention period | Shorter than the work queues — 1 day is likely sufficient, since a progress/result notification that's more than a few hours stale has little UI value even if eventually delivered (the job's real status is already correctly in DynamoDB regardless). Not yet confirmed; 1 day is a reasonable starting point given [[Data Model]] §3.9's framing of this queue as advisory only. | |
| Delivery delay | 0 (none) | Notifications should be as close to real-time as possible. |
| Max message size | Default (256 KB) | Message body includes `jobId`, `status`, and optionally `message`/`pdfUrl`/`errorMessage` — all small strings, far under the limit. |
| Dead-letter queue | Optional, lower priority than the two work queues — a `result-dlq` with `maxReceiveCount = 3` is still worth having for observability (so a systematically failing [[Lambda - Send Result]] is visible rather than silently swallowing every notification), but a message ending up there is a **UI degradation**, not a stalled job, unlike the two work queues above. | |
| Encryption | SSE-SQS (default) | `errorMessage` bodies could in principle contain internal details (e.g. an exception string) — default encryption is a reasonable baseline; revisit if `errorMessage` content policy changes. |
| Message body schema | Not fully pinned — illustrative shape per [[Lambda - Send Result]]: `{ jobId, status, message?, pdfUrl?, errorMessage? }`. Whether `status` mirrors the `jobStatus` enum verbatim (per [[Data Model]] §2.3) or carries a broader set of progress-only values (e.g. `"Generation complete, preparing PDF..."` as a `status` distinct from any DynamoDB-persisted status) is an open question shared with [[Lambda - Send Result]]'s own Open Questions. | |
| Producers | [[Lambda - Start Job]], [[Lambda - Bedrock Generation]], [[Lambda - PDF Generation]] — each `sqs:SendMessage` only, scoped to this queue's ARN | Every producer's send is explicitly best-effort: a failed `SendMessage` here is logged and ignored, never retried by rolling back the DynamoDB write that already succeeded (see [[Data Model]] §3.9). |
| Consumer | [[Lambda - Send Result]] — `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` | Event source mapping, batch size can be >1 here if useful (e.g. 5–10) since processing per message is cheap and independent — unlike the work queues, there's no benefit to strict batch-size-1 isolation. |
| Env var | `RESULT_QUEUE_URL` (read by all three producer Lambdas as the send target, and by [[Lambda - Send Result]] as its trigger-queue reference) | |

## Cross-cutting notes

- **Naming convention**: none of the three queue *names* (`bedrock_generate`, `pdf_generate`, `result`) are pinned in any IaC yet — pin them in the CDK stack when these Lambdas are built, following whichever naming convention the stack establishes (see each Lambda page's own "None of these names are fixed in any doc" caveat).
- **IAM shape, repeated across all three queues**: producers get `sqs:SendMessage` scoped to exactly the one queue ARN they write to (never a wildcard across all queues in the account); consumers get the standard `ReceiveMessage`/`DeleteMessage`/`GetQueueAttributes` triad scoped to exactly the one queue they consume, per [[Lambda - Start Job]], [[Lambda - Bedrock Generation]], [[Lambda - PDF Generation]], and [[Lambda - Send Result]]'s own IAM sections.
- **Why the two work queues get more conservative DLQ/timeout treatment than the notification queue**: losing a `bedrock_generate` or `pdf_generate` message stalls a job with no other path to recovery (per [[Lambda - Bedrock Generation]]'s stated rationale for choosing explicit `SendMessage` over an S3 event in the first place) — these need to be tuned defensively. Losing a `result` message degrades the live UI only; DynamoDB (written first, independently, by the producer) remains correct either way.
- **Idempotency**: none of the three queues have any de-duplication logic planned yet (all are Standard-by-default, at-least-once delivery). This is a known, explicitly deferred gap shared with the idempotency-keys open question already flagged on [[Lambda - Start Job]], [[Lambda - Bedrock Generation]], and [[Lambda - PDF Generation]] — a duplicate delivery on either work queue could in principle cause duplicate processing of the same `jobId` (Bedrock invoked twice, PDF rendered twice) until idempotency keys are implemented. [[Lambda - Send Result]] is the one exception: its own operations (`PostToConnection`, clearing an already-absent `connectionId`) are naturally idempotent, so duplicate delivery there is harmless by construction (see that page's Open Questions).
- **Observability**: no structured logging/tracing/alerting convention (e.g. CloudWatch alarms on `ApproximateAgeOfOldestMessage` or DLQ depth) is defined yet for any of the three queues — worth deciding before go-live, since without Step Functions' visual execution history (removed per [[Lambda - Bedrock Generation]]'s Architecture change note), queue depth/age metrics are one of the few system-wide signals available for spotting a stuck pipeline.

## Related Pages

- [[Lambda - Start Job]] — producer on `bedrock_generate` and `result`
- [[Lambda - Bedrock Generation]] — consumer of `bedrock_generate`; producer on `pdf_generate` and `result`
- [[Lambda - PDF Generation]] — consumer of `pdf_generate`; producer on `result`
- [[Lambda - Send Result]] — consumer of `result`; the pipeline's sole delivery point to the frontend over WebSocket
- [[Data Model]] — §3.9 covers the `result` queue's UI-only, non-authoritative role in detail
- [[S3 Bucket Specification]] — the equivalent consolidated reference for this project's S3 buckets
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[Home]] — project overview and current status
