# High Level Design

This page describes the target AWS architecture for **Miniature AI Guide** and clearly separates what is **implemented today** from what is **planned**. It expands on the diagram in [[Home]] with component responsibilities, data flow, security/reliability considerations, and open risks — written from an AWS Well-Architected perspective.

> **Status at a glance**: only the presigned-upload-URL Lambda (`backend/lambda_upload`) exists today. Everything else below — frontend hosting, Cognito, the "start job" Lambda, the Bedrock generation Lambda, the PDF Lambda, and infra-as-code — is **planned, not built**. Where this page describes planned pieces, it deliberately stays at the level of detail already implied by `docs/globalIdea.md` and `docs/progect_structure.md`, rather than inventing implementation specifics.

> **Note on decisions recorded here**: the "(decided)" design points throughout this page (DynamoDB single-table correlation, WebSocket no-fallback delivery, the 24h/5-day S3 lifecycle split, AWS CDK over Terraform, single-region, etc.) come from direct discussion with the project owner. They have **not yet been reflected back into `docs/globalIdea.md` or `docs/progect_structure.md`** in the main repo — those files still show their original, pre-discussion framing (e.g., `progect_structure.md` still lists `terraform/ (или cdk)` as an open choice). Treat this wiki page as the current source of truth for these decisions until the main-repo docs are updated to match.

