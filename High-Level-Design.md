# High Level Design

This page describes the target AWS architecture for **Miniature AI Guide** and clearly separates what is **implemented today** from what is **planned**. It expands on the diagram in [[Home]] with component responsibilities, data flow, security/reliability considerations, and open risks — written from an AWS Well-Architected perspective.

> **Status at a glance**: only the presigned-upload-URL Lambda (`backend/lambda_upload`) exists today. Everything else below — frontend hosting, Cognito, the "start job" Lambda, Step Functions, Bedrock invocation, JSON validation, the PDF Lambda, and infra-as-code — is **planned, not built**. Where this page describes planned pieces, it deliberately stays at the level of detail already implied by `docs/globalIdea.md` and `docs/progect_structure.md`, rather than inventing implementation specifics.

## 1. System Context & Actors

**Primary actor**: an end user who wants a step-by-step painting guide for a physical miniature model.

**Two user-initiated flows**, both fronted by the same API Gateway + Cognito boundary:

1. **Upload flow** — the user submits 4 reference images (e.g., front/back/side/top of the miniature, or box-art + sculpt photos) so the system has visual material to reason over.
2. **Generation flow** — once the 4 images are uploaded, the user triggers guide generation; the system orchestrates AI analysis and produces a downloadable PDF.

There is no indication (in docs or code) of multi-tenant organizations, roles, or admin actors — this is a single-user-per-request model, with Cognito providing per-user identity/auth rather than any role-based access control.

## 2. Component Breakdown

