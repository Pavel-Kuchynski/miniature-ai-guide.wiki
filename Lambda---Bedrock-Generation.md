# Lambda: Bedrock Generation

**Status: Planned** — not yet built. There is no `backend/` module for this Lambda in the repo; everything on this page is design-level, derived from [[High Level Design]] and [[Data Model]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

## Architecture change note

This Lambda **replaces the Step Functions generation pipeline** (Bedrock AI → Validate JSON → PDF Lambda) that earlier drafts of [[High Level Design]] described. Per direct decision from the project owner, Step Functions orchestration has been removed from the design: a **single Lambda** now calls Amazon Bedrock and uploads both the resulting images and the resulting JSON plan directly to a separate output S3 bucket, under a `<uuid>/` prefix. There is no "Validate JSON" state machine step anymore — if JSON validation still happens, it happens *inside* this Lambda, not as a separate orchestrated step (see Open Questions).

## Purpose

Invoked after [[Lambda - Start Job]] confirms all 4 reference images are present (see [[High Level Design]] §3.2, as updated). On invocation it:

1. Calls Amazon Bedrock, passing the 4 uploaded reference images, to generate a structured step-by-step painting plan (JSON) and any result images the model/pipeline produces.
2. Uploads both the result JSON and the result images to a **separate output S3 bucket** (distinct from the uploads bucket, and distinct from the PDF bucket described on [[Lambda - PDF Generation]] — see Open Questions on whether these are in fact the same bucket) under a `<uuid>/` prefix.
3. Updates the job's DynamoDB item to reflect progress/status (see [[Data Model]] §2.2, §2.3).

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
| `BEDROCK_MODEL_ID` | The Bedrock foundation model identifier to invoke. Specific model choice is **not decided** — see Open Questions. |
| `GENERATION_OUTPUT_BUCKET_NAME` | S3 bucket to write the result JSON and result images to, under `<uuid>/`. Whether this is the same bucket as the PDF output bucket described on [[Lambda - PDF Generation]], or a third, distinct bucket, is **not decided** — see Open Questions. |
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — [[Data Model]] §2), for status/progress updates. |
| `UPLOAD_BUCKET_NAME` | S3 bucket to read the 4 source reference images from, if this Lambda reads them directly rather than receiving them inline from its trigger. Likely the same bucket/env var used by [[Lambda - Presigned URL]], not confirmed as shared config. |

