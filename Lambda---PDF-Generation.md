# Lambda: PDF Generation

**Status: Planned** — not yet built. There is no `backend/` module for this Lambda in the repo; everything on this page is design-level, derived from [[High Level Design]] and [[Data Model]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

## Purpose (per [[High Level Design]])

The final step of the Step Functions generation pipeline (Bedrock → Validate JSON → **PDF Lambda**), invoked only after the validated-JSON gate has passed — see [[High Level Design]] §3.2, §4. On invocation it:

1. Renders the validated JSON painting plan into a PDF painting guide.
2. Writes the PDF to the (separate, never-public) S3 output bucket — see [[High Level Design]] §2's "S3 — PDF output bucket" row.
3. Updates the job's DynamoDB item: `jobStatus = SUCCEEDED`, `pdfUrl` populated, `updatedAt` refreshed (see [[Data Model]] §2.2, §2.3, §3.6).
4. Looks up the job's active WebSocket `connectionId` on the same DynamoDB item and pushes a message containing a presigned PDF GET URL to the frontend via `apigatewaymanagementapi:PostToConnection`.

This is the only Lambda in the design that writes `jobStatus = SUCCEEDED` and populates `pdfUrl` (see [[Data Model]] §2.3) — no other component transitions a job into that state.

**Failure-path behavior (not this Lambda's responsibility)**: if Bedrock invocation or JSON validation exhausts their retries (3 attempts, exponential backoff — [[High Level Design]] §4), the Step Functions `Catch` state handles the failure directly: it sets `jobStatus = FAILED` with `errorMessage` (see [[Data Model]] §2.3, §3.7) and pushes the error over the same WebSocket `PostToConnection` mechanism. This Lambda is only ever invoked on the success path, after JSON validation passes — it does not run at all on a failed job, and does not itself implement the error-push logic. Consider that logic (or a shared helper for it) part of the `Catch` path's design, not this page's, unless a future doc says otherwise.

**`GoneException` / `connectionId` cleanup**: if `PostToConnection` raises `GoneException` (the WebSocket connection is already gone by the time this Lambda tries to push to it), the `connectionId` attribute is cleared (`REMOVE connectionId`, not set to null/empty — see [[Data Model]] §4) on that job's DynamoDB item immediately as part of handling the exception. This is treated as a **soft failure, not a job failure** — the job itself already succeeded (PDF rendered and stored, `jobStatus` already `SUCCEEDED`), so a `GoneException` must not cause this Lambda to mark the job `FAILED` or retry PDF generation. This is one of two `connectionId`-clearing paths in the system; the other is the normal-close path in [[Lambda - WebSocket Disconnect]]. The DynamoDB `ttl` attribute (7-day fixed TTL, [[Data Model]] §4) is a backstop for any other connection staleness neither path catches — it is not the primary cleanup mechanism for the `GoneException` case specifically.

## Expected input / output (design-level — nothing implemented yet)

Neither [[High Level Design]] nor [[Data Model]] pins down this Lambda's exact Step Functions input/output contract. The following is a reasonable design-level shape consistent with the pipeline description, not a confirmed contract.

**Input (illustrative)** — passed as this state's input by the Step Functions workflow, presumably including the validated JSON plan (output of the "Validate JSON" state) and the `jobId` (threaded through the whole execution since it's the Step Functions execution's correlation key):
```json
{
  "jobId": "3fa2...c9",
  "plan": {
    "...": "validated JSON painting plan, shape defined by the Validate JSON step's schema"
  }
}
```
The exact shape of `plan` depends entirely on the JSON schema Bedrock's output must satisfy — per [[High Level Design]] §3.2, that schema is **not yet designed**. Whether the Step Functions state passes the full JSON inline versus a reference (e.g., an S3 key if the plan is large) is also undecided.

**Output / side effects (illustrative)**:
- S3 output bucket: a new PDF object, key naming convention undecided (a plausible pattern consistent with the uploads bucket's `uploads/<uuid>/` convention would be something like `pdfs/<jobId>/guide.pdf`, but this is **not confirmed by any doc**).
- DynamoDB `UpdateItem` on `jobId` (per [[Data Model]] §3.6): `jobStatus = SUCCEEDED`, `pdfUrl`, `updatedAt`.
- WebSocket push payload (illustrative, shape not specified anywhere):
```json
{
  "jobId": "3fa2...c9",
  "status": "SUCCEEDED",
  "pdfUrl": "https://<bucket>.s3.amazonaws.com/pdfs/3fa2...c9/guide.pdf?X-Amz-..."
}
```
The exact field names, and whether the Lambda's own Step Functions return value (as opposed to the WebSocket message body) needs to carry anything beyond a success/failure signal back to the state machine, are undecided.

**`pdfUrl` storage vs. delivery**: [[Data Model]] §2.2 notes `pdfUrl` may be stored as either the full presigned GET URL or as the durable S3 key with the presigned URL minted on demand — this page's data flow assumes the latter is more robust (a presigned URL baked in at write time would eventually expire while sitting in DynamoDB, becoming a stale value on an item with a 7-day TTL), but **this is not resolved by any existing doc** — see Open Questions.

## Env vars / config (plausible, not confirmed)

No implementation exists, so these are inferred from this Lambda's stated responsibilities and the naming pattern already established by [[Lambda - Presigned URL]] (`UPLOAD_BUCKET_NAME`) and [[Lambda - Start Job]] (`JOBS_TABLE_NAME`, `STATE_MACHINE_ARN`) — not confirmed values:

| Env var (proposed) | Purpose |
|---|---|
| `OUTPUT_BUCKET_NAME` | S3 bucket to write the generated PDF to. Distinct from `UPLOAD_BUCKET_NAME` — per [[High Level Design]] §2, the output bucket is a separate bucket with its own (5-day) lifecycle policy. |
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — [[Data Model]] §2), for the `UpdateItem` calls described above. |
| `WEBSOCKET_API_ENDPOINT` | The API Gateway WebSocket Management API endpoint (`https://{api-id}.execute-api.{region}.amazonaws.com/{stage}`) used to construct the `apigatewaymanagementapi` client for `PostToConnection`. |
| `PDF_URL_EXPIRES_SECONDS` | Presigned GET URL TTL for the delivered PDF link, if minted per-request rather than stored. No default is specified anywhere — [[Lambda - Presigned URL]]'s 900s default is for a short-lived upload PUT URL and isn't necessarily an appropriate default for a PDF the user is meant to download over WebSocket delivery; needs its own decision. |

None of these names are fixed in any doc — they should be pinned in the CDK stack when this Lambda is built (per [[High Level Design]] §4's AWS CDK decision), following whatever naming convention the CDK stack establishes.

## PDF rendering approach (open — not decided)

**No PDF rendering library or tool is specified anywhere in [[High Level Design]], [[Data Model]], `docs/globalIdea.md`, or `docs/progect_structure.md`.** This is a genuine open design question, not an oversight to quietly fill in — do not treat any specific library choice below as decided. Options an implementer would plausibly weigh (listed for context only, not as a recommendation):

- A pure-Python PDF generation library (e.g., ReportLab-style programmatic layout) — keeps the Lambda dependency footprint small and avoids a headless-browser cold-start/package-size penalty.
- HTML/CSS-to-PDF rendering (e.g., a headless Chromium-based tool) — easier to design visually rich guides, but meaningfully larger deployment package and slower cold start, which matters less here since this Lambda is invoked asynchronously from Step Functions rather than on the user's synchronous request path (per [[High Level Design]] §4's cold-start discussion), but still affects execution cost/duration.
- A managed/external rendering service — not mentioned anywhere in existing docs and would be a new dependency outside the current all-AWS-native design; would need explicit justification if proposed.

This decision should be made and documented (here and/or in [[High Level Design]] §4) before implementation begins, alongside a decision on the PDF's visual structure (how the validated JSON plan's steps map to pages/sections/images).

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **S3 (output bucket)**: `s3:PutObject` scoped to the specific output bucket, ideally further scoped to a `pdfs/*` (or equivalent) prefix if one is adopted — not bucket-wide, not `s3:*`. This Lambda should have **no access** to the uploads bucket; it only ever consumes the already-validated JSON plan passed in as Step Functions state, not the raw reference images.
- **S3 (presigned URL generation)**: if `pdfUrl` is minted as a presigned GET URL at write time (or on demand), the execution role needs whatever permission underlies `generate_presigned_url` for `get_object` — note this typically requires no extra IAM action beyond `s3:GetObject` on the target object, since presigned URL generation is a local SDK operation backed by the caller's own credentials, not a separate IAM-checked API call.
- **DynamoDB**: `dynamodb:UpdateItem` scoped to the specific jobs table ARN only, ideally further scoped (via IAM condition keys, if practical) to updates keyed by the `jobId` this specific Step Functions execution already has in hand — no `Scan`, no wildcard table access, consistent with [[Data Model]] §3's "every access is a direct key-based operation" rule. This Lambda does not need `GetItem` on any other job's item.
- **WebSocket management**: `execute-api:ManageConnections` (the action underlying `PostToConnection`) scoped to the specific WebSocket API's ARN — not a wildcard across all API Gateway APIs in the account.
- **No other AWS API access should be required.** As with [[Lambda - Presigned URL]] and [[Lambda - Start Job]], confirm these scopes once captured in the AWS CDK IaC (per [[High Level Design]] §4) rather than granting broad managed policies.
- **Auth / deployment posture**: this Lambda is not fronted by API Gateway at all — it's invoked exclusively by the Step Functions state machine, not directly reachable by an end user. There is no live risk today regardless, since nothing in this pipeline is deployed. The relevant pre-deployment gate for this Lambda specifically is IAM scoping (above), not Cognito/API Gateway auth — that gate applies to the REST/WebSocket entry points ([[Lambda - Presigned URL]], [[Lambda - Start Job]], the `$connect` route), not to a Step-Functions-only Lambda like this one.

## Data flow

This Lambda sits at the very end of the Step Functions pipeline, consistent with [[High Level Design]] §3.2 and the pattern used on [[Lambda - Start Job]]'s page:

```
Step Functions workflow [planned]
   │
   ├─▶ Bedrock AI: analyze 4 images → structured JSON plan [planned]
   │     (Retry: up to 3 attempts, exponential backoff)
   │
   ├─▶ Validate JSON: schema-check the plan before rendering [planned]
   │     (Retry: up to 3 attempts, exponential backoff)
   │
   │   ┌─ if retries exhausted at either step (Catch path, NOT this Lambda) ─┐
   │   │  jobStatus = FAILED, errorMessage set (Data Model §3.7)            │
   │   │  → WebSocket push of the error, via the same PostToConnection      │
   │   │    mechanism described below                                      │
   │   └───────────────────────────────────────────────────────────────────┘
   │
   └─▶ Lambda: PDF Generation  ← THIS LAMBDA, PLANNED (only reached on success)
          │  1. Render validated JSON plan → PDF
          │  2. S3 PutObject → output bucket (separate from uploads bucket)
          │  3. DynamoDB UpdateItem(jobId): jobStatus = SUCCEEDED, pdfUrl,
          │     updatedAt                              (Data Model §3.6)
          │  4. DynamoDB GetItem/read connectionId for this jobId
          │       │
          │       ├─▶ if present: apigatewaymanagementapi:PostToConnection
          │       │     with a message containing the presigned PDF GET URL
          │       │       │
          │       │       └─▶ if PostToConnection raises GoneException:
          │       │             UpdateItem(jobId): REMOVE connectionId
          │       │             (soft failure — job stays SUCCEEDED)
          │       │
          │       └─▶ if absent (no active connection): no push is possible;
          │             per High Level Design §4/§5, this is a decided
          │             "no fallback" gap — the result sits in DynamoDB/S3
          │             until the user re-triggers generation, but is not
          │             otherwise proactively re-delivered
          ▼
Frontend receives the WebSocket push and lets the user download the PDF
directly from S3 via the presigned URL [planned]
```

The `connectionId` this Lambda reads was written earlier by [[Lambda - WebSocket Connect]] at `$connect` time and may already have been cleared by [[Lambda - WebSocket Disconnect]] if the connection closed normally before this Lambda runs — in that case `connectionId` is simply absent on the item and no push is attempted (the same "no fallback" gap applies). This Lambda does not distinguish between "never connected" and "connected then disconnected" — both look identical (absent attribute) by the time it reads the item.

## Open questions & risks

None of the following are resolved by [[High Level Design]] or [[Data Model]] — they're flagged here explicitly rather than presented as decided:

- **PDF rendering library/tool undecided**: see the dedicated section above. This is the single biggest open implementation question for this Lambda.
- **Idempotency if invoked twice for the same job undecided**: Step Functions Lambda-task retries (distinct from the pipeline's own Bedrock/JSON-validation `Retry` blocks) could in principle invoke this Lambda more than once for the same execution if the task itself fails transiently (e.g., a Lambda timeout mid-render). Whether a second invocation should overwrite the first PDF, produce a duplicate S3 object, or be guarded against entirely (e.g., checking `jobStatus` isn't already `SUCCEEDED` before re-rendering) is not specified anywhere.
- **Partial-failure behavior undecided**: what happens if the S3 `PutObject` succeeds but the subsequent DynamoDB `UpdateItem` fails (or vice versa)? This would leave the PDF sitting in S3 with a job record still showing a pre-`SUCCEEDED` status (or a `SUCCEEDED` record with `pdfUrl` pointing at an object that doesn't exist). No compensation/rollback strategy is described anywhere — likely worth a Step Functions retry on this task plus an explicit ordering decision (write S3 before or after the DynamoDB update, and what to do if the second step fails).
- **Output S3 key naming convention undecided**: no doc specifies the object key pattern under the output bucket (this page's `pdfs/<jobId>/guide.pdf` above is illustrative only).
- **`pdfUrl` storage form undecided**: whether DynamoDB's `pdfUrl` attribute stores a durable S3 key/URI (with a presigned GET minted fresh on each access) or a presigned URL baked in at write time (which would itself expire independent of the object's 5-day lifecycle) is not resolved — see [[Data Model]] §2.2's own note on this ambiguity.
- **`PDF_URL_EXPIRES_SECONDS` (or equivalent) value undecided**: no default expiry is specified for the delivered PDF's presigned GET URL, unlike the upload flow's documented 900s default (see [[Lambda - Presigned URL]]). Needs its own decision — likely informed by how the URL is delivered (immediate WebSocket push vs. any future on-demand re-mint).
- **Output bucket lifecycle/retention is decided at the bucket level (5 days, per [[High Level Design]] §4) but this Lambda's interaction with it is not detailed**: e.g., whether this Lambda needs to set any object-level metadata/tags to support that lifecycle rule, or whether the rule applies uniformly to the whole bucket/prefix regardless of what this Lambda writes.
- **No-active-connection-at-delivery-time gap**: per [[High Level Design]] §4/§5, this is a deliberate, decided "no fallback" trade-off at the architecture level, not something this Lambda is expected to solve — flagged here only so it's not mistaken for an oversight specific to this Lambda's implementation.
- **Observability**: like the rest of the pipeline, no structured logging/tracing convention is defined yet for this Lambda specifically (see [[High Level Design]] §4's general observability recommendation) — worth deciding what gets logged around PDF rendering failures, since this is the last step before a job either succeeds or silently fails to deliver.

## Related Pages

- [[Lambda - WebSocket Disconnect]] — the complementary `connectionId`-clearing path (normal close, vs. this page's `GoneException` path)
- [[Lambda - WebSocket Connect]] — writes the `connectionId` this Lambda later reads
- [[Lambda - Start Job]] — the pipeline's entry point; a second example of documenting a planned Lambda at design level
- [[Data Model]] — DynamoDB schema and access patterns this Lambda reads/writes (§2.2, §2.3, §3.6, §4)
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs (§2, §3.2, §4)
- [[Home]] — project overview and current status
