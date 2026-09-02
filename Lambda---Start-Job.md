# Lambda: Start Job

**Status: Implemented** — is implemented and deployed. `backend/start_job` module for this Lambda in the repo; everything on this page is design-level, derived from [[High Level Design]] and [[Data Model]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

## Purpose (per [[High Level Design]])

Fronted by the generation flow's API Gateway + Cognito pairing (a separate REST API from the upload flow's — see [[High Level Design]] §1, §2). Triggered when the user submits a generation request for a set of already-uploaded images. On invocation it:

1. Looks up the `jobId` (the upload UUID) in the DynamoDB jobs/correlation table to resolve the 4 image locations (`imageUrls`) — see [[Data Model]] §3.2.
2. Independently validates that all 4 expected objects are actually present under `uploads/<jobId>/` in S3 — the DynamoDB item is the index of *what should be there*, S3 remains the source of truth for *what is actually there* (per [[Data Model]] §3.2).
3. If validation passes, sets `jobStatus = IN_PROGRESS` on the DynamoDB item and enqueues a message for [[Lambda - Bedrock Generation]] to pick up and run the generation pipeline (see **Architecture change note** and Data flow below).
4. If any image is missing, returns an error over REST rather than triggering generation — this check is synchronous and fast, well within API Gateway's ~30s timeout, so no Bedrock Generation invocation (and no Bedrock cost) is incurred for incomplete input.

This is the first Lambda to *read* the DynamoDB item (the upload-confirmation Lambda only writes it); it's also the first generation-flow component to hand off from the upload flow into the generation pipeline. It's likewise the first generation-flow consumer of the UUID/S3 prefix produced by [[Lambda - Presigned URL]] — the upload-confirmation Lambda consumes that prefix first, at upload time, to populate DynamoDB, but that happens during the upload flow, not the generation flow.

**DynamoDB item ownership (confirmed)**: the job's DynamoDB item is created by a separate **upload-confirmation Lambda**, which performs the initial `PutItem` with `jobId`, `imageUrls`, `jobStatus = UPLOADED` once the frontend confirms all 4 S3 PUTs succeeded (see [[Lambda - Presigned URL]]'s Data flow section and [[Data Model]] §3.1). **Start Job does not create this item.** If `GetItem` returns no item for the given `jobId`, that is treated as a genuine error (see Expected input/output and Open questions below), not a case Start Job compensates for by creating the record itself.

**Architecture change note**: this Lambda previously started a Step Functions execution for the generation pipeline (Bedrock → Validate JSON → PDF Lambda). Per a project-owner decision, Step Functions orchestration has been removed — the generation pipeline is now a single Lambda ([[Lambda - Bedrock Generation]]), and Start Job hands off to it **asynchronously via SQS** rather than via a direct `Invoke` call (see **Invocation mechanism**, confirmed below).

## Expected input / output (design-level — nothing implemented yet)

