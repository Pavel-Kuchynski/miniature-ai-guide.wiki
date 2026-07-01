# High Level Design

This page describes the target AWS architecture for **Miniature AI Guide** and clearly separates what is **implemented today** from what is **planned**. It expands on the diagram in [[Home]] with component responsibilities, data flow, security/reliability considerations, and open risks — written from an AWS Well-Architected perspective.

> **Status at a glance**: only the presigned-upload-URL Lambda (`backend/lambda_upload`) exists today. Everything else below — frontend hosting, Cognito, the "start job" Lambda, Step Functions, Bedrock invocation, JSON validation, the PDF Lambda, and infra-as-code — is **planned, not built**. Where this page describes planned pieces, it deliberately stays at the level of detail already implied by `docs/globalIdea.md` and `docs/progect_structure.md`, rather than inventing implementation specifics.

> **Note on decisions recorded here**: the "(decided)" design points throughout this page (DynamoDB single-table correlation, WebSocket no-fallback delivery, the 24h/5-day S3 lifecycle split, AWS CDK over Terraform, single-region, etc.) come from direct discussion with the project owner. They have **not yet been reflected back into `docs/globalIdea.md` or `docs/progect_structure.md`** in the main repo — those files still show their original, pre-discussion framing (e.g., `progect_structure.md` still lists `terraform/ (или cdk)` as an open choice). Treat this wiki page as the current source of truth for these decisions until the main-repo docs are updated to match.

## 1. System Context & Actors

**Primary actor**: an end user who wants a step-by-step painting guide for a physical miniature model.

**Two user-initiated flows**, fronted by three independent API Gateway + Cognito surfaces — upload REST, generation-submit REST, and result-delivery WebSocket (see §2, §4) — all authenticating against the same Cognito user pool:

1. **Upload flow** — the user submits 4 reference images (e.g., front/back/side/top of the miniature, or box-art + sculpt photos) so the system has visual material to reason over.
2. **Generation flow** — once the 4 images are uploaded, the user triggers guide generation; the system orchestrates AI analysis and produces a downloadable PDF.

There is no indication (in docs or code) of multi-tenant organizations, roles, or admin actors — this is a single-user-per-request model, with Cognito providing per-user identity/auth rather than any role-based access control.

## 2. Component Breakdown

