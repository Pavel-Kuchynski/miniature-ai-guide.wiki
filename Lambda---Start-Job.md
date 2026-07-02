# Lambda: Start Job

**Status: Planned** — not yet built. There is no `backend/` module for this Lambda in the repo; everything on this page is design-level, derived from [[High Level Design]] and [[Data Model]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

## Purpose (per [[High Level Design]])

Fronted by the generation flow's API Gateway + Cognito pairing (a separate REST API from the upload flow's — see [[High Level Design]] §1, §2). Triggered when the user submits a generation request for a set of already-uploaded images. On invocation it:

1. Looks up the `jobId` (the upload UUID) in the DynamoDB jobs/correlation table to resolve the 4 image locations (`imageUrls`) — see [[Data Model]] §3.2.
2. Independently validates that all 4 expected objects are actually present under `uploads/<jobId>/` in S3 — the DynamoDB item is the index of *what should be there*, S3 remains the source of truth for *what is actually there* (per [[Data Model]] §3.2).
3. If validation passes, sets `jobStatus = IN_PROGRESS` on the DynamoDB item and starts a Step Functions execution for the generation pipeline (Bedrock → Validate JSON → PDF Lambda). See [[High Level Design]] §3.2.
4. If any image is missing, returns an error over REST rather than starting Step Functions — this check is synchronous and fast, well within API Gateway's ~30s timeout, so no Step Functions execution (and no Bedrock cost) is incurred for incomplete input.

This is the first Lambda to *read* the DynamoDB item (the upload-confirmation Lambda only writes it); it's also the first generation-flow component to hand off from the upload flow into the Step Functions pipeline. It's likewise the first generation-flow consumer of the UUID/S3 prefix produced by [[Lambda - Presigned URL]] — the upload-confirmation Lambda consumes that prefix first, at upload time, to populate DynamoDB, but that happens during the upload flow, not the generation flow.

## Expected input / output (design-level — nothing implemented yet)

The exact request/response contract is not pinned down in [[High Level Design]] or [[Data Model]] beyond "the frontend submits the generation request via REST, passing the uuid" (HLD §3.2). The following is a reasonable design-level shape consistent with that description, not a confirmed API contract:

