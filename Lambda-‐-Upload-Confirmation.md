# Lambda: Upload Confirmation

**Status: Planned** — not yet built. There is no `backend/` module for this Lambda in the repo; everything on this page is design-level, derived from [[High Level Design]] and [[Data Model]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

## Purpose

Triggered by the frontend once all 4 S3 `PUT`s (against the presigned URLs issued by [[Lambda - Presigned URL]]) have succeeded against the `uploads/<uuid>/` prefix. This Lambda is the **first write** to the DynamoDB jobs/correlation table for a given job — [[Lambda - Presigned URL]] only issues presigned URLs and does not touch DynamoDB (per [[Data Model]] §2.2's "Schema inconsistency found and resolved").

On invocation it:

1. Receives the `jobId` (the upload UUID) — and, depending on the request contract (see Open Questions), either the 4 `imageUrls` or enough information to derive them — from the frontend.
2. Creates the job's DynamoDB item via `PutItem`: `jobId`, `imageUrls`, `jobStatus = UPLOADED`, `createdAt`, `updatedAt`, `ttl` (per [[Data Model]] §2.2, §3.1). `connectionId`, `pdfUrl`, and `errorMessage` are **not** set at this point — left absent, not null (per [[Data Model]] §2.2, §4's "absence vs. null" note).
3. Returns success to the frontend.

Once this Lambda has confirmed the record exists, the frontend proceeds to (a) open the WebSocket connection for later async result delivery, and (b) call [[Lambda - Start Job]] to actually kick off generation. **This Lambda does not itself trigger [[Lambda - Start Job]] or open the WebSocket connection — both are separate, frontend-driven next steps**, per [[High Level Design]] §3.2's upload → generate flow.

**Decided ownership (per [[Data Model]] §2.2)**: this is a small, dedicated Lambda, kept deliberately separate from [[Lambda - Presigned URL]] so that Lambda stays single-purpose (issuing presigned PUT URLs only), rather than being extended with a second responsibility (writing to DynamoDB).

**Relationship to [[Lambda - Start Job]]**: [[Lambda - Start Job]] is the *first Lambda to read* this item (`GetItem`, per [[Data Model]] §3.2); this Lambda is the *only* Lambda that creates it (`PutItem`). If `GetItem` in Start Job ever returns no item for a given `jobId`, that's treated there as a genuine error — i.e., Start Job assumes this Lambda has already run successfully by the time it's called (see [[Lambda - Start Job]]'s "DynamoDB item ownership" note).

## Expected input / output (design-level — nothing implemented yet)

**Trigger / invocation mechanism**: fronted by the upload flow's API Gateway (REST — the same or a sibling API to the one [[Lambda - Presigned URL]] sits behind; **not confirmed which**, see Open Questions), called directly by the frontend after all 4 S3 `PUT`s succeed.

**Request contract — not fully confirmed.** At minimum, `jobId`:
```json
{
  "jobId": "3fa2...c9"
}
```
Whether the frontend also passes the 4 `imageUrls` explicitly in the body, or whether this Lambda derives them itself from the well-known `uploads/<jobId>/` naming convention (e.g., by listing the prefix, or by assuming 4 fixed filenames), is **undecided** — see Open Questions. [[Data Model]] §2.2 describes `imageUrls` as "the 4 S3 object URLs/keys under `uploads/<jobId>/`... resolved by [[Lambda - Start Job]]" when discussing the *read* side, but doesn't pin down which side (frontend or this Lambda) resolves/supplies them at *write* time.

**Response on success** (illustrative):
- **200 OK / 201 Created** (exact code not decided)
```json
{
  "jobId": "3fa2...c9",
  "jobStatus": "UPLOADED"
}
```

**Response on failure** (illustrative, not confirmed anywhere):

| Case | Status | Notes |
|---|---|---|
| Missing/malformed `jobId` in body | 400 | e.g. `{ "error": "InvalidRequest", "message": "jobId is required" }` |
| Fewer than 4 objects actually present under `uploads/<jobId>/` in S3 (if this Lambda chooses to verify — see Open Questions) | 422 | Mirrors the shape of [[Lambda - Start Job]]'s own 422 case, but whether this Lambda performs this check at all is undecided. |
| `PutItem` called twice for the same `jobId` (duplicate confirmation) | undecided | See Open Questions — overwrite vs. conditional write vs. treat-as-idempotent-success are all open. |
| DynamoDB transient failure | 500 | No special retry loop planned beyond AWS SDK defaults, consistent with the posture taken by [[Lambda - Start Job]] for its own DynamoDB calls. |

## Env vars / config (plausible, not confirmed)

| Env var (proposed) | Purpose |
|---|---|
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — [[Data Model]] §2), for the initial `PutItem`. |
| `UPLOAD_BUCKET_NAME` | S3 bucket to check for the 4 uploaded objects under `uploads/<jobId>/`, **only if** this Lambda verifies object presence itself rather than trusting the frontend's report that all 4 `PUT`s succeeded — see Open Questions. Likely the same bucket/env var used by [[Lambda - Presigned URL]] and [[Lambda - Start Job]], not confirmed as shared config. |

None of these names are fixed in any doc — they should be pinned in the CDK stack when this Lambda is built (per [[High Level Design]] §4's AWS CDK decision).

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **DynamoDB**: `dynamodb:PutItem` scoped to the specific jobs table ARN only — no `Scan`, no wildcard table access, consistent with [[Data Model]] §3's "every access is a direct key-based operation" rule. No `GetItem`/`UpdateItem` needed unless a duplicate-confirmation guard (see Open Questions) requires a conditional check first.
- **S3**: if this Lambda verifies object presence itself (undecided — see Open Questions), read-only access (`s3:ListBucket` scoped to the `uploads/` prefix, and/or `s3:HeadObject`/`s3:GetObject` on `uploads/*`) on the uploads bucket only, mirroring [[Lambda - Start Job]]'s own scoping. No `s3:PutObject`, and no access to the generation-output or PDF-output buckets.
- **No other AWS API access should be required.** As with the other planned Lambdas, confirm these scopes once captured in the AWS CDK IaC (per [[High Level Design]] §4) rather than granting broad managed policies.
- **Auth / deployment posture**: like [[Lambda - Start Job]], Cognito auth in front of this endpoint is a pre-deployment gate, not yet live since nothing is built. Without it, anyone able to reach the endpoint could create arbitrary job records ahead of a real upload.

## Data flow

```
Frontend
   │  1. PUT 4 images to presigned URLs (uploads/<uuid>/...), issued
   │     earlier by Lambda: Presigned URL [implemented]
   ▼
(all 4 S3 PUTs succeed, verified client-side by the frontend)
   │
   │  2. POST jobId (and possibly imageUrls) to this Lambda's endpoint
   ▼
API Gateway (REST, upload flow) [planned]
   ▼
Lambda: Upload Confirmation  ← THIS LAMBDA, PLANNED
   │  3. (optional, undecided) verify all 4 objects present under
   │     uploads/<jobId>/ in S3 before writing — see Open Questions
   │  4. PutItem → jobId, imageUrls, jobStatus = UPLOADED,
   │              createdAt, updatedAt, ttl (createdAt + 7 days)
   │              (connectionId / pdfUrl / errorMessage left absent)
   │  5. Return 200/201 { jobId, jobStatus: "UPLOADED" }
   ▼
Frontend
   │  6. open WebSocket connection to API Gateway (for later async
   │     result delivery) — see Lambda: WebSocket Connect [planned]
   │  7. call Lambda: Start Job [planned] with the same jobId to
   │     kick off generation
   ▼
Lambda: Start Job [planned]
```

## Open questions & risks

None of the following are resolved by [[High Level Design]] or [[Data Model]] — flagged here explicitly rather than presented as decided:

- **Request contract undecided**: whether the frontend sends `imageUrls` explicitly, or this Lambda derives them from the `uploads/<jobId>/` prefix convention (e.g., via `s3:ListBucket`, or by assuming 4 fixed, well-known filenames), is not specified anywhere. This determines whether this Lambda needs S3 read access at all.

**Answer** Lambda will read files in S3 by prefix.

- **Whether this Lambda re-verifies S3 object presence undecided**: [[Lambda - Start Job]] independently re-verifies all 4 objects exist before proceeding (per [[Data Model]] §3.2's "DynamoDB is the index of what should be there, S3 remains the source of truth"). It's not decided whether this Lambda *also* verifies at confirmation time (defense in depth against a frontend that lies about upload success), or trusts the frontend's report entirely and leaves all verification to Start Job.

**Answer** lambda will check that because files can be delet betwee lambda's execution

- **Duplicate/retried confirmation undecided**: if this Lambda is called twice for the same `jobId` (e.g., a frontend retry after a dropped response), whether the second `PutItem` silently overwrites the first, is guarded by a conditional write (`attribute_not_exists(jobId)`), or is treated as an idempotent no-op/success, is not specified. This is the same class of idempotency gap already flagged on [[Lambda - Start Job]] and [[Lambda - Bedrock Generation]].

**Answer** lambda should return the same answer as it is first call.

- **Ordering vs. WebSocket `$connect`**: [[Lambda - Start Job]]'s own Open Questions already flag that the ordering between the `$connect` handler's write (`connectionId`) and Start Job's `GetItem`/`UpdateItem` sequence is unspecified. The same applies one step earlier here — the job item must exist (created by this Lambda) before `$connect`'s `UpdateItem` on `connectionId` can succeed against a real item, but no explicit ordering/race-handling guidance exists yet for "WebSocket connects before Upload Confirmation's `PutItem` lands."

**Answer** webcocket should be opened after this lambda sucess execution. If Start Job lambda will try to store connection id in bynamoDB for nonexist job id it should fail. 

- **API Gateway placement undecided**: whether this Lambda sits behind the same REST API as [[Lambda - Presigned URL]] (both being "upload flow" components per [[High Level Design]] §1/§2) or a separate one is not explicitly confirmed anywhere.

**Answer** spetial api will be created for this lambda in api gateway

- **Auth**: Cognito is planned but not live yet, same pre-deployment-gate caveat as every other planned Lambda in this design.

**Answer** it is not critical now.

- **Observability**: no structured logging/tracing convention defined yet for this Lambda specifically (per [[High Level Design]] §4's general observability recommendation).

**Answer** Use log and cloud watch. use jobId as trace id in logger

## Related Pages

- [[Lambda - Presigned URL]] — the implemented Lambda whose `uploads/<uuid>/` prefix and presigned URLs this Lambda's precondition (4 successful `PUT`s) depends on
- [[Lambda - Start Job]] — the next step in the pipeline; reads the item this Lambda creates, and is the first Lambda to transition `jobStatus` past `UPLOADED`
- [[Data Model]] — DynamoDB schema and access patterns this Lambda writes to (§2.2, §3.1, §4)
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs (§1, §2, §3.2)
- [[Home]] — project overview and current status