*Status legend*: **Planned** = not yet started. **Planned †** = not yet built, but already implicitly depended on by shipped code today (e.g., `lambda_upload` already assumes this piece's existence via an env var or key convention) — a lightweight marker for "higher-priority planned," applied consistently below.

| Component | Status | Purpose |
|---|---|---|
| Frontend (S3-hosted static site) | Planned | Serves the UI where a user uploads 4 images and requests/downloads a guide. `docs/progect_structure.md` reserves a `frontend/` folder; no code exists yet. |
| API Gateway + Cognito (upload flow) | Planned | Authenticates the user and exposes the endpoint that fronts the presigned-URL Lambda. |
| API Gateway + Cognito (generation flow) | Planned | Authenticates the user and exposes the endpoint that fronts the "start job" Lambda. Documented as a *separate* API Gateway + Cognito pairing in `docs/globalIdea.md`, distinct from the upload flow's. |
| **Lambda: presigned URL (`backend/lambda_upload`)** | **Implemented** | Issues 4 S3 presigned `PUT` URLs per invocation, always exactly 4 regardless of how many file names/content types the caller supplies. See §2.1 for exact behavior. |
| Lambda: start job | Planned | Receives the generation request (referencing the `uploads/<uuid>/` prefix from the upload flow), looks up the UUID in DynamoDB to resolve image URLs, validates all 4 images are present in S3, and starts a Step Functions execution (see §3.2, §4). |
| Lambda: periodic cleanup (S3 lifecycle backstop) | Planned | Runs on an EventBridge schedule to catch any `uploads/` objects the S3 Lifecycle rule misses (clock skew, rule misconfiguration, objects written just before a rule change). Backstop only — the primary expiry mechanism is the S3 Lifecycle policy itself (see §4). |
| **DynamoDB — jobs/correlation table** | Planned † | Single table keyed by upload UUID, storing the list of uploaded image URLs and the generation job status. Written by the upload flow right after the 4 images are uploaded; read by the "start job" Lambda to resolve `uuid → image URLs`; also updated by the generation pipeline with final status/PDF location. No longer polled by the frontend directly (see §3.2) — extended to also track the active WebSocket connection ID per job/user so the backend knows where to push the completion notification (see the WebSocket API row below). Decided approach for correlating "these 4 uploaded images" with "this generation job" (see §4, §5). |
| **API Gateway WebSocket API (result delivery)** | Planned | Pushes the PDF-ready notification (or failure) to the frontend once the generation pipeline finishes, replacing REST polling for job status. Fronted by a Cognito-authenticated `$connect` route so only authenticated users can open a connection. Requires a connection-management mechanism — this reuses/extends the jobs/correlation DynamoDB table above with a `connectionId` (and reverse lookup by `jobId`/`uuid`) so the PDF Lambda / Step Functions completion step knows which open connection to push to. See §4 for trade-offs and §5 for the fallback question this raises. |
| `$connect` route handler (Lambda-backed) | Planned | Backs the WebSocket API's `$connect` route. Acts as the Lambda authorizer validating the Cognito token (so only authenticated users can open a connection), and on success stores `{ connectionId, uuid/jobId }` in the DynamoDB jobs/correlation table (see §3.2). |
| `$disconnect` route handler (Lambda-backed) | Planned | Backs the WebSocket API's `$disconnect` route. Clears/nulls the `connectionId` attribute on the associated DynamoDB job record when a connection closes normally. This is one of two `connectionId`-clearing paths — see the `GoneException` handling described in the PDF Lambda row and §4. |
| Step Functions workflow | Planned | Orchestrates the generation pipeline: invoke Bedrock, validate the JSON result, then invoke the PDF Lambda. Applies a retry policy (up to 3 retries with exponential backoff) around the Bedrock/JSON-validation steps before surfacing a failure to the frontend via the WebSocket push (see below). `docs/globalIdea.md` draws Bedrock and "Validate JSON" as parallel-looking branches that both feed into PDF generation — the exact state machine (Task/Choice/Retry/Catch states) is not yet designed, but the retry policy is decided (see §4). |
| Bedrock AI | Planned | Multimodal foundation model call(s) that analyze the 4 reference images and produce a structured (JSON) step-by-step painting plan. Specific model choice is not yet decided (see §4). |
| Validate JSON | Planned | A gate that checks Bedrock's output conforms to the schema the PDF Lambda expects, before any PDF is generated (see §4). |
| PDF Lambda | Planned | Renders the validated JSON plan into a PDF painting guide and stores it in the output bucket; updates the DynamoDB job record's status/PDF location; on success, looks up the job's active WebSocket connection ID and pushes the presigned PDF GET URL to the frontend via `apigatewaymanagementapi:PostToConnection`. On pipeline failure (retries exhausted), the same push mechanism (invoked from the Step Functions `Catch` path rather than the PDF Lambda) delivers the error instead. If `PostToConnection` raises `GoneException` (connection already gone), the `connectionId` attribute is cleared/nulled on that job's DynamoDB record immediately as part of handling the exception — this is treated as a soft failure, not a job failure. The DynamoDB TTL attribute (see §4) is a backstop for any other staleness (e.g., a connection that went stale without ever triggering a `PostToConnection` call), not the primary cleanup mechanism for the `GoneException` case. |
| S3 — uploads bucket | Planned † (bucket itself doesn't exist as IaC yet; the Lambda already assumes one via `UPLOAD_BUCKET_NAME`) | Stores the 4 reference images under a per-request UUID key prefix: `uploads/<uuid>/<fileName>`. Subject to a 24-hour S3 Lifecycle expiry policy plus the periodic cleanup Lambda backstop above (see §4). |
| S3 — PDF output bucket | Planned | A **separate** bucket (distinct from the uploads bucket) that stores generated PDFs. Never made public; the backend hands the frontend a presigned GET URL so the user can download the PDF directly from S3. Subject to its own S3 Lifecycle policy expiring objects after **5 days** — a separate bucket/policy from the uploads bucket's 24-hour expiry (see §4, §5). |
| Infra-as-code (AWS CDK) | Planned | `docs/progect_structure.md` reserves the folder; **decided**: AWS CDK (TypeScript or Python), not Terraform — see §4. |

### 2.1 What `lambda_upload` actually does today

This is the one piece of ground truth in the system, so it's worth being precise:

- Entry point: `handler.lambda_handler`.
- Required env var `UPLOAD_BUCKET_NAME` — if missing, returns HTTP 500 (`"Server misconfiguration: UPLOAD_BUCKET_NAME is not set."`).
- Optional env var `UPLOAD_URL_EXPIRES_SECONDS`, default `900` (15 minutes).
- **Always generates exactly 4 upload items per invocation.** `fileNames`/`contentTypes` (or singular `fileName`/`contentType`) can come from query-string params or JSON body; body values take precedence over query values when both are present. Missing entries fall back to `file_N.bin` for names and either the first supplied content type or `application/octet-stream` for types.
- **Single UUID prefix per invocation**: a fresh `uuid.uuid4()` is generated every call, and all 4 objects are keyed as `uploads/<uuid>/<safeFileName>` — this is what groups a user's 4 reference images together for the (not-yet-built) generation flow to consume. (S3 has no real folders, only key prefixes — this doc uses "prefix" throughout for the `uploads/<uuid>/` concept; the one exception is the Lambda's actual JSON response field, which is literally named `folder` — see below.)
- File names are sanitized with `os.path.basename()` before being used as S3 keys (prevents path traversal via `../`).
- Returns bucket name, the UUID under the response field named `folder` (an S3 key prefix, not a real folder), the `prefix` string itself, the 4 `{uploadUrl, key, fileName, contentType}` items, and the expiry, as JSON, with permissive CORS headers (`Access-Control-Allow-Origin: *`).
- Uses `s3_client.generate_presigned_url(ClientMethod="put_object", ...)` — no IAM policy conditions (e.g., `s3:x-amz-content-sha256`, max content-length) are enforced beyond what's baked into the presigned URL itself.

## 3. Data Flow

### 3.1 Upload flow (partially implemented)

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
Frontend writes { uuid, imageUrls[4], jobStatus: "uploaded" } to DynamoDB  [planned]
```

Today, without API Gateway/Cognito in front of it, `lambda_upload` can be invoked directly (e.g., via Lambda console/CLI or a temporary Function URL) — there is no authentication layer yet. This is not a live security risk today because **the code is not deployed** — there is no running endpoint for anyone to invoke. It becomes a required item, not just a nice-to-have, before any deployment: Cognito + API Gateway (or equivalent auth) must be in front of this Lambda before it is ever exposed off a trusted local/dev context (see §5).

The DynamoDB write is decided as the mechanism for correlating the upload UUID with its 4 image URLs, so the generation flow (§3.2) can resolve "this UUID" → "these images" without the frontend having to re-derive or re-pass raw S3 keys.

### 3.2 Generation flow (fully planned, not built)

**Terminology note**: the upload-flow UUID *is* the job ID — there is no separate job-ID minting step. Throughout this section and elsewhere in this doc, `uuid`, `jobId`, and the S3 key prefix name (`uploads/<uuid>/`) all refer to the exact same value; the generation flow simply reuses the upload UUID as its job identifier.

Two channels are now involved: a REST call to **submit** the job (unchanged, still short-lived/synchronous), and a **WebSocket connection** used purely to **deliver the result**, because the AI generation pipeline routinely runs past the ~30s timeout REST/API Gateway can hold open. Polling DynamoDB via REST for status is removed — the frontend no longer asks "is it done yet?"; the backend tells it.

```
User (frontend)
   │  1. authenticate (Cognito) [planned]
   ▼
   │  2. submit generation request via REST, passing the uuid [planned]
   ▼
API Gateway (REST) [planned]
   ▼
Frontend opens/maintains a WebSocket connection to API Gateway
WebSocket API, authenticated via Cognito (Lambda authorizer on $connect) [planned]
   │  — opened right after the generation request is submitted (step 2 above),
   │    not proactively on page load, since the connection is only needed once
   │    there is a job to receive a result for
   ▼
$connect route handler [planned] (Lambda-backed, see §2)
   │  stores { connectionId, uuid/jobId } in the DynamoDB jobs/correlation
   │  table (extended with a connectionId attribute) so later steps know
   │  which connection to push to
   ▼
Lambda: start job [planned]
   │  3. lookup uuid in DynamoDB → imageUrls[4] [planned]
   │  4. validate: all 4 images present under uploads/<uuid>/ in S3 [planned]
   │       │
   │       └─▶ if any missing: return error to frontend over REST (this check
   │           is fast/synchronous, well under 30s), prompt re-upload of the
   │           missing image(s) only — no Step Functions execution started
   ▼
Step Functions workflow [planned]
   │
   ├─▶ Bedrock AI: analyze 4 images → structured JSON plan [planned]
   │     (Retry: up to 3 attempts, exponential backoff, on Bedrock throttling/errors)
   │
   ├─▶ Validate JSON: schema-check the plan before rendering [planned]
   │     (Retry: up to 3 attempts, exponential backoff, on validation failure)
   │
   │   If retries are exhausted at either step: job status in DynamoDB is set
   │   to "failed", and the backend looks up the job's active connectionId and
   │   pushes an error message over the WebSocket connection (Catch path) —
   │   no PDF is generated. User can retrigger generation from the same uuid.
   │
   └─▶ PDF Lambda: render validated JSON → PDF [planned]
   ▼
S3 — PDF output bucket (separate from uploads bucket): generated PDF [planned]
   │  5. PDF Lambda generates an S3 presigned GET URL, updates DynamoDB job
   │     status → "complete" + PDF location [planned]
   ▼
Backend looks up the job's active connectionId in DynamoDB and pushes a
message over the WebSocket connection containing the presigned PDF GET
URL (apigatewaymanagementapi:PostToConnection) [planned]
   ▼
Frontend receives the push and lets the user download the PDF directly
from S3 via the presigned URL [planned]
```

No code, state machine definition, or IAM roles exist for this flow yet. The DynamoDB lookup, the pre-generation "all 4 images present" validation, the Step Functions retry policy, the presigned-GET PDF delivery, and the REST-submit/WebSocket-push split are now decided design points (see §4, §5) — what remains open is the exact state machine shape (Task/Choice/Retry/Catch states) and the JSON schema Bedrock's output must satisfy. The reconnect/fallback question (what happens if the user misses the WebSocket push) is now decided: there is no fallback (see §4, §5).

This also explicitly covers the case where the pipeline completes but there is **no active `connectionId`** for the job at delivery time (e.g., the user never (re)opened the WebSocket connection, or it was already stale/disconnected) — this falls under the exact same "no fallback, best-effort" decision described above and in §4/§5: the push attempt is made once, and if there's no live connection to push to, the result is not otherwise recoverable except by re-triggering generation from the same uuid.

Two intentionally different error-delivery paths exist for two different failure classes: **pre-flight synchronous validation errors** (e.g., step 4's "missing image(s)" check) are returned directly over REST, since that check completes well within the ~30s API Gateway timeout; **asynchronous pipeline results** — both success (PDF link) and failure (retries exhausted) — are delivered over the WebSocket push, since Step Functions/Bedrock routinely exceed that timeout. These are not competing or overlapping mechanisms; they're deliberately split by which failure class they handle.

## 4. Key Design Considerations & Trade-offs

These are the points an AWS architect should weigh as each planned piece gets built:

- **Presigned URL security/expiry**: 900s (15 min) default is reasonable for a 4-image upload from a browser, but there's currently no server-side enforcement of file size or content-type at the S3 policy level beyond the `ContentType` param baked into the presigned URL — a malicious client could still PUT an oversized or mismatched-type object. Consider adding `Content-Length` limits via presigned POST (instead of PUT) or S3 bucket policies/conditions if abuse becomes a concern.
- **No auth on the upload Lambda — not a live risk today, but required before deployment**: the code is not deployed, so there is currently no reachable endpoint for anyone to exploit. Once Cognito + API Gateway (or equivalent) are wired in and this is deployed anywhere beyond a trusted local/dev context, auth becomes a hard blocker — otherwise anyone who can invoke the function can mint presigned URLs into the uploads bucket for free, i.e., an open write proxy. Treat "add Cognito auth" as a pre-deployment gate, not a backlog item.
- **DynamoDB as the upload↔job correlation/state store (decided, see §2's jobs/correlation table row)**: a single table, keyed by upload UUID, stores the 4 image URLs and the generation job status; it's written once by the upload flow and then read/updated throughout the generation flow (lookup on job start, status updates from Step Functions/PDF Lambda, connection lookup for the WebSocket push). Trade-offs to carry into the CDK implementation:
  - *Single-table design*: one item per UUID with attributes for `imageUrls`, `status`, `connectionId`, and eventually `pdfUrl`/`pdfKey` is sufficient at this scale — no need for a multi-entity single-table pattern (GSIs, composite sort keys) given the 1:1 UUID→job relationship. Keep it simple until there's a reason (e.g., job history per user) to add access patterns.
  - *TTL for cleanup*: add a DynamoDB TTL attribute (e.g., 24–48 hours after creation) so stale job records are auto-purged in step with the S3 lifecycle expiry below, rather than growing the table unbounded. The same TTL/cleanup posture should also cover stale `connectionId` values (see the WebSocket bullet below) so a dead connection doesn't linger indefinitely.
  - *Cost*: on-demand capacity mode is the right default for a pet-project-scale, spiky-traffic table — pay-per-request avoids provisioning guesswork and keeps idle cost at zero, which matters given the single-region/cost-driven posture (see below).
- **WebSocket push for result delivery instead of REST polling (decided)**: since the generation pipeline routinely exceeds the ~30s API Gateway REST/Lambda synchronous timeout, the frontend no longer polls DynamoDB via REST for job status. Instead, it opens an API Gateway WebSocket connection (right after submitting the generation request) and the backend pushes the final result (PDF link on success, error on failure) once Step Functions completes. Trade-offs to weigh:
  - *Avoids polling overhead and long-held REST connections*: no repeated REST calls burning API Gateway/Lambda invocations while the user waits, and no risk of a client-side polling loop outliving the tab.
  - *Connection-state management is now a real concern* (see §2's `$connect`/`$disconnect`/PDF Lambda rows): the backend must track which `connectionId` maps to which job (stored on the same DynamoDB jobs table), handle `$disconnect` cleanup, and tolerate stale/expired connection IDs. Two cleanup paths exist and are complementary, not redundant: (1) the `$disconnect` route clears the `connectionId` when a connection closes normally, and (2) when `PostToConnection` returns `GoneException` (connection already gone by the time of a push attempt), the `connectionId` is cleared immediately as part of handling that exception — treated as a soft failure, not a job failure, since the job itself already succeeded. The DynamoDB TTL attribute (see below) is a backstop for any other staleness neither path catches, not the primary mechanism for either.
  - *API Gateway WebSocket costs/limits*: billed per connection-minute plus per message, with a default idle timeout (10 minutes) and max connection duration (2 hours) — comfortably within a single generation job's lifetime, but worth confirming against actual Bedrock latency once measured.
  - *What if the user closes the tab or loses connection before the push arrives (decided: no fallback)*: WebSocket delivery is the **only** delivery path — there is no REST fallback endpoint to re-fetch a missed result. If the push is missed, the result is not recoverable via any other channel; the user has to re-trigger generation from the same UUID (which is cheap to support, since uploaded images and the DynamoDB job record are untouched by this scenario — see §5). This is a deliberate simplicity/cost trade-off for a pet-project-scale system with no SLA, not an oversight — but it is a real UX gap worth carrying forward, not one to lose track of. It's also moot beyond 5 days regardless: even DynamoDB's authoritative job record points at a PDF that the output bucket's lifecycle policy (see below) has by then deleted, so a hypothetical "look it up later" fallback would only ever have a 5-day window anyway.
  - *Cognito auth on the `$connect` route*: WebSocket APIs authenticate once, at connect time, via a Lambda authorizer validating the Cognito token (there's no per-message re-auth). This is a different auth shape than the REST flows' per-request Cognito check, and should be implemented consistently with the same Cognito user pool used elsewhere.
- **S3 lifecycle policy + cleanup Lambda backstop for uploaded images (decided, see §2's periodic cleanup Lambda row)**: uploaded reference images are used only to generate one PDF and must not be retained. An S3 Lifecycle rule expires objects under `uploads/` after 24 hours; a periodic cleanup Lambda (e.g., on an EventBridge schedule) acts as a backstop to catch anything the lifecycle rule misses (clock skew, rule misconfiguration, objects written just before a rule change). This also shrinks the blast radius of the no-auth gap above — even an abused endpoint only accumulates junk for at most ~24 hours. Generated PDFs (separate output bucket) are the actual deliverable and are not subject to this aggressive expiry — they're served via presigned GET, and are governed by their **own, separate** S3 Lifecycle policy expiring PDFs after **5 days** (decided; see §5). Don't conflate the two: uploads expire in 24 hours on the uploads bucket, PDFs expire in 5 days on the output bucket — different buckets, different policies, different rationale (uploads are transient input with no value after the job runs; PDFs are the deliverable and get a short grace window for the user to download them).
- **Step Functions retry policy for Bedrock/JSON validation (decided)**: use a Step Functions `Retry` block around both the Bedrock invocation and the JSON validation step — 3 retries with exponential backoff — before falling to a `Catch` that marks the DynamoDB job record `failed` and returns an error for the user to act on. Because the uploaded images and their S3 objects/DynamoDB record are untouched by a generation failure, the user (or the frontend automatically) can simply re-trigger generation from the same UUID without re-uploading — no need to design a more elaborate resume-from-checkpoint mechanism.
- **JSON schema validation as a hard gate**: Validate JSON remains a blocking gate before PDF Lambda runs — never let unvalidated/partial JSON reach PDF rendering. It now sits inside the same retry-with-backoff policy as Bedrock, so a validation failure retries the pipeline (up to 3 times total) before failing the job.
- **Pre-generation validation of all 4 images (decided)**: the "start job" Lambda checks S3 for the presence of all 4 expected objects under `uploads/<uuid>/` before starting Step Functions at all. This avoids paying for a Bedrock invocation against incomplete input and gives the user a fast, specific error (which image(s) are missing) instead of a generic pipeline failure downstream.
- **PDF delivery via presigned GET from a separate output bucket (decided)**: PDFs land in a bucket distinct from uploads, which is never made public. The backend returns a presigned GET URL once the DynamoDB job status is `complete`, so delivery reuses the same access pattern (presigned URLs) already established for uploads, rather than introducing CloudFront or email as a second delivery mechanism.
- **Three API Gateway + Cognito surfaces**: upload (REST), generation submission (REST), and now generation result delivery (WebSocket) are independent Gateway stacks, all expected to authenticate against the same Cognito user pool rather than three fragmented identities. Worth confirming the WebSocket API's Lambda authorizer is wired to the same user pool as the two REST APIs, and that throttling/usage plans are set per-API as appropriate.
- **Cold starts**: the presigned-URL Lambda, the future "start job"/PDF Lambdas, and the `$connect`/`$disconnect` route handlers are all on (or gate) the user-facing request path; the periodic cleanup Lambda (see §2) is not, since it runs on an EventBridge schedule rather than in response to a user action. Presigned-URL generation is cheap and cold-start-tolerant; the PDF Lambda's cold start matters less since it's invoked from Step Functions asynchronously, not on the user's synchronous request path — good default design if kept that way.
- **Bedrock cost/latency is the pipeline's critical path**: image-analysis foundation model calls will dominate both cost and generation latency. Whichever model is chosen, budget for per-request cost and set a Step Functions timeout so a hung Bedrock call doesn't leave a job (and its Lambda/Step Functions costs) running indefinitely — this matters more, not less, once a 3-retry exponential-backoff policy is in play, since a persistently throttled call now runs 3x longer before failing.
- **Observability**: none of the planned Lambdas/Step Functions have logging/tracing conventions defined yet. Recommend standardizing on structured JSON logs to CloudWatch Logs plus X-Ray tracing across API Gateway → Lambda → Step Functions → Bedrock, so a failed generation job can be diagnosed end-to-end.
- **IAM least privilege**: `lambda_upload`'s execution role should be scoped to `s3:PutObject` on `uploads/*` in the specific bucket only (not `s3:*` or bucket-wide) — worth confirming once this is captured in IaC.
- **Infra-as-code: AWS CDK is the decided choice**: `docs/progect_structure.md` lists `terraform/ (или cdk)` as an open option — per direct discussion with the project owner, this is resolved in favor of **AWS CDK**, in TypeScript or Python (language not yet pinned, but a single familiar language for reproducible, version-controlled infra either way), over Terraform. Note this decision has **not yet been reflected back into `progect_structure.md`** (see the note near §2) — that file still shows the choice as open, and updating it is a small pending follow-up, not a contradiction to resolve here. Build all planned components (buckets, DynamoDB table, Lambdas, Step Functions, Cognito/API Gateway) as CDK constructs rather than console-first, since retrofitting IaC after manual setup is more expensive than deciding up front.
- **Single-region by design, not by gap (decided)**: staying single-region is a deliberate, cost-driven decision appropriate for a pet project — not an oversight or a deferred risk. There is no SLA and no real user base yet to justify the added cost/complexity of multi-region DR (cross-region replication, Route 53 failover, etc.). Revisit only if/when there's a real user base and an actual SLA to meet; until then, adding multi-region posture would be over-engineering relative to the project's actual requirements.

## 5. Open Questions & Risks

- **No auth today on the implemented Lambda — not a live risk, since the code is not deployed.** There is no reachable endpoint yet for this to be exploited against. **Residual follow-up**: Cognito + API Gateway auth must be added and verified before this Lambda (or the "start job" Lambda) is deployed anywhere beyond a trusted local/dev context — track this as a pre-deployment checklist item, not an open design question.
- **Decided: DynamoDB correlates `uuid → uploaded image URLs` and tracks generation job status.** The frontend stores/passes the UUID; the "start job" Lambda queries DynamoDB by UUID to fetch image URLs; the same table also stores the active WebSocket `connectionId` per job so the backend knows where to push the completion notification. On Bedrock/generation failure, the job can be retried from the same UUID since uploaded images remain valid. **Residual follow-up**: exact table schema (attribute names, TTL attribute, GSIs if any) is not yet finalized — to be defined alongside the CDK stack.
- **Decided: generation result delivery is via WebSocket push, not REST polling.** The frontend submits the generation request via REST (unchanged), then opens a Cognito-authenticated API Gateway WebSocket connection (right after submission) to receive the final PDF link or error once Step Functions completes, instead of polling DynamoDB via REST.
- **Decided: no reconnect/fallback mechanism; WebSocket delivery is best-effort and the only delivery path.** If the user misses the push (tab closed, connection lost, etc.), the result is not recoverable via any other channel — there is no REST endpoint to re-fetch it, and no plan to add one. **Residual risk/UX gap**: a user who misses the notification has no way to retrieve an already-generated PDF short of re-running the generation job from the same UUID (cheap to do — uploaded images and the DynamoDB job record are untouched by a missed push — but still a real gap from the user's point of view, since the finished artifact effectively becomes invisible to them). Accepted as a deliberate simplicity/cost trade-off for a pet-project-scale system with no SLA; revisit only if real usage shows this happening often enough to justify a fallback endpoint. Also bounded by the PDF output bucket's 5-day retention (see below) — even a future fallback lookup would only ever have a 5-day window to work with.
- **Decided: pre-generation validation that all 4 images were uploaded.** The backend checks S3 for the presence of all 4 expected objects under the UUID prefix before starting Step Functions; if any are missing, it returns an error prompting the frontend to re-upload only the missing image(s).
- **Decided: Step Functions retry policy for Bedrock/JSON-validation failures.** 3 retries with exponential backoff, then a hard failure surfaced to the frontend for user-driven corrective action (e.g., re-trigger generation from the same UUID).
- **Decided: uploaded images are for PDF generation only and must not be retained.** An S3 Lifecycle policy expires objects under `uploads/` after 24 hours, backed by a periodic cleanup Lambda as a backstop for anything the lifecycle rule misses.
- **Decided: generated PDFs are retained for 5 days, then expired via S3 Lifecycle policy on the output bucket.** This is a separate bucket and a separate policy from the uploads-bucket's 24-hour expiry above — do not conflate the two: uploads expire in 24 hours (transient input, no value once the job runs), PDFs expire in 5 days (the actual deliverable, given a short grace window for the user to download it). This also caps how long a missed-WebSocket-push result could ever be recovered even if a fallback existed (see the WebSocket bullet above).
- **Decided: PDF delivery via S3 presigned GET URL from a separate output bucket.** The output bucket is never public; the backend hands the frontend a presigned GET URL once the job status is `complete`.
- **Decided: AWS CDK is the IaC tool**, not Terraform, using TypeScript or Python. **Residual follow-up**: which of TypeScript vs. Python has not been pinned yet — should be decided before the first CDK stack is scaffolded, based on team familiarity.
- **Decided: single-region, by design, for cost reasons.** This is a deliberate choice for a pet project with no current SLA or real user base, not a deferred gap. Revisit only if/when there's a real user base and an SLA to meet.

## 6. Related Pages

- [[Home]] — project overview and current status
- *Architecture* — planned page, not yet created; this High-Level-Design page currently serves as the detailed design doc in its place.
- *Backend* — planned page, not yet created; will hold per-module docs starting with `lambda_upload` once written.