**Request** (illustrative):
```json
{
  "jobId": "3fa2...c9"
}
```
The `jobId` is the same value as the upload UUID / S3 `uploads/<uuid>/` prefix (see [[Data Model]] §2.1's "Naming resolution" — `uuid`, `jobId`, and the S3 prefix name are the exact same string everywhere in the system, no translation step). Whether this arrives as a JSON body field, a path parameter, or a query-string parameter is **not decided** — flagged as an open question below.

**Response on success** (illustrative):
```json
{
  "jobId": "3fa2...c9",
  "jobStatus": "IN_PROGRESS"
}
```
HLD does not specify whether the response also includes a Step Functions execution ARN or ID. Since result delivery happens asynchronously over WebSocket (not by the caller polling this endpoint or inspecting the execution directly — see [[High Level Design]] §3.2, §4), an execution ARN may not be strictly necessary in the response, but this is not explicitly ruled in or out by existing docs.

**Response on validation failure** (illustrative, per HLD §3.2's "if any missing: return error to frontend over REST... prompt re-upload of the missing image(s) only"):
```json
{
  "error": "MissingImages",
  "message": "2 of 4 images are missing.",
  "missingFiles": ["file_2.bin", "file_4.bin"]
}
```
The exact error schema (field names, HTTP status code) is not specified anywhere in [[High Level Design]] or [[Data Model]] — this is illustrative only, not a decided contract.

**Other expected error cases** (design-level, not confirmed against any implementation since none exists):
- `jobId` not found in DynamoDB (`GetItem` returns no item) — likely a 404-class response; exact shape undecided.
- DynamoDB read failure (throttling, transient service error) — likely a 500-class response; retry behavior on the Lambda's side is undecided.
- Step Functions `StartExecution` failure (e.g., IAM denial, malformed input, service error) — likely a 500-class response. Whether the Lambda has already flipped `jobStatus` to `IN_PROGRESS` before calling `StartExecution`, and what happens to that status if `StartExecution` then fails, is **not specified anywhere** — see Open Questions below.
- Re-invocation for a `jobId` that's already `IN_PROGRESS`, `SUCCEEDED`, or `FAILED` — behavior undecided; see Open Questions below.

## Env vars / config (plausible, not confirmed)

No implementation exists, so these are inferred from the Lambda's stated responsibilities and the pattern already established by [[Lambda - Presigned URL]] (which uses `UPLOAD_BUCKET_NAME`), not confirmed values:

| Env var (proposed) | Purpose |
|---|---|
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — see [[Data Model]] §2). |
| `UPLOAD_BUCKET_NAME` | S3 bucket to check for the 4 uploaded objects under `uploads/<jobId>/`. Likely the same bucket/env var name used by [[Lambda - Presigned URL]], but not confirmed as shared config. |
| `STATE_MACHINE_ARN` | ARN of the Step Functions state machine to start on successful validation. |

None of these names are fixed in any doc — they should be pinned in the CDK stack when this Lambda is built (per [[High Level Design]] §4's AWS CDK decision), following whatever naming convention the CDK stack establishes.

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **DynamoDB**: `dynamodb:GetItem` and `dynamodb:UpdateItem` scoped to the specific jobs table ARN only — no `Scan`, no wildcard table access. Consistent with [[Data Model]] §3's design rule that every access in this system is a direct key-based operation, never a `Scan`.
- **S3**: read-only access (`s3:ListBucket` scoped to the `uploads/` prefix, and/or `s3:GetObject`/`s3:HeadObject` on `uploads/*`) on the uploads bucket only — this Lambda only needs to confirm object existence, not read/write object contents. Should not have `s3:PutObject` or any access to the separate PDF output bucket.
- **Step Functions**: `states:StartExecution` scoped to the specific state machine ARN only — not a wildcard across all state machines in the account.
- No other AWS API access should be required. As with [[Lambda - Presigned URL]], confirm these scopes once captured in the AWS CDK IaC (per [[High Level Design]] §4) rather than granting broad managed policies.

## Data flow

This Lambda sits between the upload-confirmation write and the Step Functions execution, per [[High Level Design]] §3.2:

```
Frontend
   │  1. authenticate (Cognito) [planned]
   │  2. submit generation request via REST, passing jobId [planned]
   ▼
API Gateway (REST, generation flow — separate from upload flow's) [planned]
   │
   │  3. frontend opens/maintains a WebSocket connection to API Gateway,
   │     authenticated via Cognito (Lambda authorizer on $connect) — opened
   │     right after step 2, for later result delivery only [planned]
   ▼
$connect route handler [planned]
   │  stores { connectionId, uuid/jobId } in the DynamoDB jobs/correlation
   │  table so later steps know which connection to push to
   │  (see High Level Design §3.2; may run before or concurrently with
   │  this Lambda's own steps below — ordering between the two is not
   │  otherwise specified)
   ▼
Lambda: Start Job  ← THIS LAMBDA, PLANNED
   │  4. GetItem on jobs table by jobId → imageUrls[4]        (see Data Model §3.2)
   │  5. Verify all 4 objects present under uploads/<jobId>/ in S3
   │       │
   │       ├─▶ if incomplete: return error over REST (fast, synchronous,
   │       │   well under 30s) — no Step Functions execution started
   │       │
   │       └─▶ if complete: UpdateItem → jobStatus = IN_PROGRESS
   │                         (see Data Model §3.3)
   ▼
Step Functions workflow: StartExecution [planned]
   │
   ├─▶ Bedrock AI → Validate JSON → PDF Lambda (see High Level Design §3.2)
   ▼
(async — result delivered later over WebSocket, not via this Lambda's response)
```

The DynamoDB item this Lambda reads was created earlier by the (also planned, separate) upload-confirmation Lambda, which performs the initial `PutItem` with `jobId`, `imageUrls`, `jobStatus = UPLOADED` right after the frontend confirms all 4 S3 PUTs succeeded (see [[Lambda - Presigned URL]]'s Data flow section and [[Data Model]] §3.1). This Lambda (Start Job) does not perform that initial write — it only reads and then transitions the status forward.

## Open questions & risks

None of the following are resolved by [[High Level Design]] or [[Data Model]] — they're flagged here explicitly rather than presented as decided:

- **Exact request contract undecided**: whether `jobId` arrives as a JSON body field, path parameter, or query-string parameter is not specified anywhere. Should be decided when the generation-flow API Gateway route is designed.
- **Idempotency / re-invocation behavior undecided**: what happens if this Lambda is called twice for the same `jobId` (e.g., a double-click, a client retry) — in particular, if it's already `IN_PROGRESS`. Does it start a second, duplicate Step Functions execution? Return an error? Return the existing execution's status? [[High Level Design]] and [[Data Model]] describe re-triggering generation from `FAILED`/`SUCCEEDED` (§2.3 of Data Model) but say nothing about a call arriving while already `IN_PROGRESS`. This should be resolved before implementation — an unguarded double-start could mean duplicate Bedrock calls (duplicate cost) and a race on which execution's result "wins" the DynamoDB update / WebSocket push.
- **Ordering of the `jobStatus = IN_PROGRESS` update relative to `StartExecution` undecided**: if the DynamoDB `UpdateItem` succeeds but the subsequent `states:StartExecution` call fails, the job record would show `IN_PROGRESS` with no actual execution running — a stuck/ghost state. Whether to update status only after a successful `StartExecution`, or to compensate/roll back on failure, is not specified anywhere and needs a decision.
- **Validation failure response shape undecided**: the exact HTTP status code, error field names, and whether `missingFiles` (or similar) is included, are illustrative only in this page — not confirmed by any doc.
- **Auth — not a live risk today, but required before deployment**: like [[Lambda - Presigned URL]], this Lambda does not exist yet, so there is no reachable endpoint to exploit currently. Once built and fronted by the generation-flow API Gateway + Cognito pairing, Cognito auth is a hard pre-deployment gate — without it, anyone able to invoke this Lambda could start arbitrary (costly) Bedrock-backed Step Functions executions against any `jobId`. Treat "add Cognito auth" as a pre-deployment gate, not a backlog item, consistent with the same posture already established on [[Lambda - Presigned URL]].
- **Response payload re: Step Functions execution ARN undecided**: whether the success response includes the execution ARN/ID for diagnostic purposes is not specified — see the Expected input/output section above.

## Related Pages

- [[Lambda - Presigned URL]] — the implemented Lambda whose UUID prefix this Lambda consumes; also the reference structure this page mirrors
- [[Lambda - PDF Generation]] — the pipeline's terminal step, reached via Step Functions after this Lambda starts the execution
- [[Data Model]] — DynamoDB schema and access patterns this Lambda reads/writes (§2.2, §2.3, §3.2, §3.3)
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs (§2, §3.2, §4)
- [[Home]] — project overview and current status