**Request contract (confirmed)**: **POST**, with `jobId` provided in the JSON body:
```json
{
  "jobId": "3fa2...c9"
}
```
The `jobId` is the same value as the upload UUID / S3 `uploads/<uuid>/` prefix (see [[Data Model]] §2.1's "Naming resolution" — `uuid`, `jobId`, and the S3 prefix name are the exact same string everywhere in the system, no translation step).

**Response on success** (illustrative — status code below is a proposed default, not yet confirmed against a real API Gateway integration):
- **200 OK**
```json
{
  "jobId": "3fa2...c9",
  "jobStatus": "IN_PROGRESS"
}
```
Result delivery happens asynchronously over WebSocket (not by the caller polling this endpoint — see [[High Level Design]] §3.2, §4). **Confirmed**: no Bedrock Generation invocation/diagnostic identifier is included in the response — triggering Bedrock Generation is the SQS message's responsibility, not something this Lambda's response needs to surface.

**Response on validation failure (confirmed: returned synchronously in the HTTP response, not just logged)**. Proposed status codes (naming/shape illustrative, not yet implemented):

| Case | Status | Notes |
|---|---|---|
| Missing/malformed `jobId` in body | 400 | e.g. `{ "error": "InvalidRequest", "message": "jobId is required" }` |
| `jobId` not found in DynamoDB (`GetItem` returns no item) | 404 | Genuine error — see DynamoDB item ownership note above. Not expected in normal flow if upload-confirmation ran correctly. |
| Job already `IN_PROGRESS` or `SUCCEEDED` | 409 | Lightweight guard against duplicate submits (double-click / accidental retry). This is **not** full idempotency (see Open Questions — idempotency keys are still deferred) — it's a plain status check before proceeding, to avoid trivially spawning duplicate Bedrock runs. |
| Fewer than 4 objects present under `uploads/<jobId>/` in S3 | 422 | `{ "error": "MissingImages", "message": "...", "missingFiles": [...] }` — exact field names illustrative. |
| DynamoDB / SQS transient failure | 500 | See **SQS send failure handling** below for the specific compensating-write case. |

**Other expected error cases**:
- DynamoDB read failure (throttling, transient service error) → 500-class response; no special retry loop inside this Lambda beyond what the AWS SDK does by default (not decided further; not a priority given this path is rare).

## SQS send failure handling (confirmed)

Ordering is:
1. `UpdateItem` → `jobStatus = IN_PROGRESS`
2. `SendMessage` to the SQS queue consumed by [[Lambda - Bedrock Generation]] (the `bedrock_generate` queue), with body `{ "jobId": "..." }`
3. `SendMessage` to the `result` SQS queue (best-effort, UI-only), e.g. `{ jobId, status: "IN_PROGRESS", message: "Starting generation..." }` — see [[Data Model]] §3.9 and [[Lambda - Send Result]] for the queue's role. A failure to send this notification is logged and otherwise ignored; it does not affect the response returned to the caller and does not trigger any compensating write.

**If `SendMessage` to the `bedrock_generate` queue (step 2) fails** after the status was already flipped to `IN_PROGRESS`, Start Job performs a **compensating write**: `UpdateItem` → `jobStatus = FAILED`, then sends a `FAILED` notification to the `result` queue (step 3, same best-effort semantics), and returns a 500 to the caller. This avoids a ghost `IN_PROGRESS` record that no downstream Lambda will ever pick up (since Bedrock Generation is only reachable via that SQS message — there's no other component that would otherwise notice and fail the job). This is distinct from failures that happen *after* Bedrock Generation has already picked up the message, which are Bedrock Generation's own responsibility to surface (see [[Lambda - Bedrock Generation]]).

## Env vars / config (plausible, not confirmed)

| Env var (proposed) | Purpose |
|---|---|
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — see [[Data Model]] §2). |
| `UPLOAD_BUCKET_NAME` | S3 bucket to check for the 4 uploaded objects under `uploads/<jobId>/`. Likely the same bucket/env var name used by [[Lambda - Presigned URL]], but not confirmed as shared config. |
| `BEDROCK_GENERATION_QUEUE_URL` | URL of the SQS queue that [[Lambda - Bedrock Generation]] consumes from. **Replaces** the earlier `BEDROCK_GENERATION_FUNCTION_NAME` / `STATE_MACHINE_ARN` env vars now that the hand-off is via SQS rather than a direct `Invoke` or `states:StartExecution` call. |
| `RESULT_QUEUE_URL` | URL of the `result` SQS queue consumed by [[Lambda - Send Result]], used for best-effort, UI-only progress/failure notifications (see [[Data Model]] §3.9). |

None of these names are fixed in any doc — they should be pinned in the CDK stack when this Lambda is built (per [[High Level Design]] §4's AWS CDK decision), following whatever naming convention the CDK stack establishes.

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **DynamoDB**: `dynamodb:GetItem` and `dynamodb:UpdateItem` scoped to the specific jobs table ARN only — no `Scan`, no wildcard table access. Consistent with [[Data Model]] §3's design rule that every access in this system is a direct key-based operation, never a `Scan`.
- **S3**: read-only access (`s3:ListBucket` scoped to the `uploads/` prefix, and/or `s3:GetObject`/`s3:HeadObject` on `uploads/*`) on the uploads bucket only — this Lambda only needs to confirm object existence, not read/write object contents. Should not have `s3:PutObject` or any access to the separate PDF output bucket.
- **SQS**: `sqs:SendMessage` scoped to the specific Bedrock Generation queue (`bedrock_generate`) ARN, **and** to the `result` queue ARN — not a wildcard across all queues in the account. The `bedrock_generate` send **replaces** the earlier `lambda:InvokeFunction` permission now that the hand-off to [[Lambda - Bedrock Generation]] is via SQS rather than a direct invoke; the `result` send is new, for best-effort progress/failure notifications (see [[Data Model]] §3.9).
- No other AWS API access should be required. As with [[Lambda - Presigned URL]], confirm these scopes once captured in the AWS CDK IaC (per [[High Level Design]] §4) rather than granting broad managed policies.

## Data flow

```
Frontend
   │  1. authenticate (Cognito) [planned]
   │  2. submit generation request via POST, jobId in body [planned]
   ▼
API Gateway (HTTP, generation flow — separate from upload flow's) [planned]
   │
   │  3. frontend opens/maintains a WebSocket connection to API Gateway,
   │     authenticated via Cognito (Lambda authorizer on $connect) — opened
   │     right after step 2, for later result delivery only [planned]
   ▼
$connect route handler [planned]
   │  stores { connectionId, uuid/jobId } in the DynamoDB jobs/correlation
   │  table so later steps know which connection to push to
   │  (ordering relative to this Lambda's own steps below is not otherwise
   │  specified)
   ▼
Lambda: Start Job  ← THIS LAMBDA, PLANNED
   │  4. GetItem on jobs table by jobId → imageUrls[4], jobStatus
   │       │
   │       ├─▶ no item found                → 404, stop
   │       ├─▶ jobStatus already IN_PROGRESS
   │       │   or SUCCEEDED                 → 409, stop
   │       ▼
   │  5. Verify all 4 objects present under uploads/<jobId>/ in S3
   │       │
   │       ├─▶ if incomplete: 422 with missingFiles, stop — no DynamoDB
   │       │   status change, no SQS message sent
   │       ▼
   │  6. UpdateItem → jobStatus = IN_PROGRESS
   │  7. SendMessage(SQS, { jobId }) to Bedrock Generation's queue
   │       │
   │       ├─▶ on SendMessage failure: compensating UpdateItem →
   │       │   jobStatus = FAILED, return 500; then send a FAILED
   │       │   notification to the result queue (step 7a, below)
   │       ▼
   │  7a. SendMessage(SQS, { jobId, status, message }) to the result
   │      queue — best-effort UI notification only, not a source of
   │      truth (see [[Data Model]] §3.9); failure here is logged and
   │      does not affect the response in step 8
   │  8. Return 200 { jobId, jobStatus: "IN_PROGRESS" }
   ▼
SQS queue (Bedrock Generation's input queue) [planned]
   ▼
Lambda: Bedrock Generation — consumes from SQS [planned]
   │  (see [[Lambda - Bedrock Generation]] for the rest of the pipeline)
   ▼
(async — result/progress delivered later over WebSocket via the result
queue and Lambda: Send Result, not via this Lambda's own response)
```

The DynamoDB item this Lambda reads was created earlier by the (also planned, separate) upload-confirmation Lambda, which performs the initial `PutItem` with `jobId`, `imageUrls`, `jobStatus = UPLOADED` right after the frontend confirms all 4 S3 PUTs succeeded (see [[Lambda - Presigned URL]]'s Data flow section and [[Data Model]] §3.1). This Lambda (Start Job) does not perform that initial write — it only reads and then transitions the status forward.

## Open questions & risks
- **Idempotency keys**: deferred to a future iteration. The 409-on-`IN_PROGRESS`/`SUCCEEDED` check above is a lightweight guard, not a substitute — it doesn't protect against near-simultaneous concurrent requests (race between the `GetItem` check and the `UpdateItem`), only against a job that's already visibly past `UPLOADED`. Proper idempotency keys are needed to close that race, and are explicitly out of scope for now.

- **Auth**: Cognito will be added later. Not a live risk today since this Lambda doesn't exist yet, but treat as a pre-deployment gate once built — without it, anyone able to reach the endpoint could start arbitrary (costly) Bedrock-backed runs against any `jobId`.
- **Retry behavior on DynamoDB throttling/transient errors**: not specifically decided beyond "500-class response" — no in-function retry loop is planned beyond AWS SDK defaults. Low priority given this path is expected to be rare.

- **Concurrent `$connect` WebSocket registration vs. Start Job's own writes**: ordering between the `$connect` handler's write (storing `connectionId`) and this Lambda's `GetItem`/`UpdateItem` sequence is still unspecified. Not expected to cause correctness issues given they touch different attributes, but not formally verified.

- **Observability**: no structured logging/tracing convention defined yet for this Lambda specifically (per [[High Level Design]] §4's general observability recommendation) — worth deciding what gets logged around each of the 400/404/409/422/500 branches above, and around the SQS compensating-write path in particular, since that's the one path with a real risk of a stuck-looking job if not logged clearly.

## Related Pages

- [[Lambda - Presigned URL]] — the implemented Lambda whose UUID prefix this Lambda consumes; also the reference structure this page mirrors
- [[Lambda - Bedrock Generation]] — the next step in the pipeline; this Lambda now hands off to it via SQS in place of starting a Step Functions execution or invoking it directly
- [[Lambda - PDF Generation]] — the pipeline's terminal step, now reached after [[Lambda - Bedrock Generation]] rather than via Step Functions
- [[Lambda - Send Result]] — consumes the `result` queue this Lambda notifies (progress on submit, `FAILED` on SQS-send failure); relays to the frontend over WebSocket
- [[Data Model]] — DynamoDB schema and access patterns this Lambda reads/writes (§2.2, §2.3, §3.2, §3.3, §3.9)
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs (§2, §3.2, §4)
- [[Home]] — project overview and current status
