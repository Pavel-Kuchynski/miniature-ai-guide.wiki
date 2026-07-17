# Lambda: PDF Generation

**Status: Planned** — not yet built. There is no `backend/` module for this Lambda in the repo; everything on this page is design-level, derived from [[High Level Design]], [[Data Model]], and [[Lambda - Bedrock Generation]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

> **Note**: this page is newly written to capture decisions made while resolving [[Lambda - Bedrock Generation]]'s Open Questions (the `pdf_generate`/`result` queue design). If a fuller version of this page already exists elsewhere in this vault, reconcile rather than overwrite — this version should be treated as a merge candidate, not an authoritative replacement.

## Purpose

The pipeline's terminal generation step. Triggered by the **`pdf_generate` SQS queue**, populated by [[Lambda - Bedrock Generation]] once it has successfully written the result JSON plan and result images to the generation output S3 bucket under `<uuid>/`. On invocation it:

1. Reads the message body (`{ "jobId": "..." }`) to identify the job.
2. Reads the result JSON plan (and locates the result images) from the generation output bucket under `<jobId>/`.
3. Renders a PDF from the plan and images.
4. Uploads the rendered PDF to the **PDF output bucket** (per [[High Level Design]] §4's 5-day lifecycle policy — see [[Lambda - Bedrock Generation]]'s Open Questions on whether this is the same bucket as the generation output bucket; **not** the same bucket per that page's confirmed 24h-lifecycle answer for the generation output bucket).
5. Writes its own outcome directly to DynamoDB — **this Lambda owns its own `jobStatus`/`errorMessage`/`pdfUrl` writes; it does not delegate them to [[Lambda - Send Result]]** (see [[Data Model]] §1's Failure-ownership resolution and §3.6, §3.10).
6. Sends a best-effort notification to the **`result` SQS queue** so [[Lambda - Send Result]] can relay the outcome to the frontend over WebSocket.

## Expected input / output (design-level — nothing implemented yet)

**Trigger**: SQS, consuming from the `pdf_generate` queue. **Confirmed** — this replaces an earlier candidate design (an `s3:ObjectCreated` event on the generation output bucket), which was superseded per the decision recorded on [[Lambda - Bedrock Generation]]. Rationale: an S3-event trigger fires once per object, and [[Lambda - Bedrock Generation]] writes multiple objects (`plan.json` plus one or more `image_*.*`) per job — an explicit `SendMessage`, sent only once all of that Lambda's output objects have landed, avoids any "have all the files arrived yet?" ambiguity on this Lambda's side.

**Input (illustrative)**:
```json
{
  "jobId": "3fa2...c9"
}
```

**Output / side effects (illustrative)**:
- S3: rendered PDF written to the PDF output bucket, key convention not yet pinned.
- DynamoDB `UpdateItem` on `jobId`: on success, `jobStatus = SUCCEEDED`, `pdfUrl`, `updatedAt`. On failure, `jobStatus = FAILED`, `errorMessage`, `updatedAt`.
- SQS `SendMessage` to the `result` queue: a notification carrying the same outcome (success + `pdfUrl`, or failure + `errorMessage`) for [[Lambda - Send Result]] to relay over WebSocket. Best-effort only — see **Failure delivery / result-queue semantics** below.

## Failure delivery / result-queue semantics (confirmed)

This Lambda writes its DynamoDB outcome **first, synchronously**, then sends the `result`-queue notification. If the `SendMessage` to the `result` queue fails, this Lambda logs it and does **not** retry or roll back the DynamoDB write — DynamoDB remains the correct, authoritative record of the job's final state regardless of whether the live notification was ever delivered. See [[Data Model]] §3.9 for the same rule applied system-wide across [[Lambda - Start Job]], [[Lambda - Bedrock Generation]], and this Lambda.

This closes the "failure delivery has no owner" gap flagged (and then resolved) on [[Lambda - Bedrock Generation]]'s Open Questions: for PDF-rendering-stage failures specifically, this Lambda is the owner.

## Env vars / config (plausible, not confirmed)

| Env var (proposed) | Purpose |
|---|---|
| `PDF_GENERATION_QUEUE_URL` | URL of the `pdf_generate` SQS queue this Lambda consumes from. |
| `GENERATION_OUTPUT_BUCKET_NAME` | S3 bucket to read the result JSON/images from, under `<jobId>/`. Same env var name as on [[Lambda - Bedrock Generation]], read-only here. |
| `PDF_OUTPUT_BUCKET_NAME` | S3 bucket to write the rendered PDF to. Whether this is the same physical bucket as `GENERATION_OUTPUT_BUCKET_NAME` is not decided — see [[Lambda - Bedrock Generation]]'s Open Questions (that page confirms a 24h lifecycle for the generation output bucket specifically, implying — but not stating outright — that the PDF output bucket with its 5-day lifecycle is a separate bucket). |
| `RESULT_QUEUE_URL` | URL of the `result` SQS queue consumed by [[Lambda - Send Result]], used for best-effort, UI-only progress/failure notifications. |
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — [[Data Model]] §2). |

None of these names are fixed in any doc — pin in the CDK stack when this Lambda is built.

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **S3 (read, generation output bucket)**: `s3:GetObject` scoped to `<jobId>/*` for the specific job's plan JSON and images only.
- **S3 (write, PDF output bucket)**: `s3:PutObject` scoped to the PDF output bucket, ideally further scoped to a `<jobId>/*` prefix pattern.
- **SQS (consume)**: `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` on the `pdf_generate` queue only.
- **SQS (send)**: `sqs:SendMessage` scoped to the `result` queue ARN only.
- **DynamoDB**: `dynamodb:UpdateItem` (and `dynamodb:GetItem` if this Lambda needs to resolve anything about the job beyond what's in the SQS message) scoped to the jobs table ARN only — no `Scan`.
- **No other AWS API access should be required.**
- **Auth / deployment posture**: not fronted by API Gateway — invoked only via the `pdf_generate` queue, not directly reachable by an end user.

## Data flow

```
pdf_generate SQS queue [planned]
   ▼
Lambda: PDF Generation  ← THIS LAMBDA, PLANNED
   │  1. Read { jobId } from the SQS message
   │  2. Read plan.json + image_*.* from generation output bucket,
   │     under <jobId>/
   │  3. Render PDF
   │       │
   │       ├─▶ on failure: UpdateItem → jobStatus = FAILED,
   │       │   errorMessage; then step 6 sends a FAILED notification
   │       │   instead of continuing to step 5
   │       ▼
   │  4. S3 PutObject → PDF output bucket
   │  5. UpdateItem → jobStatus = SUCCEEDED, pdfUrl, updatedAt
   │     (written directly by this Lambda — decentralized, see
   │     [[Data Model]] §1)
   │  6. SendMessage(SQS, { jobId, status, ... }) → result queue —
   │     best-effort UI notification only, not a source of truth;
   │     failure here is logged, not retried, and does not roll back
   │     the DynamoDB write from step 5
   ▼
result SQS queue [planned] → Lambda: Send Result [planned]
   ▼
(WebSocket — live progress/result delivery to the frontend)
```

## Open questions & risks

- **PDF output bucket identity**: whether this Lambda's PDF output bucket is a bucket distinct from the generation output bucket [[Lambda - Bedrock Generation]] writes to, or the same bucket with a different prefix, is not pinned — see that page's Open Questions (confirmed 24h lifecycle there implies, but doesn't explicitly confirm, that this is a separate bucket with its own 5-day lifecycle).
- **PDF rendering approach**: no library/technique for PDF rendering is named anywhere yet (e.g. server-side HTML-to-PDF, a PDF-generation library driven directly from the plan JSON, etc.) — needed before implementation.
- **Retry policy on rendering failure**: not decided — whether this Lambda retries internally (and how many times) before writing `FAILED`, or treats a single failure as terminal, is unresolved. [[Lambda - Bedrock Generation]]'s confirmed retry policy (3 attempts, 15s delay) is for Bedrock invocation specifically and doesn't automatically carry over to this Lambda's own failure modes.
- **Idempotency if invoked twice for the same jobId**: same open class of question flagged on [[Lambda - Start Job]] and [[Lambda - Bedrock Generation]] — deferred, idempotency keys to be implemented in future.
- **Observability**: no structured logging/tracing convention defined yet specifically for this Lambda.

## Related Pages

- [[Lambda - Bedrock Generation]] — the previous pipeline step; sends the `pdf_generate` queue message this Lambda consumes
- [[Lambda - Send Result]] — consumes the `result` queue this Lambda notifies; relays to the frontend over WebSocket
- [[Data Model]] — DynamoDB schema and access patterns this Lambda reads/writes (§2.2, §2.3, §3.6, §3.9)
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[S3 Bucket Specification]] — the PDF output bucket's full purpose, access control, and lifecycle policy
- [[Home]] — project overview and current status
