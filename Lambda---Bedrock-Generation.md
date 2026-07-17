# Lambda: Bedrock Generation

**Status: Planned** — not yet built. There is no `backend/` module for this Lambda in the repo; everything on this page is design-level, derived from [[High Level Design]] and [[Data Model]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

## Architecture change note

This Lambda **replaces the Step Functions generation pipeline** (Bedrock AI → Validate JSON → PDF Lambda) that earlier drafts of [[High Level Design]] described. Per direct decision from the project owner, Step Functions orchestration has been removed from the design: a **single Lambda** now calls Amazon Bedrock and uploads both the resulting images and the resulting JSON plan directly to a separate output S3 bucket, under a `<uuid>/` prefix. There is no "Validate JSON" state machine step anymore — if JSON validation still happens, it happens *inside* this Lambda, not as a separate orchestrated step (see Open Questions).

**Second architecture decision (queue-based hand-off, confirmed)**: the hand-off from this Lambda to [[Lambda - PDF Generation]] is via a dedicated **`pdf_generate` SQS queue**, not an S3 `s3:ObjectCreated` event. This **supersedes** the "s3:ObjectCreated event with output prefix" answer recorded further down this page under Open Questions — that answer is now superseded by this SQS-based decision, kept below only as historical record of how the question was originally closed. Rationale: an S3-event trigger firing once per object would fire once per file this Lambda writes (`plan.json` **and** each `image_*.*`), forcing [[Lambda - PDF Generation]] to guess whether all expected objects have landed yet before starting; an explicit `SendMessage({ jobId })`, sent by this Lambda only after **all** output objects have been written successfully, avoids that ambiguity entirely, and keeps this hand-off symmetric with the SQS-based hand-off already used between [[Lambda - Start Job]] and this Lambda.

**Third architecture decision (status-write ownership and progress notifications, confirmed)**: `jobStatus`/`errorMessage` writes to DynamoDB remain **decentralized** — this Lambda is the sole writer of its own status transitions (see Data flow below), exactly as before. What's new is a **separate, UI-only `result` (a.k.a. "events") SQS queue**: after this Lambda writes its status to DynamoDB (success or failure), it additionally sends a notification message to the `result` queue so [[Lambda - Send Result]] can relay a live progress update to the frontend over WebSocket. This **supersedes** the "the another SQS with errors will be implemented later... Current solution is to write error in log" answer recorded under Open Questions below — that queue is this one, and it is now part of the design rather than deferred. Critically, **the `result` queue is not a source of truth**: DynamoDB is written first, synchronously, by this Lambda itself; the `result` queue send is a best-effort notification only. If the `SendMessage` to the `result` queue fails, this Lambda logs it and does **not** roll back or retry the DynamoDB write — the job's real status is already correctly persisted regardless of whether the user got a live notification about it.

## Purpose

Invoked after [[Lambda - Start Job]] confirms all 4 reference images are present (see [[High Level Design]] §3.2, as updated). On invocation it:

1. Calls Amazon Bedrock, passing the 4 uploaded reference images, to generate a structured step-by-step painting plan (JSON) and any result images the model/pipeline produces.
2. Validates the returned JSON; on failure, retries the Bedrock call (see confirmed retry policy under Open Questions) rather than writing partial/invalid output.
3. Uploads both the (validated) result JSON and the result images to a **separate output S3 bucket** (distinct from the uploads bucket, and distinct from the PDF bucket described on [[Lambda - PDF Generation]] — see Open Questions on whether these are in fact the same bucket) under a `<uuid>/` prefix.
4. Updates the job's DynamoDB item to reflect progress/status (see [[Data Model]] §2.2, §2.3) — **this Lambda writes its own status transitions directly; it does not delegate this write to any downstream component.**
5. Sends `{ "jobId": "..." }` to the **`pdf_generate` SQS queue**, so [[Lambda - PDF Generation]] can pick up the job — only once steps 3–4 have both succeeded (see Data flow below for failure-ordering).
6. Sends a best-effort notification to the **`result` SQS queue** (e.g. `{ jobId, status: "IN_PROGRESS", message: "Generation complete, preparing PDF..." }` or a `FAILED` equivalent) so [[Lambda - Send Result]] can push a live progress update over WebSocket. This is a UI convenience only — see Third architecture decision above.

**UUID/jobId consistency (confirmed convention)**: the `<uuid>/` prefix this Lambda writes under is the exact same value as the upload UUID / `jobId` used throughout the rest of the pipeline — the same convention already established by [[Lambda - Presigned URL]] (`uploads/<uuid>/...`) and reaffirmed in [[Data Model]] §2.1's "naming resolution" (uuid, jobId, and S3 prefix names are byte-for-byte the same string everywhere in the system, no translation step). This page reuses that same value for its own output prefix, not a newly minted identifier.

## Expected input / output (design-level — nothing implemented yet)

Neither [[High Level Design]] nor [[Data Model]] pins down this Lambda's exact contract yet (it did not exist as a concept until this architecture change). The following is a reasonable design-level shape consistent with the rest of the pipeline, not a confirmed contract.

**Trigger / invocation mechanism**: **open — not decided.** See [[Lambda - Start Job]]'s Open Questions and this page's own Open Questions below. Candidates include a direct synchronous or asynchronous Lambda `Invoke` call from Start Job, or an event-driven trigger (e.g., an EventBridge event emitted by Start Job). Direct Lambda invoke is the most likely fit given this replaces a direct `states:StartExecution` call with comparable shape, but this is not confirmed anywhere and should not be treated as decided.

**Input (illustrative)**, at minimum the `jobId`:
```json
{
  "jobId": "3fa2...c9"
}
```
Whichever trigger mechanism is chosen, this Lambda needs at least `jobId` to resolve the 4 source image locations (likely via the same `GetItem` on the jobs table that [[Lambda - Start Job]] already performs, or by having Start Job pass `imageUrls` along directly — undecided, see Open Questions).

**Output / side effects (illustrative)**:
- S3 output bucket: result images and the result JSON plan written under `<uuid>/`, e.g. `<uuid>/plan.json`, `<uuid>/image_1.png` ... `<uuid>/image_N.png` — exact key naming convention **not confirmed by any doc**, illustrative only.
- DynamoDB `UpdateItem` on `jobId`: at minimum `updatedAt` refreshed and `jobStatus` transitioned (e.g., to `IN_PROGRESS` on start, and to some terminal/intermediate status on completion — see Open Questions on whether this Lambda or [[Lambda - PDF Generation]] owns the `SUCCEEDED` transition now that Step Functions no longer owns pipeline sequencing).

## Env vars / config (plausible, not confirmed)

No implementation exists, so these are inferred from this Lambda's stated responsibilities and the naming pattern already established by [[Lambda - Presigned URL]] (`UPLOAD_BUCKET_NAME`), [[Lambda - Start Job]] (`JOBS_TABLE_NAME`), and [[Lambda - PDF Generation]] (`OUTPUT_BUCKET_NAME`) — not confirmed values:

| Env var (proposed) | Purpose |
|---|---|
| `BEDROCK_MODEL_ID` | The Bedrock foundation model identifier to invoke. Current answer: a GPT-family model (see Open Questions) — exact model ID still not pinned. |
| `GENERATION_OUTPUT_BUCKET_NAME` | S3 bucket to write the result JSON and result images to, under `<uuid>/`. A **separate** bucket from the PDF output bucket, with its own 24h lifecycle policy — confirmed, see Open Questions. |
| `PDF_GENERATION_QUEUE_URL` | URL of the **`pdf_generate` SQS queue** that [[Lambda - PDF Generation]] consumes from. **Replaces** the earlier S3-event-based hand-off — see Architecture change note above. |
| `RESULT_QUEUE_URL` | URL of the **`result` SQS queue** consumed by [[Lambda - Send Result]], used for best-effort, UI-only progress/failure notifications. Not a source of truth — see Architecture change note above. |
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — [[Data Model]] §2), for status/progress updates. |
| `UPLOAD_BUCKET_NAME` | S3 bucket to read the 4 source reference images from, if this Lambda reads them directly rather than receiving them inline from its trigger. Likely the same bucket/env var used by [[Lambda - Presigned URL]], not confirmed as shared config. |