None of these names are fixed in any doc — they should be pinned in the CDK stack when this Lambda is built (per [[High Level Design]] §4's AWS CDK decision), following whatever naming convention the CDK stack establishes.

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **Bedrock**: `bedrock:InvokeModel` (or `bedrock:InvokeModelWithResponseStream`, if streaming output is used) scoped to the specific model ARN/ID only — not a wildcard across all Bedrock models in the account/region.
- **S3 (read, uploads bucket)**: `s3:GetObject` scoped to `uploads/<uuid>/*` for the specific job's 4 reference images only — this Lambda should not have broader read access to the uploads bucket than the single job it's processing.
- **S3 (write, output bucket)**: `s3:PutObject` scoped to the generation output bucket, ideally further scoped to a `<uuid>/*` prefix pattern (via IAM condition keys if practical) — not bucket-wide, not `s3:*`. No access to the uploads bucket beyond the read above.
- **DynamoDB**: `dynamodb:UpdateItem` (and `dynamodb:GetItem` if this Lambda resolves `imageUrls` itself rather than receiving them from its trigger) scoped to the specific jobs table ARN only — no `Scan`, no wildcard table access, consistent with [[Data Model]] §3's "every access is a direct key-based operation" rule.
- **No other AWS API access should be required.** As with the other planned Lambdas, confirm these scopes once captured in the AWS CDK IaC (per [[High Level Design]] §4) rather than granting broad managed policies.
- **Auth / deployment posture**: this Lambda is not fronted by API Gateway — it's invoked by [[Lambda - Start Job]] (or whatever trigger mechanism is ultimately decided), not directly reachable by an end user. The relevant pre-deployment gate is IAM scoping (above) and the invoking Lambda's own auth posture, not a Cognito/API Gateway gate on this Lambda itself.

## Data flow

This Lambda now sits directly between Start Job and PDF Generation, replacing the old Step Functions pipeline (Bedrock AI state → Validate JSON state → PDF Lambda state):

```
Lambda: Start Job [planned]
   │  1. GetItem on jobs table by jobId → imageUrls[4]
   │  2. Verify all 4 objects present under uploads/<jobId>/ in S3
   │  3. UpdateItem → jobStatus = IN_PROGRESS
   │  4. Trigger this Lambda — mechanism NOT DECIDED (direct Invoke assumed
   │     as the most likely candidate; see Open Questions)
   ▼
Lambda: Bedrock Generation  ← THIS LAMBDA, PLANNED
   │  5. Invoke Amazon Bedrock with the 4 reference images
   │       │
   │       ├─▶ on throttling/error: retry behavior NOT DECIDED (see Open
   │       │   Questions — no Step Functions Retry block exists anymore
   │       │   to fall back on)
   │       ▼
   │  6. Receive result: JSON painting plan + result image(s)
   │  7. S3 PutObject → generation output bucket: <uuid>/plan.json,
   │                     <uuid>/image_*.* (key convention illustrative only)
   │  8. DynamoDB UpdateItem(jobId): status/progress fields updated
   ▼
Lambda: PDF Generation [planned — see that page, also updated by this
        architecture change]
   │  reads the result JSON/images from the generation output bucket under
   │  <uuid>/ — likely via an S3 event trigger (matches this project's
   │  general event-driven pattern), but NOT DECIDED, see that page's
   │  Open Questions
   ▼
S3 — PDF output bucket: rendered PDF [planned]
   ▼
(async — result delivered later over WebSocket, per High Level Design §3.2)
```

## Open questions & risks

None of the following are resolved by [[High Level Design]] or [[Data Model]] — they're flagged here explicitly rather than presented as decided, consistent with this project's documentation convention:

- **Trigger mechanism from Start Job undecided**: whether Start Job invokes this Lambda directly (synchronously or asynchronously via `lambda:InvokeFunction`), or some other event-driven mechanism (e.g., EventBridge) is used, is not specified anywhere. Direct invoke is the most structurally similar replacement for the removed `states:StartExecution` call, but this is a reasonable guess, not a decision. See [[Lambda - Start Job]]'s Open Questions for the same flag from the other side. 
**Answer** This lambda will be execuded usyncroniously thue SQS.

```
API gateway -> SQS -> Lamda
```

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

- **How PDF Generation is triggered from this Lambda's output undecided**: an S3 event trigger (`s3:ObjectCreated:*` on the output prefix) would match this project's general serverless/event-driven pattern, but this is a candidate, not a confirmed decision — see [[Lambda - PDF Generation]]'s own Open Questions for the same flag from that side.

[X] **Answer** s3:ObjectCreated event with output prefix.

- **Failure delivery to the frontend has no owner anymore**: the old design's Step Functions `Catch` state was the owner of surfacing pipeline failures (setting `jobStatus = FAILED`, pushing an error over WebSocket). With Step Functions removed, **no component is currently documented as owning this responsibility**. This Lambda is a plausible new owner for Bedrock-side failures (it could catch its own errors, set `jobStatus = FAILED`/`errorMessage`, and push over WebSocket itself), but this is not decided anywhere and is flagged here as a genuine, unresolved gap — not a settled design point.

[X] **Answer** the another SQS with errors will be implemented later. It will trigger websocket lambda to send response. Current solution is to write error in log.

- **Idempotency if invoked twice for the same jobId undecided**: whether a duplicate invocation (e.g., a retry from Start Job, or a double-trigger) re-calls Bedrock and overwrites prior output, produces duplicate output objects, or is guarded against via a `jobStatus` check first, is not specified anywhere — the same class of open question already flagged on [[Lambda - Start Job]] and [[Lambda - PDF Generation]].

[X] **Answer* idempotence keys will be implemented in future

- **Observability**: like the rest of the pipeline, no structured logging/tracing convention is defined yet for this Lambda specifically (per [[High Level Design]] §4's general observability recommendation) — worth deciding what gets logged around Bedrock invocation failures, since without Step Functions' visual execution history, this Lambda's own CloudWatch Logs/X-Ray traces become the primary way to diagnose a stuck or failed generation.

## Related Pages

- [[Lambda - Start Job]] — the pipeline's entry point; now the (likely) direct invoker of this Lambda in place of starting a Step Functions execution
- [[Lambda - PDF Generation]] — the next step in the pipeline; now expected to read this Lambda's output from S3 rather than receiving validated JSON as Step Functions state input
- [[Data Model]] — DynamoDB schema and access patterns this Lambda reads/writes
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs, as updated to remove Step Functions orchestration
- [[S3 Bucket Specification]] — the generation output bucket's full purpose, access control, and open lifecycle question
- [[Home]] — project overview and current status