> **Architecture change (decided)**: the generation pipeline previously used **Step Functions** to orchestrate Bedrock invocation, JSON validation, and PDF rendering as separate states, with a Step Functions `Retry`/`Catch` policy handling failures. Per direct decision from the project owner, **Step Functions orchestration has been removed.** The generation pipeline is now: [[Lambda - Start Job]] triggers a **single Lambda** ([[Lambda - Bedrock Generation]]) that calls Amazon Bedrock and uploads the result images and result JSON directly to a separate output S3 bucket under a `<uuid>/` prefix; [[Lambda - PDF Generation]] then picks that up to render the final PDF. This removes the Step Functions state machine, its retry/backoff policy, and its `Catch`-based failure delivery — those responsibilities do not yet have confirmed new owners (see §4 and §5 below, and [[Lambda - Bedrock Generation]]'s Open Questions).

## 1. System Context & Actors

**Primary actor**: an end user who wants a step-by-step painting guide for a physical miniature model.

**Two user-initiated flows**, fronted by three independent API Gateway + Cognito surfaces — upload REST, generation-submit REST, and result-delivery WebSocket (see §2, §4) — all authenticating against the same Cognito user pool:

1. **Upload flow** — the user submits 4 reference images (e.g., front/back/side/top of the miniature, or box-art + sculpt photos) so the system has visual material to reason over.
2. **Generation flow** — once the 4 images are uploaded, the user triggers guide generation; the system orchestrates AI analysis and produces a downloadable PDF.

There is no indication (in docs or code) of multi-tenant organizations, roles, or admin actors — this is a single-user-per-request model, with Cognito providing per-user identity/auth rather than any role-based access control.

## 2. Component Breakdown

Individual Lambda functions each have their own page now — see [[Lambdas]] for the full index and links.

*Status legend*: **Planned** = not yet started. **Planned †** = not yet built, but already implicitly depended on by shipped code today (e.g., `lambda_upload` already assumes this piece's existence via an env var or key convention) — a lightweight marker for "higher-priority planned," applied consistently below.

| Component | Status | Purpose |
|---|---|---|
| Frontend (S3-hosted static site) | Planned | Serves the UI where a user uploads 4 images and requests/downloads a guide. `docs/progect_structure.md` reserves a `frontend/` folder; no code exists yet. |
| API Gateway + Cognito (upload flow) | Planned | Authenticates the user and exposes the endpoint that fronts the presigned-URL Lambda. |
| API Gateway + Cognito (generation flow) | Planned | Authenticates the user and exposes the endpoint that fronts the "start job" Lambda. Documented as a *separate* API Gateway + Cognito pairing in `docs/globalIdea.md`, distinct from the upload flow's. |
| **Lambda: presigned URL (`backend/lambda_upload`)** | **Implemented** | Issues 4 S3 presigned `PUT` URLs per invocation, always exactly 4 regardless of how many file names/content types the caller supplies. See [[Lambda - Presigned URL]] for exact behavior. |
| Lambda: upload confirmation | Planned | Small, dedicated Lambda invoked by the frontend after all 4 S3 PUTs succeed; performs the initial DynamoDB `PutItem` (`jobId`, `imageUrls[4]`, `jobStatus = UPLOADED`, `createdAt`, `updatedAt`, `ttl`). Kept separate from the presigned-URL Lambda so that Lambda stays single-purpose. See [[Data Model]] §2.2, §3.1. |
| Lambda: start job | Planned | Receives the generation request (referencing the `uploads/<uuid>/` prefix from the upload flow), looks up the UUID in DynamoDB to resolve image URLs, validates all 4 images are present in S3, and triggers the Bedrock generation Lambda (see §3.2, §4). **Trigger mechanism (direct Lambda invoke vs. another event-driven pattern) is not yet decided** — see [[Lambda - Start Job]]'s Open Questions. |
| **Lambda: Bedrock generation** | Planned | Calls Amazon Bedrock with the 4 reference images to produce a structured JSON painting plan and result images, then uploads both to a separate output S3 bucket under a `<uuid>/` prefix (same UUID/jobId as the rest of the pipeline). **Replaces the old Step Functions pipeline** (Bedrock AI state → Validate JSON state → PDF Lambda state) with a single Lambda — see the architecture change note above and [[Lambda - Bedrock Generation]]. |
| Lambda: periodic cleanup (S3 lifecycle backstop) | Planned | Runs on an EventBridge schedule to catch any `uploads/` objects the S3 Lifecycle rule misses (clock skew, rule misconfiguration, objects written just before a rule change). Backstop only — the primary expiry mechanism is the S3 Lifecycle policy itself (see §4). |
| **DynamoDB — jobs/correlation table** | Planned † | Single table keyed by upload UUID (`jobId`), storing the list of uploaded image URLs and the generation job status. Written by the upload-confirmation Lambda (above) right after the 4 images are uploaded; read by the "start job" Lambda to resolve `uuid → image URLs`; also updated by the generation pipeline with final status/PDF location. No longer polled by the frontend directly (see §3.2) — also tracks the active WebSocket connection ID per job so the backend knows where to push the completion notification, propagated through the WebSocket connection context rather than looked up via a reverse index (see the WebSocket API row below and [[Data Model]] §3). Decided approach for correlating "these 4 uploaded images" with "this generation job" (see §4, §5). See [[Data Model]] for the full attribute-level schema, access patterns, GSI analysis, and TTL strategy. |
| **API Gateway WebSocket API (result delivery)** | Planned | Pushes the PDF-ready notification (or failure) to the frontend once the generation pipeline finishes, replacing REST polling for job status. Fronted by a Cognito-authenticated `$connect` route so only authenticated users can open a connection. Requires a connection-management mechanism — this reuses/extends the jobs/correlation DynamoDB table above with a `connectionId` attribute, keyed by the existing `jobId` primary key (no GSI/reverse lookup by `connectionId` — `jobId` is propagated through the WebSocket connection context at `$connect` time and handed back by API Gateway on `$disconnect`, so the PDF Lambda and `$disconnect` always already have `jobId` in hand). See [[Data Model]] §3 for the full access-pattern and GSI analysis, §4 of this page for trade-offs, and §5 for the fallback question this raises. |
| `$connect` route handler (Lambda-backed) | Planned | Backs the WebSocket API's `$connect` route. Acts as the Lambda authorizer validating the Cognito token (so only authenticated users can open a connection), and on success stores `{ connectionId, uuid/jobId }` in the DynamoDB jobs/correlation table (see §3.2). |
| `$disconnect` route handler (Lambda-backed) | Planned | Backs the WebSocket API's `$disconnect` route. Clears/nulls the `connectionId` attribute on the associated DynamoDB job record when a connection closes normally. This is one of two `connectionId`-clearing paths — see the `GoneException` handling described in the PDF Lambda row and §4. |
| Bedrock AI (invoked from within the Bedrock generation Lambda) | Planned | Multimodal foundation model call(s) that analyze the 4 reference images and produce a structured (JSON) step-by-step painting plan plus result images. Specific model choice is not yet decided (see §4). No longer a separate Step Functions state — invoked directly from within [[Lambda - Bedrock Generation]] (see the architecture change note above). |
| PDF Lambda | Planned | Reads the result JSON plan/images that the Bedrock generation Lambda wrote to the output bucket under `<uuid>/` (trigger mechanism — most likely an S3 event, but **not decided**, see §4 and [[Lambda - PDF Generation]]'s Open Questions), renders the plan into a PDF painting guide and stores it in the PDF output bucket; updates the DynamoDB job record's status/PDF location; on success, looks up the job's active WebSocket connection ID and pushes the presigned PDF GET URL to the frontend via `apigatewaymanagementapi:PostToConnection`. If `PostToConnection` raises `GoneException` (connection already gone), the `connectionId` attribute is cleared/nulled on that job's DynamoDB record immediately as part of handling the exception — this is treated as a soft failure, not a job failure. The DynamoDB TTL attribute (see §4) is a backstop for any other staleness (e.g., a connection that went stale without ever triggering a `PostToConnection` call), not the primary cleanup mechanism for the `GoneException` case. **Failure-path delivery (pipeline failure, not a `GoneException`) no longer has a confirmed owner** now that the Step Functions `Catch` state has been removed — see §4, §5, and [[Lambda - Bedrock Generation]]'s Open Questions. |
| S3 — uploads bucket | Planned † (bucket itself doesn't exist as IaC yet; the Lambda already assumes one via `UPLOAD_BUCKET_NAME`) | Stores the 4 reference images under a per-request UUID key prefix: `uploads/<uuid>/<fileName>`. Subject to a 24-hour S3 Lifecycle expiry policy plus the periodic cleanup Lambda backstop above (see §4). |
| S3 — Bedrock generation output bucket | Planned | A **separate** bucket that the Bedrock generation Lambda writes its result JSON plan and result images to, under a `<uuid>/` prefix. Whether this is the same bucket as the PDF output bucket below, or a third, distinct bucket, is **not decided** — see [[Lambda - Bedrock Generation]]'s Open Questions. Lifecycle/retention policy for this bucket is likewise undecided. |
| S3 — PDF output bucket | Planned | A **separate** bucket (distinct from the uploads bucket) that stores generated PDFs. Never made public; the backend hands the frontend a presigned GET URL so the user can download the PDF directly from S3. Subject to its own S3 Lifecycle policy expiring objects after **5 days** — a separate bucket/policy from the uploads bucket's 24-hour expiry (see §4, §5). |
| Infra-as-code (AWS CDK) | Planned | `docs/progect_structure.md` reserves the folder; **decided**: AWS CDK (TypeScript or Python), not Terraform — see §4. |

### 2.1 Lambda functions

Each Lambda function (implemented or planned) now has its own page, indexed at [[Lambdas]]. In particular, exact implementation behavior for `lambda_upload` — env vars, request/response shape, sanitization, IAM notes — has moved to [[Lambda - Presigned URL]] rather than being duplicated here. This section stays at the architecture level; see the linked pages for implementation-level detail.

## 3. Data Flow

### 3.1 Upload flow (partially implemented)

```
User (frontend)
   │  1. authenticate (Cognito) [planned]
   ▼
API Gateway [planned]
   │  2. invoke
   ▼
Lambda: presigned URL  ← IMPLEMENTED (see Lambda - Presigned URL page)
   │  3. generate 4 presigned PUT URLs under uploads/<uuid>/
   ▼
Frontend performs 4 direct HTTPS PUTs to S3 using the presigned URLs
   │
   ▼
S3 uploads bucket: uploads/<uuid>/file_1..4  [bucket/IaC planned]
   │
   ▼
Frontend calls a backend endpoint to confirm the upload is complete  [planned]
   ▼
Lambda: upload confirmation (new, planned — see below) writes
{ jobId, imageUrls[4], jobStatus: "UPLOADED" } to DynamoDB  [planned]
```

See [[Lambda - Presigned URL]] for this Lambda's exact request/response shape, env vars, no-auth risk posture, and security trade-offs — this page stays at the architecture level.

**Resolved**: the DynamoDB write is performed by a Lambda, not directly by the browser — the frontend only triggers it by calling a backend endpoint after all 4 S3 PUTs succeed. **Decided owner: a small, dedicated "upload confirmation" Lambda** (distinct from [[Lambda - Presigned URL]], which stays single-purpose — issuing presigned PUT URLs only), fronted by the same upload-flow API Gateway + Cognito pairing. See [[Data Model]] §2.2 for the full resolution. This write correlates the upload UUID with its 4 image URLs, so the generation flow (§3.2) can resolve "this UUID" → "these images" without the frontend having to re-derive or re-pass raw S3 keys.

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
   │           missing image(s) only — no Bedrock generation Lambda triggered
   ▼
Lambda: Bedrock generation [planned] — SINGLE LAMBDA, replaces the former
Step Functions pipeline (Bedrock AI state → Validate JSON state → PDF Lambda
state). Trigger mechanism from Start Job not yet decided (direct Lambda
invoke is the most likely candidate — see Lambda - Start Job's Open Questions).
   │
   ├─▶ Invoke Amazon Bedrock: analyze 4 images → structured JSON plan +
   │     result images [planned]
   │     (Retry/error handling on Bedrock throttling — NOT DECIDED; the old
   │     Step Functions Retry block, 3 attempts with exponential backoff,
   │     no longer exists to fall back on — see Lambda - Bedrock Generation's
   │     Open Questions)
   │
   └─▶ Upload result JSON + result images to a separate output S3 bucket,
         under <uuid>/ (same uuid/jobId used throughout the pipeline)
   ▼
   If Bedrock generation fails: NO CONFIRMED OWNER for setting jobStatus =
   FAILED / pushing an error over WebSocket — the Step Functions Catch path
   that used to own this no longer exists. This is an open gap, not a
   decided design point (see §4, §5).
   ▼
PDF Lambda [planned] — reads the result JSON/images from the output bucket
under <uuid>/. Trigger mechanism NOT DECIDED (most likely an S3 event,
matching this project's event-driven pattern — see Lambda - PDF Generation's
Open Questions).
   │  5. Renders PDF, writes it to the PDF output bucket, generates an S3
   │     presigned GET URL, updates DynamoDB job status → SUCCEEDED + PDF
   │     location [planned]
   ▼
Backend looks up the job's active connectionId in DynamoDB and pushes a
message over the WebSocket connection containing the presigned PDF GET
URL (apigatewaymanagementapi:PostToConnection) [planned]
   ▼
Frontend receives the push and lets the user download the PDF directly
from S3 via the presigned URL [planned]
```

**`jobStatus` values above use the canonical enum** (`UPLOADED` / `IN_PROGRESS` / `SUCCEEDED` / `FAILED`) defined in [[Data Model]] §2.3 — this replaces earlier ad hoc lowercase strings (`"uploaded"`, `"failed"`, `"complete"`) that appeared in older drafts of this diagram.

No code or IAM roles exist for this flow yet. The DynamoDB lookup, the pre-generation "all 4 images present" validation, the presigned-GET PDF delivery, and the REST-submit/WebSocket-push split are decided design points (see §4, §5). **What is newly open following the Step Functions removal**: the trigger mechanism from Start Job to the Bedrock generation Lambda, the trigger mechanism from the Bedrock generation Lambda's output to PDF Generation, retry/error handling on Bedrock throttling (previously a Step Functions `Retry` block), and — most significantly — who owns surfacing a pipeline failure to the frontend now that the Step Functions `Catch` state no longer exists. The JSON schema Bedrock's output must satisfy also remains undecided, carried over from before this change. The reconnect/fallback question (what happens if the user misses the WebSocket push) remains decided: there is no fallback (see §4, §5) — that decision is independent of the Step Functions removal.

This also explicitly covers the case where the pipeline completes but there is **no active `connectionId`** for the job at delivery time (e.g., the user never (re)opened the WebSocket connection, or it was already stale/disconnected) — this falls under the exact same "no fallback, best-effort" decision described above and in §4/§5: the push attempt is made once, and if there's no live connection to push to, the result is not otherwise recoverable except by re-triggering generation from the same uuid.

Two intentionally different error-delivery paths exist for two different failure classes: **pre-flight synchronous validation errors** (e.g., step 4's "missing image(s)" check) are returned directly over REST, since that check completes well within the ~30s API Gateway timeout; **asynchronous pipeline results** — both success (PDF link) and failure (retries exhausted) — are delivered over the WebSocket push, since Step Functions/Bedrock routinely exceed that timeout. These are not competing or overlapping mechanisms; they're deliberately split by which failure class they handle.

## 4. Key Design Considerations & Trade-offs

These are the points an AWS architect should weigh as each planned piece gets built:

- **Presigned URL security/expiry**: no server-side enforcement of file size/content-type beyond what's baked into the presigned URL today, and Cognito + API Gateway auth is a hard pre-deployment gate (not yet in place). Full trade-off analysis and mitigation options live on [[Lambda - Presigned URL]] — not repeated here.
- **DynamoDB as the upload↔job correlation/state store (decided, see §2's jobs/correlation table row)**: a single table, keyed by upload UUID (`jobId`), stores the 4 image URLs and the generation job status; it's written once by the upload-confirmation Lambda and then read/updated throughout the generation flow (lookup on job start, status updates from the Bedrock generation Lambda/PDF Lambda, connection lookup for the WebSocket push). Trade-offs to carry into the CDK implementation:
  - *Single-table design*: one item per UUID with attributes for `imageUrls`, `status`, `connectionId`, and eventually `pdfUrl`/`pdfKey` is sufficient at this scale — no need for a multi-entity single-table pattern (GSIs, composite sort keys) given the 1:1 UUID→job relationship. Keep it simple until there's a reason (e.g., job history per user) to add access patterns.
  - *TTL for cleanup*: **Resolved — deliberately independent of the S3 lifecycle windows, not "in step with" them.** A fixed 7-day TTL (from `createdAt`, set once, not extended on retry) so stale job records are auto-purged without growing the table unbounded. 7 days is chosen because it's longer than both S3 windows (24h uploads / 5-day PDFs), guaranteeing the DynamoDB item always outlives the S3 objects it references. See [[Data Model]] §4 for the full rationale.
  - *Cost*: on-demand capacity mode is the right default for a pet-project-scale, spiky-traffic table — pay-per-request avoids provisioning guesswork and keeps idle cost at zero, which matters given the single-region/cost-driven posture (see below).
- **WebSocket push for result delivery instead of REST polling (decided)**: since the generation pipeline routinely exceeds the ~30s API Gateway REST/Lambda synchronous timeout, the frontend no longer polls DynamoDB via REST for job status. Instead, it opens an API Gateway WebSocket connection (right after submitting the generation request) and the backend pushes the final result (PDF link on success, error on failure) once the generation pipeline completes. Trade-offs to weigh:
  - *Avoids polling overhead and long-held REST connections*: no repeated REST calls burning API Gateway/Lambda invocations while the user waits, and no risk of a client-side polling loop outliving the tab.
  - *Connection-state management is now a real concern* (see §2's `$connect`/`$disconnect`/PDF Lambda rows): the backend must track which `connectionId` maps to which job (stored on the same DynamoDB jobs table), handle `$disconnect` cleanup, and tolerate stale/expired connection IDs. Two cleanup paths exist and are complementary, not redundant: (1) the `$disconnect` route clears the `connectionId` when a connection closes normally, and (2) when `PostToConnection` returns `GoneException` (connection already gone by the time of a push attempt), the `connectionId` is cleared immediately as part of handling that exception — treated as a soft failure, not a job failure, since the job itself already succeeded. The DynamoDB TTL attribute (see below) is a backstop for any other staleness neither path catches, not the primary mechanism for either.
  - *API Gateway WebSocket costs/limits*: billed per connection-minute plus per message, with a default idle timeout (10 minutes) and max connection duration (2 hours) — comfortably within a single generation job's lifetime, but worth confirming against actual Bedrock latency once measured.
  - *What if the user closes the tab or loses connection before the push arrives (decided: no fallback)*: WebSocket delivery is the **only** delivery path — there is no REST fallback endpoint to re-fetch a missed result. If the push is missed, the result is not recoverable via any other channel; the user has to re-trigger generation from the same UUID (which is cheap to support, since uploaded images and the DynamoDB job record are untouched by this scenario — see §5). This is a deliberate simplicity/cost trade-off for a pet-project-scale system with no SLA, not an oversight — but it is a real UX gap worth carrying forward, not one to lose track of. It's also moot beyond 5 days regardless: even DynamoDB's authoritative job record points at a PDF that the output bucket's lifecycle policy (see below) has by then deleted, so a hypothetical "look it up later" fallback would only ever have a 5-day window anyway.
  - *Cognito auth on the `$connect` route*: WebSocket APIs authenticate once, at connect time, via a Lambda authorizer validating the Cognito token (there's no per-message re-auth). This is a different auth shape than the REST flows' per-request Cognito check, and should be implemented consistently with the same Cognito user pool used elsewhere.
- **S3 lifecycle policy + cleanup Lambda backstop for uploaded images (decided, see §2's periodic cleanup Lambda row)**: uploaded reference images are used only to generate one PDF and must not be retained. An S3 Lifecycle rule expires objects under `uploads/` after 24 hours; a periodic cleanup Lambda (e.g., on an EventBridge schedule) acts as a backstop to catch anything the lifecycle rule misses (clock skew, rule misconfiguration, objects written just before a rule change). This also shrinks the blast radius of the no-auth gap above — even an abused endpoint only accumulates junk for at most ~24 hours. Generated PDFs (separate output bucket) are the actual deliverable and are not subject to this aggressive expiry — they're served via presigned GET, and are governed by their **own, separate** S3 Lifecycle policy expiring PDFs after **5 days** (decided; see §5). Don't conflate the two: uploads expire in 24 hours on the uploads bucket, PDFs expire in 5 days on the output bucket — different buckets, different policies, different rationale (uploads are transient input with no value after the job runs; PDFs are the deliverable and get a short grace window for the user to download them).
- **Step Functions orchestration removed in favor of a single Bedrock generation Lambda (decided)**: the generation pipeline previously ran as a Step Functions state machine (Bedrock AI state → Validate JSON state → PDF Lambda state), with a `Retry` block (3 retries, exponential backoff) around the Bedrock/JSON-validation steps and a `Catch` state owning failure delivery. Per direct decision from the project owner, this is replaced by a single Lambda ([[Lambda - Bedrock Generation]]) that calls Bedrock and writes its result JSON/images to a separate output bucket under `<uuid>/`; [[Lambda - PDF Generation]] then picks that up. This removes the Step Functions retry/backoff policy and the `Catch`-based failure delivery — **neither has a confirmed replacement yet**, which is a real regression risk to track, not an oversight to gloss over:
  - *Retry/backoff on Bedrock throttling or errors*: no longer provided for free by Step Functions. If this Lambda doesn't implement its own retry logic, a single transient Bedrock throttle now fails the job outright where it previously would have retried up to 3 times. See [[Lambda - Bedrock Generation]]'s Open Questions.
  - *Failure delivery to the frontend*: the Step Functions `Catch` state used to own setting `jobStatus = FAILED`/`errorMessage` and pushing the error over WebSocket. **No component currently owns this.** This should be resolved (e.g., the Bedrock generation Lambda catches its own errors and performs this write itself) before implementation, not left implicit. See [[Lambda - Bedrock Generation]]'s and [[Lambda - PDF Generation]]'s Open Questions.
  - Because the uploaded images and their S3 objects/DynamoDB record are untouched by a generation failure, the user (or the frontend automatically) can still simply re-trigger generation from the same UUID without re-uploading — that part of the design is unaffected by this change.
- **JSON schema validation ownership is now open**: the old pipeline had a dedicated "Validate JSON" state as a hard gate before PDF Lambda ran. With Step Functions removed, it's undecided whether the Bedrock generation Lambda validates its own output before writing to the output bucket, whether the PDF Lambda validates on read, or whether validation is dropped. The JSON schema itself remains undesigned (carried over from before this change) — but now the gate also lacks a confirmed owner, not just a confirmed shape. See [[Lambda - Bedrock Generation]]'s Open Questions.
- **Pre-generation validation of all 4 images (decided)**: the "start job" Lambda checks S3 for the presence of all 4 expected objects under `uploads/<uuid>/` before triggering the Bedrock generation Lambda at all. This avoids paying for a Bedrock invocation against incomplete input and gives the user a fast, specific error (which image(s) are missing) instead of a generic pipeline failure downstream.
- **PDF delivery via presigned GET from a separate output bucket (decided)**: PDFs land in a bucket distinct from uploads, which is never made public. The backend returns a presigned GET URL once the DynamoDB job status is `SUCCEEDED` (canonical enum, see [[Data Model]] §2.3), so delivery reuses the same access pattern (presigned URLs) already established for uploads, rather than introducing CloudFront or email as a second delivery mechanism.
- **Three API Gateway + Cognito surfaces**: upload (REST), generation submission (REST), and now generation result delivery (WebSocket) are independent Gateway stacks, all expected to authenticate against the same Cognito user pool rather than three fragmented identities. Worth confirming the WebSocket API's Lambda authorizer is wired to the same user pool as the two REST APIs, and that throttling/usage plans are set per-API as appropriate.
- **Cold starts**: the presigned-URL Lambda, the future "start job"/PDF Lambdas, and the `$connect`/`$disconnect` route handlers are all on (or gate) the user-facing request path; the periodic cleanup Lambda (see §2) is not, since it runs on an EventBridge schedule rather than in response to a user action. Presigned-URL generation is cheap and cold-start-tolerant; the PDF Lambda's cold start matters less since it's invoked from Step Functions asynchronously, not on the user's synchronous request path — good default design if kept that way.
- **Bedrock cost/latency is the pipeline's critical path**: image-analysis foundation model calls will dominate both cost and generation latency. Whichever model is chosen, budget for per-request cost and set an appropriate Lambda timeout (and, if retries are added, a bound on total retry duration) so a hung or persistently-throttled Bedrock call doesn't leave a job running indefinitely — this is now the Bedrock generation Lambda's own responsibility to bound, since there is no Step Functions-level timeout/retry ceiling to lean on anymore.
- **Observability**: none of the planned Lambdas have logging/tracing conventions defined yet. Recommend standardizing on structured JSON logs to CloudWatch Logs plus X-Ray tracing across API Gateway → Lambda → Bedrock, so a failed generation job can be diagnosed end-to-end — this matters more, not less, now that there's no Step Functions execution history to visually inspect for where a pipeline run failed.
- **IAM least privilege**: `lambda_upload`'s execution role should be scoped to `s3:PutObject` on `uploads/*` in the specific bucket only (not `s3:*` or bucket-wide) — worth confirming once this is captured in IaC.
- **Infra-as-code: AWS CDK is the decided choice**: `docs/progect_structure.md` lists `terraform/ (или cdk)` as an open option — per direct discussion with the project owner, this is resolved in favor of **AWS CDK**, in TypeScript or Python (language not yet pinned, but a single familiar language for reproducible, version-controlled infra either way), over Terraform. Note this decision has **not yet been reflected back into `progect_structure.md`** (see the note near §2) — that file still shows the choice as open, and updating it is a small pending follow-up, not a contradiction to resolve here. Build all planned components (buckets, DynamoDB table, Lambdas, Step Functions, Cognito/API Gateway) as CDK constructs rather than console-first, since retrofitting IaC after manual setup is more expensive than deciding up front.
- **Single-region by design, not by gap (decided)**: staying single-region is a deliberate, cost-driven decision appropriate for a pet project — not an oversight or a deferred risk. There is no SLA and no real user base yet to justify the added cost/complexity of multi-region DR (cross-region replication, Route 53 failover, etc.). Revisit only if/when there's a real user base and an actual SLA to meet; until then, adding multi-region posture would be over-engineering relative to the project's actual requirements.

## 5. Open Questions & Risks

- **No auth today on the implemented Lambda — not a live risk, since the code is not deployed.** Cognito + API Gateway auth must be added and verified before this Lambda (or the "start job" Lambda) is deployed beyond a trusted local/dev context — a pre-deployment checklist item, not an open design question. Full writeup on [[Lambda - Presigned URL]].
- **Decided: DynamoDB correlates `uuid → uploaded image URLs` and tracks generation job status.** The frontend stores/passes the UUID; the "start job" Lambda queries DynamoDB by UUID to fetch image URLs; the same table also stores the active WebSocket `connectionId` per job so the backend knows where to push the completion notification. On Bedrock/generation failure, the job can be retried from the same UUID since uploaded images remain valid. **Resolved**: full attribute-level schema, access patterns, GSI analysis, and TTL strategy are now documented on [[Data Model]] — no longer an open follow-up.
- **Decided: generation result delivery is via WebSocket push, not REST polling.** The frontend submits the generation request via REST (unchanged), then opens a Cognito-authenticated API Gateway WebSocket connection (right after submission) to receive the final PDF link or error once the generation pipeline completes, instead of polling DynamoDB via REST.
- **Decided: no reconnect/fallback mechanism; WebSocket delivery is best-effort and the only delivery path.** If the user misses the push (tab closed, connection lost, etc.), the result is not recoverable via any other channel — there is no REST endpoint to re-fetch it, and no plan to add one. **Residual risk/UX gap**: a user who misses the notification has no way to retrieve an already-generated PDF short of re-running the generation job from the same UUID (cheap to do — uploaded images and the DynamoDB job record are untouched by a missed push — but still a real gap from the user's point of view, since the finished artifact effectively becomes invisible to them). Accepted as a deliberate simplicity/cost trade-off for a pet-project-scale system with no SLA; revisit only if real usage shows this happening often enough to justify a fallback endpoint. Also bounded by the PDF output bucket's 5-day retention (see below) — even a future fallback lookup would only ever have a 5-day window to work with.
- **Decided: pre-generation validation that all 4 images were uploaded.** The backend checks S3 for the presence of all 4 expected objects under the UUID prefix before triggering the Bedrock generation Lambda; if any are missing, it returns an error prompting the frontend to re-upload only the missing image(s).
- **Decided: Step Functions orchestration has been removed in favor of a single Bedrock generation Lambda.** Per direct project-owner decision, the former Step Functions pipeline (Bedrock AI state → Validate JSON state → PDF Lambda state, with a 3-retry exponential-backoff policy and a `Catch`-based failure path) is replaced by [[Lambda - Bedrock Generation]], a single Lambda that calls Bedrock and writes its result JSON/images to a separate output S3 bucket under `<uuid>/`. **Newly open as a direct result of this change** (not yet resolved by any doc):
  - Trigger mechanism from [[Lambda - Start Job]] to the Bedrock generation Lambda (direct invoke assumed most likely, not confirmed).
  - Trigger mechanism from the Bedrock generation Lambda's S3 output to [[Lambda - PDF Generation]] (S3 event assumed most likely, not confirmed).
  - Retry/backoff behavior on Bedrock throttling or errors — no longer provided by a Step Functions `Retry` block; whether this Lambda implements its own retry logic is undecided.
  - **Failure delivery ownership** — the Step Functions `Catch` state used to set `jobStatus = FAILED`/`errorMessage` and push the error over WebSocket. No component currently owns this. This is the single most significant unresolved gap from this architecture change and should be prioritized before implementation.
  - JSON schema validation ownership (in addition to the schema itself still being undesigned, which predates this change).
  - See [[Lambda - Bedrock Generation]], [[Lambda - Start Job]], and [[Lambda - PDF Generation]] for the full, itemized open questions.
- **Decided: uploaded images are for PDF generation only and must not be retained.** An S3 Lifecycle policy expires objects under `uploads/` after 24 hours, backed by a periodic cleanup Lambda as a backstop for anything the lifecycle rule misses.
- **Decided: generated PDFs are retained for 5 days, then expired via S3 Lifecycle policy on the output bucket.** This is a separate bucket and a separate policy from the uploads-bucket's 24-hour expiry above — do not conflate the two: uploads expire in 24 hours (transient input, no value once the job runs), PDFs expire in 5 days (the actual deliverable, given a short grace window for the user to download it). This also caps how long a missed-WebSocket-push result could ever be recovered even if a fallback existed (see the WebSocket bullet above).
- **Decided: PDF delivery via S3 presigned GET URL from a separate output bucket.** The output bucket is never public; the backend hands the frontend a presigned GET URL once the job status is `SUCCEEDED` (canonical enum, see [[Data Model]] §2.3).
- **Decided: AWS CDK is the IaC tool**, not Terraform, using TypeScript or Python. **Residual follow-up**: which of TypeScript vs. Python has not been pinned yet — should be decided before the first CDK stack is scaffolded, based on team familiarity.
- **Decided: single-region, by design, for cost reasons.** This is a deliberate choice for a pet project with no current SLA or real user base, not a deferred gap. Revisit only if/when there's a real user base and an SLA to meet.

## 6. Related Pages

- [[Home]] — project overview and current status
- [[Data Model]] — DynamoDB table schema, access patterns, TTL strategy, and billing mode
- [[Lambdas]] — Lambda function index (per-Lambda implementation pages)
- [[Lambda - Bedrock Generation]] — the new single-Lambda replacement for the former Step Functions generation pipeline
- [[Lambda - Start Job]] — now triggers the Bedrock generation Lambda directly instead of starting a Step Functions execution
- [[Lambda - PDF Generation]] — now reads its input from the Bedrock generation Lambda's S3 output instead of Step Functions state input
- [[S3 Bucket Specification]] — consolidated detail on every S3 bucket referenced in §2/§3/§4 above: purpose, access control, and lifecycle policies
- *Architecture* — planned page, not yet created; this High-Level-Design page currently serves as the detailed design doc in its place.
- *Backend* — planned page, not yet created; will hold per-module docs for non-Lambda backend pieces once written.