None of these names are fixed in any doc — they should be pinned in the CDK stack when this Lambda is built (per [[High Level Design]] §4's AWS CDK decision), following whatever naming convention the CDK stack establishes.

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **Bedrock**: `bedrock:InvokeModel` (or `bedrock:InvokeModelWithResponseStream`, if streaming output is used) scoped to the specific model ARN/ID only — not a wildcard across all Bedrock models in the account/region.
- **S3 (read, uploads bucket)**: `s3:GetObject` scoped to `uploads/<uuid>/*` for the specific job's 4 reference images only — this Lambda should not have broader read access to the uploads bucket than the single job it's processing.
- **S3 (write, output bucket)**: `s3:PutObject` scoped to the generation output bucket, ideally further scoped to a `<uuid>/*` prefix pattern (via IAM condition keys if practical) — not bucket-wide, not `s3:*`. No access to the uploads bucket beyond the read above.
- **SQS (send)**: `sqs:SendMessage` scoped to the specific `pdf_generate` queue ARN and the specific `result` queue ARN only — not a wildcard across all queues in the account. **Replaces** the S3-event-based hand-off previously implied for triggering [[Lambda - PDF Generation]].
- **SQS (consume)**: `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` on the `bedrock_generate` queue this Lambda itself consumes from (per [[Lambda - Start Job]]'s SQS hand-off) — this is the trigger side, separate from the two send-side permissions above.
- **DynamoDB**: `dynamodb:UpdateItem` (and `dynamodb:GetItem` if this Lambda resolves `imageUrls` itself rather than receiving them from its trigger) scoped to the specific jobs table ARN only — no `Scan`, no wildcard table access, consistent with [[Data Model]] §3's "every access is a direct key-based operation" rule.
- **No other AWS API access should be required.** As with the other planned Lambdas, confirm these scopes once captured in the AWS CDK IaC (per [[High Level Design]] §4) rather than granting broad managed policies.
- **Auth / deployment posture**: this Lambda is not fronted by API Gateway — it's invoked via the `bedrock_generate` SQS queue (see [[Lambda - Start Job]]), not directly reachable by an end user. The relevant pre-deployment gate is IAM scoping (above), not a Cognito/API Gateway gate on this Lambda itself.

## Data flow

This Lambda now sits directly between Start Job and PDF Generation, replacing the old Step Functions pipeline (Bedrock AI state → Validate JSON state → PDF Lambda state):

```
Lambda: Start Job [planned]
   │  1. GetItem on jobs table by jobId → imageUrls[4]
   │  2. Verify all 4 objects present under uploads/<jobId>/ in S3
   │  3. UpdateItem → jobStatus = IN_PROGRESS
   │  4. SendMessage(SQS, { jobId }) → bedrock_generate queue
   ▼
bedrock_generate SQS queue [planned]
   ▼
Lambda: Bedrock Generation  ← THIS LAMBDA, PLANNED
   │  5. Invoke Amazon Bedrock with the 4 reference images
   │       │
   │       ├─▶ on throttling/error: retry, 3 attempts, 15s delay
   │       │   (confirmed — see Open Questions)
   │       ▼
   │  6. Receive result: JSON painting plan + result image(s)
   │  7. Validate JSON
   │       │
   │       ├─▶ invalid → retry the Bedrock call (confirmed — see Open
   │       │   Questions), up to the same retry budget as step 5
   │       ▼
   │  8. S3 PutObject → generation output bucket: <uuid>/plan.json,
   │                     <uuid>/image_*.* (key convention illustrative only)
   │  9. DynamoDB UpdateItem(jobId): jobStatus/progress fields updated —
   │     this Lambda writes its own status directly (decentralized —
   │     see Architecture change note)
   │       │
   │       ├─▶ on unrecoverable failure (retries exhausted): UpdateItem
   │       │   → jobStatus = FAILED, errorMessage; then step 11 sends a
   │       │   FAILED notification instead of continuing to step 10
   │       ▼
   │ 10. SendMessage(SQS, { jobId }) → pdf_generate queue — only sent
   │     after steps 8–9 both succeed
   │ 11. SendMessage(SQS, { jobId, status, message }) → result queue
   │     — best-effort UI notification only, not a source of truth;
   │     failure here is logged, not retried, and does not roll back
   │     the DynamoDB write from step 9
   ▼
pdf_generate SQS queue [planned]
   ▼
Lambda: PDF Generation [planned — see that page, also updated by this
        architecture change]
   │  reads the result JSON/images from the generation output bucket
   │  under <uuid>/, triggered by the pdf_generate queue message
   │  (SQS, not an S3 event — see Architecture change note)
   ▼
S3 — PDF output bucket: rendered PDF [planned]
   ▼
result SQS queue [planned] → Lambda: Send Result [planned]
   ▼
(WebSocket — live progress/result delivery to the frontend)
```

## Open questions & risks

None of the following are resolved by [[High Level Design]] or [[Data Model]] — they're flagged here explicitly rather than presented as decided, consistent with this project's documentation convention:

- **Trigger mechanism from Start Job — confirmed, resolved.** Start Job hands off asynchronously via SQS:
```
API gateway -> SQS (bedrock_generate queue) -> Lambda: Bedrock Generation
```
This was originally flagged as open (direct Invoke vs. event-driven) — it's now settled as SQS, matching the same hand-off pattern used for this Lambda's own downstream call to [[Lambda - PDF Generation]] (see Architecture change note above).

- **Bedrock model choice undecided**: no specific foundation model (or model family) is named anywhere in [[High Level Design]], [[Data Model]], `docs/globalIdea.md`, or `docs/progect_structure.md`. This determines input/output shape, cost, and latency — a decision needed before implementation.

[X] **Anser** Curent colution is GPT family. It should return colored pictures and json

- **Retry/error handling on Bedrock throttling or malformed output undecided**: the old Step Functions design had an explicit `Retry` block (3 attempts, exponential backoff) around the Bedrock call. With Step Functions removed, this Lambda must own retry logic itself (e.g., an in-function retry loop, or Lambda's own asynchronous-invocation retry behavior) — or accept single-attempt semantics. Neither is decided; this is a meaningful regression risk if not deliberately addressed, since a transient Bedrock throttle could now fail a job outright where it previously would have retried.

[X] **Anser** 3 attempts with 15 seconds delay.

- **JSON validation ownership undecided**: the old pipeline had a dedicated "Validate JSON" state between Bedrock and PDF generation. It's unclear whether this Lambda now performs that validation inline before writing to the output bucket, whether [[Lambda - PDF Generation]] validates on read instead, or whether validation is dropped entirely. Given the JSON schema itself was already undecided pre-change (per [[High Level Design]] §3.2), this is a compounding open question, not a new one — but it now also needs an *owner*, not just a *schema*.

[X] **Answer** This lambda should validate json. If json is not valid the lambda will make new attempt to AI model.

- **Exact output JSON/image shape undecided**: no schema exists for the result JSON plan, and no format/count/naming convention exists for result images. This page's `<uuid>/plan.json` and `<uuid>/image_*.*` are illustrative only.

- **Output bucket identity undecided**: whether this Lambda's output bucket is the same bucket [[Lambda - PDF Generation]] already describes as its "S3 output bucket" (for the rendered PDF), or a third, separate bucket for intermediate Bedrock artifacts, is not resolved. If they're the same bucket, the existing 5-day lifecycle policy (per [[High Level Design]] §4) would need to cover these intermediate objects too; if separate, a new bucket and a new lifecycle policy need to be decided.

[X] **Answer** Use separate backet with lifecycle policy 24h

- **Output bucket lifecycle/retention undecided** (if a new, separate bucket): no retention policy is defined for this Lambda's own output distinct from the existing uploads-bucket (24h) / PDF-output-bucket (5-day) policies.

[X] **Answer** see answer before. PDF output is another labda recpocnibility.

- **How PDF Generation is triggered from this Lambda's output — confirmed, resolved (supersedes the earlier S3-event answer below).** This Lambda sends `{ jobId }` to the **`pdf_generate` SQS queue** once its own S3 writes and DynamoDB update both succeed (see Architecture change note and Data flow above). The S3-event answer originally recorded here —

  > [X] **Answer** s3:ObjectCreated event with output prefix.

  — is superseded by this SQS-based decision and kept here only as historical record of how the question was first closed, per this project's documentation convention of not silently deleting prior answers.

- **Failure delivery to the frontend — confirmed, resolved (supersedes the "log only" interim answer below).** Ownership is **decentralized**: this Lambda (like [[Lambda - Start Job]] and [[Lambda - PDF Generation]]) writes its own `jobStatus = FAILED`/`errorMessage` directly to DynamoDB when it fails, then sends a best-effort notification to the **`result` SQS queue** so [[Lambda - Send Result]] can push the failure to the frontend over WebSocket. The queue is a UI convenience only, not the source of truth — DynamoDB is written first and independently of whether the notification succeeds. The earlier interim answer recorded here —

  > [X] **Answer** the another SQS with errors will be implemented later. It will trigger websocket lambda to send response. Current solution is to write error in log.

  — described this `result` queue and [[Lambda - Send Result]] before they were designed; both are now part of the confirmed design (see Architecture change note above and [[Lambda - Send Result]]).

- **Idempotency if invoked twice for the same jobId undecided**: whether a duplicate invocation (e.g., a retry from Start Job, or a double-trigger) re-calls Bedrock and overwrites prior output, produces duplicate output objects, or is guarded against via a `jobStatus` check first, is not specified anywhere — the same class of open question already flagged on [[Lambda - Start Job]] and [[Lambda - PDF Generation]].

[X] **Answer* idempotence keys will be implemented in future

- **Observability**: like the rest of the pipeline, no structured logging/tracing convention is defined yet for this Lambda specifically (per [[High Level Design]] §4's general observability recommendation) — worth deciding what gets logged around Bedrock invocation failures, since without Step Functions' visual execution history, this Lambda's own CloudWatch Logs/X-Ray traces become the primary way to diagnose a stuck or failed generation.

## Related Pages

- [[Lambda - Start Job]] — the pipeline's entry point; hands off to this Lambda via the `bedrock_generate` SQS queue
- [[Lambda - PDF Generation]] — the next step in the pipeline; now triggered via the `pdf_generate` SQS queue this Lambda writes to, rather than an S3 event or Step Functions state input
- [[Lambda - Send Result]] — consumes the `result` SQS queue this Lambda notifies on failure/progress; relays to the frontend over WebSocket
- [[Data Model]] — DynamoDB schema and access patterns this Lambda reads/writes
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs, as updated to remove Step Functions orchestration
- [[S3 Bucket Specification]] — the generation output bucket's full purpose, access control, and open lifecycle question
- [[Home]] — project overview and current status