| Component | Status | Purpose |
|---|---|---|
| Frontend (S3-hosted static site) | Planned | Serves the UI where a user uploads 4 images and requests/downloads a guide. `docs/progect_structure.md` reserves a `frontend/` folder; no code exists yet. |
| API Gateway + Cognito (upload flow) | Planned | Authenticates the user and exposes the endpoint that fronts the presigned-URL Lambda. |
| API Gateway + Cognito (generation flow) | Planned | Authenticates the user and exposes the endpoint that fronts the "start job" Lambda. Documented as a *separate* API Gateway + Cognito pairing in `docs/globalIdea.md`, distinct from the upload flow's. |
| **Lambda: presigned URL (`backend/lambda_upload`)** | **Implemented** | Issues 4 S3 presigned `PUT` URLs per invocation, always exactly 4 regardless of how many file names/content types the caller supplies. See §2.1 for exact behavior. |
| S3 — uploads bucket | Planned (bucket itself doesn't exist as IaC yet; the Lambda already assumes one via `UPLOAD_BUCKET_NAME`) | Stores the 4 reference images under a per-request UUID prefix: `uploads/<uuid>/<fileName>`. |
| Lambda: start job | Planned | Receives the generation request (presumably referencing the `uploads/<uuid>/` prefix from the upload flow) and starts a Step Functions execution. |
| Step Functions workflow | Planned | Orchestrates the generation pipeline: invoke Bedrock, validate the JSON result, then invoke the PDF Lambda. `docs/globalIdea.md` draws Bedrock and "Validate JSON" as parallel-looking branches that both feed into PDF generation — the actual state machine (Task/Choice/Retry/Catch states) is not yet designed. |
| Bedrock AI | Planned | Multimodal foundation model call(s) that analyze the 4 reference images and produce a structured (JSON) step-by-step painting plan. Specific model choice is not yet decided. |
| Validate JSON | Planned | A gate that checks Bedrock's output conforms to the schema the PDF Lambda expects, before any PDF is generated. |
| PDF Lambda | Planned | Renders the validated JSON plan into a PDF painting guide. |
| S3 — output bucket | Planned | Stores the generated PDF for the user to download. Diagram shows this as a distinct "S3 output" target, implying separation from the uploads bucket. |
| Infra-as-code (`infra/terraform` or CDK) | Planned | `docs/progect_structure.md` reserves the folder but has not committed to Terraform vs. CDK. |

### 2.1 What `lambda_upload` actually does today

This is the one piece of ground truth in the system, so it's worth being precise:

- Entry point: `handler.lambda_handler`.
- Required env var `UPLOAD_BUCKET_NAME` — if missing, returns HTTP 500 (`"Server misconfiguration: UPLOAD_BUCKET_NAME is not set."`).
- Optional env var `UPLOAD_URL_EXPIRES_SECONDS`, default `900` (15 minutes).
- **Always generates exactly 4 upload items per invocation.** `fileNames`/`contentTypes` (or singular `fileName`/`contentType`) can come from query-string params or JSON body; body values take precedence over query values when both are present. Missing entries fall back to `file_N.bin` for names and either the first supplied content type or `application/octet-stream` for types.
- **Single UUID folder per invocation**: a fresh `uuid.uuid4()` is generated every call, and all 4 objects are keyed as `uploads/<uuid>/<safeFileName>` — this is what groups a user's 4 reference images together for the (not-yet-built) generation flow to consume.
- File names are sanitized with `os.path.basename()` before being used as S3 keys (prevents path traversal via `../`).
- Returns bucket name, folder UUID, prefix, the 4 `{uploadUrl, key, fileName, contentType}` items, and the expiry, as JSON, with permissive CORS headers (`Access-Control-Allow-Origin: *`).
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
```

Today, without API Gateway/Cognito in front of it, `lambda_upload` can be invoked directly (e.g., via Lambda console/CLI or a temporary Function URL) — there is no authentication layer yet, so anyone who can invoke the function gets presigned URLs. This is fine for local development but is a gap to close before any public exposure (see §5).

### 3.2 Generation flow (fully planned, not built)

```
User (frontend)
   │  1. authenticate (Cognito) [planned]
   │  2. submit generation request, referencing uploads/<uuid>/ [planned]
   ▼
API Gateway [planned]
   ▼
Lambda: start job [planned]
   ▼
Step Functions workflow [planned]
   │
   ├─▶ Bedrock AI: analyze 4 images → structured JSON plan [planned]
   │
   ├─▶ Validate JSON: schema-check the plan before rendering [planned]
   │
   └─▶ PDF Lambda: render validated JSON → PDF [planned]
   ▼
S3 output bucket: generated PDF [planned]
   ▼
User downloads PDF (presumably via another presigned GET URL or CloudFront — not yet decided)
```

No code, state machine definition, or IAM roles exist for this flow yet. The diagram in `docs/globalIdea.md` implies Bedrock and Validate JSON both precede PDF generation; the exact sequencing (e.g., is validation a retry loop back to Bedrock on schema failure, or a hard failure?) is an open design question — see §5.

## 4. Key Design Considerations & Trade-offs

These are the points an AWS architect should weigh as each planned piece gets built:

- **Presigned URL security/expiry**: 900s (15 min) default is reasonable for a 4-image upload from a browser, but there's currently no server-side enforcement of file size or content-type at the S3 policy level beyond the `ContentType` param baked into the presigned URL — a malicious client could still PUT an oversized or mismatched-type object. Consider adding `Content-Length` limits via presigned POST (instead of PUT) or S3 bucket policies/conditions if abuse becomes a concern.
- **No auth on the upload Lambda yet**: until Cognito + API Gateway are wired in, the function is exposed however it's invoked today (console/CLI/Function URL). This must be closed before any public frontend goes live — otherwise anyone can mint presigned URLs into the uploads bucket for free, i.e., an open write proxy.
- **Step Functions error handling & retries for Bedrock**: Bedrock model invocations can throttle (`ThrottlingException`) or occasionally return malformed output. The state machine should use `Retry` (with backoff) on transient Bedrock errors and `Catch` to route persistent failures to a clear failure state (and ideally notify the user rather than leaving the job silently stuck).
- **JSON schema validation as a hard gate**: Validate JSON should be a blocking gate before PDF Lambda runs — never let unvalidated/partial JSON reach PDF rendering. Worth deciding now whether a validation failure triggers one automatic re-prompt to Bedrock (self-healing) or fails the job outright; the diagram doesn't specify this today.
- **S3 lifecycle & cost for uploads vs. output**: reference images (uploads bucket) are only needed for the duration of one generation job — an S3 Lifecycle rule to expire objects after, say, 24–48 hours would control both storage cost and the blast radius of the no-auth gap above. Generated PDFs (output bucket) are the actual deliverable and may warrant a longer retention/Standard-IA or Intelligent-Tiering policy instead of aggressive expiry.
- **Two separate API Gateway + Cognito pairings**: the diagram shows upload and generation as independent Gateway+Cognito stacks. Worth confirming this is intentional (e.g., different throttling/usage plans per flow) rather than two accidental Cognito user pools that fragment the user identity.
- **Cold starts**: both the presigned-URL Lambda and the future "start job"/PDF Lambdas are on the user-facing request path. Presigned-URL generation is cheap and cold-start-tolerant; the PDF Lambda's cold start matters less since it's invoked from Step Functions asynchronously, not on the user's synchronous request path — good default design if kept that way.
- **Bedrock cost/latency is the pipeline's critical path**: image-analysis foundation model calls will dominate both cost and generation latency. Whichever model is chosen, budget for per-request cost and set a Step Functions timeout so a hung Bedrock call doesn't leave a job (and its Lambda/Step Functions costs) running indefinitely.
- **Observability**: none of the planned Lambdas/Step Functions have logging/tracing conventions defined yet. Recommend standardizing on structured JSON logs to CloudWatch Logs plus X-Ray tracing across API Gateway → Lambda → Step Functions → Bedrock, so a failed generation job can be diagnosed end-to-end.
- **IAM least privilege**: `lambda_upload`'s execution role should be scoped to `s3:PutObject` on `uploads/*` in the specific bucket only (not `s3:*` or bucket-wide) — worth confirming once this is captured in IaC.
- **Infra-as-code choice is still open**: `docs/progect_structure.md` lists `terraform/ (или cdk)` — this decision (Terraform vs. AWS CDK) should be made before any planned component is built, since retrofitting IaC after manual console setup is more expensive than deciding up front.

## 5. Open Questions & Risks

- **No auth today** on the implemented Lambda — highest-priority gap if this is ever invoked from anything other than a trusted local/dev context.
- **How does the generation flow learn which `uploads/<uuid>/` prefix to use?** The upload flow returns a `folder` UUID, but there's no documented mechanism yet (e.g., DB record, or the frontend simply holds the UUID in memory and passes it to the generation request) for correlating "these 4 uploaded images" with "this generation job."
- **What happens if fewer than 4 meaningful images are uploaded?** The Lambda always returns 4 presigned URLs; if the frontend doesn't actually PUT to all 4, Bedrock's input for the generation flow may be incomplete. No validation of "were all 4 images actually uploaded" exists before generation would start.
- **Retry/failure semantics for Bedrock and JSON validation** are undecided (see §4) — needs a design decision before Step Functions can be built.
- **No data retention/compliance requirements have been stated** (e.g., can user-uploaded images be used for anything beyond generating their own guide?) — worth clarifying if this ever handles real user data beyond internal testing.
- **PDF delivery mechanism** (presigned GET vs. CloudFront vs. emailed link) is not yet decided.
- **IaC tool choice (Terraform vs. CDK)** is unresolved and blocks reproducible environments for the planned components.
- **Single-region design** — no multi-region/DR posture has been discussed; for the current early stage this is appropriate (don't over-engineer a not-yet-launched product), but worth revisiting once there's a real user base and an SLA.

## 6. Related Pages

- [[Home]] — project overview and current status
- [[Architecture]] — (superseded by this page for detailed design; kept as pointer if still present)
- [[Backend]] — per-module docs, starting with `lambda_upload`
