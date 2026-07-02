# Lambda: Presigned URL (`backend/lambda_upload`)

**Status: Implemented** — the one piece of ground truth in the system, so it's worth being precise. See [[Lambdas]] for the full Lambda index and [[High Level Design]] for how this fits into the overall upload flow.

## Purpose

Issues 4 S3 presigned `PUT` URLs per invocation, always exactly 4 regardless of how many file names/content types the caller supplies, all under a single UUID key prefix (`uploads/<uuid>/`). This is what groups a user's 4 reference images together for the (not-yet-built) generation flow to consume (see [[Lambda - Start Job]], [[High Level Design]] §3.2).

## Behavior

- Entry point: `handler.lambda_handler`.
- Required env var `UPLOAD_BUCKET_NAME` — if missing, returns HTTP 500 (`"Server misconfiguration: UPLOAD_BUCKET_NAME is not set."`).
- Optional env var `UPLOAD_URL_EXPIRES_SECONDS`, default `900` (15 minutes).
- **Always generates exactly 4 upload items per invocation.** `fileNames`/`contentTypes` (or singular `fileName`/`contentType`) can come from query-string params or JSON body; body values take precedence over query values when both are present. Missing entries fall back to `file_N.bin` for names and either the first supplied content type or `application/octet-stream` for types.
- **Single UUID prefix per invocation**: a fresh `uuid.uuid4()` is generated every call, and all 4 objects are keyed as `uploads/<uuid>/<safeFileName>`. (S3 has no real folders, only key prefixes — this doc uses "prefix" for the `uploads/<uuid>/` concept; the one exception is the Lambda's actual JSON response field, which is literally named `folder` — see below.)
- File names are sanitized with `os.path.basename()` before being used as S3 keys (prevents path traversal via `../`).
- Returns bucket name, the UUID under the response field named `folder` (an S3 key prefix, not a real folder), the `prefix` string itself, the 4 `{uploadUrl, key, fileName, contentType}` items, and the expiry, as JSON, with permissive CORS headers (`Access-Control-Allow-Origin: *`).
- Uses `s3_client.generate_presigned_url(ClientMethod="put_object", ...)` — no IAM policy conditions (e.g., `s3:x-amz-content-sha256`, max content-length) are enforced beyond what's baked into the presigned URL itself.

## Data flow (upload flow, partially implemented)

```
User (frontend)
   │  1. authenticate (Cognito) [planned]
   ▼
API Gateway [planned]
   │  2. invoke
   ▼
Lambda: presigned URL  ← IMPLEMENTED
   │  3. generate 4 presigned PUT URLs under uploads/<uuid>/
   ▼
Response to frontend: { bucket, folder, prefix, uploadItems[4], expiresIn }
   │
   ▼
Frontend performs 4 direct HTTPS PUTs to S3 using the presigned URLs
   │
   ▼
S3 uploads bucket: uploads/<uuid>/file_1..4  [bucket/IaC planned]
   │
   ▼
Frontend calls a backend endpoint to confirm the upload is complete  [planned]
   ▼
Lambda: upload confirmation (separate Lambda, planned — see below) writes
{ jobId, imageUrls[4], jobStatus: "UPLOADED" } to DynamoDB  [planned]
```

**Resolved**: the DynamoDB write is performed by a Lambda, not directly by the browser — the frontend only triggers it by calling a backend endpoint after all 4 S3 PUTs succeed. **This Lambda (presigned URL) does not perform that write.** The decided owner is a small, dedicated "upload confirmation" Lambda, kept separate so this Lambda stays single-purpose (issuing presigned PUT URLs only). This write is the mechanism for correlating the upload UUID with its 4 image URLs, so the generation flow can resolve "this UUID" → "these images" without the frontend having to re-derive or re-pass raw S3 keys (see [[High Level Design]] §3.2, [[Data Model]] §2.2).

**Terminology note**: the upload-flow UUID *is* the job ID used by the generation flow — there is no separate job-ID minting step. `uuid`, `jobId`, and the S3 key prefix name (`uploads/<uuid>/`) all refer to the exact same value.

## Design considerations & trade-offs

- **Presigned URL security/expiry**: 900s (15 min) default is reasonable for a 4-image upload from a browser, but there's currently no server-side enforcement of file size or content-type at the S3 policy level beyond the `ContentType` param baked into the presigned URL — a malicious client could still PUT an oversized or mismatched-type object. Consider adding `Content-Length` limits via presigned POST (instead of PUT) or S3 bucket policies/conditions if abuse becomes a concern.
- **No auth on this Lambda — not a live risk today, but required before deployment**: the code is not deployed, so there is currently no reachable endpoint for anyone to exploit. Today, without API Gateway/Cognito in front of it, `lambda_upload` can be invoked directly (e.g., via Lambda console/CLI or a temporary Function URL) — there is no authentication layer yet. Once Cognito + API Gateway (or equivalent) are wired in and this is deployed anywhere beyond a trusted local/dev context, auth becomes a hard blocker — otherwise anyone who can invoke the function can mint presigned URLs into the uploads bucket for free, i.e., an open write proxy. Treat "add Cognito auth" as a pre-deployment gate, not a backlog item.
- **IAM least privilege**: this Lambda's execution role should be scoped to `s3:PutObject` on `uploads/*` in the specific bucket only (not `s3:*` or bucket-wide) — worth confirming once this is captured in IaC.
- **S3 lifecycle policy + cleanup Lambda backstop**: uploaded reference images are used only to generate one PDF and must not be retained. An S3 Lifecycle rule expires objects under `uploads/` after 24 hours; the periodic cleanup Lambda (see [[Lambda - Periodic Cleanup]]) acts as a backstop. This also shrinks the blast radius of the no-auth gap above — even an abused endpoint only accumulates junk for at most ~24 hours.

## Open questions & risks

- **No auth today — not a live risk, since the code is not deployed.** There is no reachable endpoint yet for this to be exploited against. **Residual follow-up**: Cognito + API Gateway auth must be added and verified before this Lambda (or [[Lambda - Start Job]]) is deployed anywhere beyond a trusted local/dev context — track this as a pre-deployment checklist item, not an open design question.

## Related Pages

- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[S3 Bucket Specification]] — the uploads bucket's full purpose, access control, and lifecycle detail
- [[Home]] — project overview and current status
