# Lambda: Upload Confirmation

**Status: Planned** — not yet built. There is no `backend/` module for this Lambda in the repo; everything on this page is design-level, derived from [[High Level Design]] and [[Data Model]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

## Purpose

Triggered by the frontend once all 4 S3 `PUT`s (against the presigned URLs issued by [[Lambda - Presigned URL]]) have succeeded against the `uploads/<uuid>/` prefix. This Lambda is the **first write** to the DynamoDB jobs/correlation table for a given job — [[Lambda - Presigned URL]] only issues presigned URLs and does not touch DynamoDB (per [[Data Model]] §2.2's "Schema inconsistency found and resolved").

On invocation it:

1. Receives the `jobId` (the upload UUID) from the frontend. **Confirmed**: the frontend does **not** pass `imageUrls` — this Lambda resolves them itself by listing S3 under the `uploads/<jobId>/` prefix (see **Request contract**, confirmed, below).
2. **Confirmed**: independently verifies that all 4 expected objects are actually present under that prefix before writing anything to DynamoDB — it does not simply trust the frontend's report that the uploads succeeded. This exists because objects can be removed between one Lambda's check and another's (e.g. a race with [[Lambda - Periodic Cleanup]], a retried/expired presigned URL, or a manual deletion) — trusting a point-in-time client report isn't enough on its own.
3. Creates the job's DynamoDB item via `PutItem`: `jobId`, `imageUrls`, `jobStatus = UPLOADED`, `createdAt`, `updatedAt`, `ttl` (per [[Data Model]] §2.2, §3.1). `connectionId`, `pdfUrl`, and `errorMessage` are **not** set at this point — left absent, not null (per [[Data Model]] §2.2, §4's "absence vs. null" note).
4. Returns success to the frontend.

Once this Lambda has confirmed the record exists, the frontend proceeds to (a) open the WebSocket connection for later async result delivery, and (b) call [[Lambda - Start Job]] to actually kick off generation. **This Lambda does not itself trigger [[Lambda - Start Job]] or open the WebSocket connection — both are separate, frontend-driven next steps**, per [[High Level Design]] §3.2's upload → generate flow. **Confirmed ordering**: the frontend must not open the WebSocket connection until this Lambda has returned success — see **Ordering vs. WebSocket `$connect`** below.

**Decided ownership (per [[Data Model]] §2.2)**: this is a small, dedicated Lambda, kept deliberately separate from [[Lambda - Presigned URL]] so that Lambda stays single-purpose (issuing presigned PUT URLs only), rather than being extended with a second responsibility (writing to DynamoDB).

**Relationship to [[Lambda - Start Job]]**: [[Lambda - Start Job]] is the *first Lambda to read* this item (`GetItem`, per [[Data Model]] §3.2); this Lambda is the *only* Lambda that creates it (`PutItem`). If `GetItem` in Start Job ever returns no item for a given `jobId`, that's treated there as a genuine error — i.e., Start Job assumes this Lambda has already run successfully by the time it's called (see [[Lambda - Start Job]]'s "DynamoDB item ownership" note).

## Expected input / output

**Trigger / invocation mechanism (confirmed)**: fronted by its **own, dedicated REST API** in API Gateway — **not** shared with [[Lambda - Presigned URL]]'s API (see **API Gateway placement**, confirmed, below). Called directly by the frontend after all 4 S3 `PUT`s succeed. Exact resource path/stage naming is not yet pinned — to be decided in the CDK stack.

**Request contract (confirmed): `jobId` only.**
```json
{
  "jobId": "3fa2...c9"
}
```
The frontend does **not** supply `imageUrls`. This Lambda derives them itself by listing S3 objects under the `uploads/<jobId>/` prefix (`s3:ListBucket`/`ListObjectsV2` scoped to that prefix). Exact object-key naming convention under that prefix (fixed filenames vs. frontend-chosen names) is **not pinned by any doc** — noted as a residual gap in Open Questions.

**Response on success** (illustrative — exact status code still not pinned):
- **200 OK / 201 Created**
```json
{
  "jobId": "3fa2...c9",
  "jobStatus": "UPLOADED"
}
```

**Idempotency on duplicate confirmation (confirmed)**: if this Lambda is invoked twice for the same `jobId` (e.g., a frontend retry after a dropped response), the second call does **not** overwrite the existing item and does **not** error — it returns the **same response as the first, successful call** (i.e. `{ jobId, jobStatus: "UPLOADED" }` reflecting the item as it was originally created). Implementation shape (not yet pinned, but consistent with this behavior): a conditional `PutItem` with `ConditionExpression: attribute_not_exists(jobId)`; on a `ConditionalCheckFailedException`, fall back to a `GetItem` on the same `jobId` and return a 200 built from the existing item rather than treating the collision as an error.

**Response on other failure cases** (illustrative, status codes not yet pinned):

| Case | Status | Notes |
|---|---|---|
| Missing/malformed `jobId` in body | 400 | e.g. `{ "error": "InvalidRequest", "message": "jobId is required" }` |
| Fewer than 4 objects present under `uploads/<jobId>/` in S3 | 422 | **Confirmed this Lambda performs this check** (see Purpose, step 2). Mirrors the shape of [[Lambda - Start Job]]'s own 422 case; exact response body illustrative. |
| DynamoDB transient failure | 500 | No special retry loop planned beyond AWS SDK defaults, consistent with the posture taken by [[Lambda - Start Job]] for its own DynamoDB calls. |
| S3 transient failure while listing/checking the prefix | 500 | Same posture — no bespoke retry loop planned. |

## Env vars / config (plausible, not confirmed)

| Env var (proposed) | Purpose |
|---|---|
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — [[Data Model]] §2), for the initial `PutItem` and the idempotency-path `GetItem`. |
| `UPLOAD_BUCKET_NAME` | S3 bucket to list/check for the 4 uploaded objects under `uploads/<jobId>/`. **Now always required** (not conditional) since this Lambda always resolves `imageUrls` itself and always verifies presence — see confirmed behavior above. Likely the same bucket/env var used by [[Lambda - Presigned URL]] and [[Lambda - Start Job]], not confirmed as shared config. |

None of these names are fixed in any doc — they should be pinned in the CDK stack when this Lambda is built (per [[High Level Design]] §4's AWS CDK decision).

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **DynamoDB**: `dynamodb:PutItem` **and** `dynamodb:GetItem`, scoped to the specific jobs table ARN only — `GetItem` is now required for the confirmed idempotency fallback (return the original item's data on a duplicate confirmation), not just an optional extra. No `Scan`, no wildcard table access, consistent with [[Data Model]] §3's "every access is a direct key-based operation" rule.
- **S3**: `s3:ListBucket` scoped to the `uploads/` prefix (needed to resolve `imageUrls` by listing `uploads/<jobId>/`), plus `s3:GetObject`/`s3:HeadObject` on `uploads/*` if per-object metadata is needed beyond a listing. Read-only, uploads bucket only — mirrors [[Lambda - Start Job]]'s own scoping. No `s3:PutObject`, and no access to the generation-output or PDF-output buckets.
- **No other AWS API access should be required.** As with the other planned Lambdas, confirm these scopes once captured in the AWS CDK IaC (per [[High Level Design]] §4) rather than granting broad managed policies.
- **Auth / deployment posture**: Cognito in front of this endpoint is a pre-deployment gate, same as every other planned Lambda — **confirmed not critical for now** (deferred, no live risk since nothing is built yet). Treat as a must-fix before real deployment: without it, anyone able to reach the endpoint could create arbitrary job records ahead of a real upload.

## Ordering vs. WebSocket `$connect` (confirmed)

The frontend opens its WebSocket connection **only after** this Lambda has returned a successful response — never before. This closes the ordering gap flagged on [[Lambda - Start Job]]'s Open Questions (whether `$connect`'s `UpdateItem` on `connectionId` could race ahead of this Lambda's `PutItem`).

**Confirmed guard**: the `$connect` handler's write to DynamoDB (`UpdateItem` setting `connectionId`) should **fail** if the job item doesn't exist yet for the given `jobId` — e.g. via a `ConditionExpression: attribute_exists(jobId)` on that `UpdateItem`. This means a WebSocket connection attempt for a `jobId` this Lambda hasn't successfully confirmed yet is rejected at the DynamoDB write, rather than silently creating a partial/incorrect item. (This guard is implemented in [[Lambda - WebSocket Connect]], not here — noted on this page because the ordering guarantee originates from this Lambda's contract.)

## Observability (confirmed)

Structured logging to CloudWatch, using **`jobId` as the trace/correlation ID** on every log line this Lambda emits — so a given job's upload-confirmation activity (validation failures, the S3 prefix check, the idempotency fallback path, DynamoDB write result) can be grepped/filtered end-to-end by `jobId` in CloudWatch Logs. Exact structured-log field schema beyond "include `jobId`" is not further specified yet.

## Data flow

```
Frontend
   │  1. PUT 4 images to presigned URLs (uploads/<uuid>/...), issued
   │     earlier by Lambda: Presigned URL [implemented]
   ▼
(all 4 S3 PUTs succeed, verified client-side by the frontend)
   │
   │  2. POST { jobId } to this Lambda's own, dedicated REST API
   ▼
API Gateway (REST, dedicated to this Lambda) [planned]
   ▼
Lambda: Upload Confirmation  ← THIS LAMBDA, PLANNED
   │  3. List S3 under uploads/<jobId>/ → resolve imageUrls,
   │     verify all 4 objects are present
   │       │
   │       ├─▶ fewer than 4 present → 422, stop, no DynamoDB write
   │       ▼
   │  4. PutItem (ConditionExpression: attribute_not_exists(jobId))
   │       │  → jobId, imageUrls, jobStatus = UPLOADED,
   │       │    createdAt, updatedAt, ttl (createdAt + 7 days)
   │       │    (connectionId / pdfUrl / errorMessage left absent)
   │       │
   │       ├─▶ ConditionalCheckFailedException (duplicate confirmation)
   │       │   → GetItem on jobId → return 200 built from the
   │       │     existing item (same response as the first call)
   │       ▼
   │  5. Return 200/201 { jobId, jobStatus: "UPLOADED" }
   ▼
Frontend
   │  6. (only now) open WebSocket connection to API Gateway — the
   │     $connect handler's UpdateItem(connectionId) is conditioned
   │     on attribute_exists(jobId), so a premature connect fails
   │     — see Lambda: WebSocket Connect [planned]
   │  7. call Lambda: Start Job [planned] with the same jobId to
   │     kick off generation
   ▼
Lambda: Start Job [planned]
```

## Open questions & risks

Everything previously open on this page has been answered by the project owner (see confirmed sections above). What remains is implementation detail, not open design:

- **Exact S3 key naming under `uploads/<jobId>/`**: whether the 4 objects use fixed, well-known filenames or frontend-chosen names is still not confirmed by any doc — this affects what the `ListBucket` call returns and how `imageUrls` gets constructed/ordered from it. Needed before implementation, but doesn't change this Lambda's overall shape.
- **Exact conditional-write mechanism**: `ConditionExpression: attribute_not_exists(jobId)` + `GetItem` fallback (as sketched above) is a reasonable shape for the confirmed idempotency behavior, but hasn't been pinned as the literal implementation — an equivalent `GetItem`-first check would satisfy the same confirmed behavior.
- **API Gateway naming**: a dedicated REST API for this Lambda is confirmed, but its name, resource path, and stage are not yet pinned — to be decided in the CDK stack.
- **Structured log field schema**: `jobId` as trace ID is confirmed; the full set of fields/format (e.g. JSON log lines, specific field names for each failure branch) is not yet specified.

## Related Pages

- [[Lambda - Presigned URL]] — the implemented Lambda whose `uploads/<uuid>/` prefix and presigned URLs this Lambda's precondition (4 successful `PUT`s) depends on
- [[Lambda - Start Job]] — the next step in the pipeline; reads the item this Lambda creates, and is the first Lambda to transition `jobStatus` past `UPLOADED`
- [[Lambda - WebSocket Connect]] — owns the `attribute_exists(jobId)` guard described in **Ordering vs. WebSocket `$connect`** above
- [[Data Model]] — DynamoDB schema and access patterns this Lambda writes to (§2.2, §3.1, §4)
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs (§1, §2, §3.2)
- [[Home]] — project overview and current status
