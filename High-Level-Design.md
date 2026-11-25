# High Level Design

Architecture of **Miniature AI Guide** as implemented in the main repo. It was rewritten from the code (`backend/*/handler.py`, `frontend/src/`, `.github/workflows/`); the earlier version described a Step-Functions-then-single-Lambda design with four input images and a PDF deliverable, which is not what was built. Infrastructure (API Gateway, Cognito, S3, DynamoDB, SQS, Secrets Manager) is not defined in the repo; statements about it are limited to what the code and READMEs require, and anything else is marked Needs verification.

## 1. System context

**Actor**: one end user who wants to know how to paint a miniature. Cognito provides per-user identity; there are no roles, tenants or admin users.

**Flow in one sentence**: the user uploads **one** reference image, clicks *Generate Instruction*, and a few minutes later the browser receives a painted version of the image plus a list of the colours used, each matched to the nearest Vallejo paint.

What is deliberately different from the earlier design: one image instead of four (cost control; `UPLOAD_IMAGE_COUNT`, `EXPECTED_IMAGE_COUNT`, `REFERENCE_IMAGE_COUNT` are all `1`), OpenAI paints the image and Bedrock only extracts colours, there is no Step Functions workflow, and there is no PDF.

## 2. Components

| Component | Status | Role |
|---|---|---|
| Frontend (S3 static site, Vite) | Implemented | Cognito sign-in, image selection and upload, job start, WebSocket result view — see [[Frontend]] |
| API Gateway REST + Cognito authorizer | Configured outside the repo | `POST /upload-urls`, `PUT /jobs`, `POST /jobs/{jobId}/instruction`; clients send the Cognito **ID token** |
| API Gateway WebSocket API | Configured outside the repo | `$connect` → [[Lambda - WebSocket Connect]], `$disconnect` → [[Lambda - WebSocket Disconnect]]; the server pushes the result with the management API |
| [[Lambda - Presigned URL]] | Implemented | Issues one presigned S3 PUT URL under `uploads/<uuid>/`; the UUID is the job ID |
| [[Lambda ‐ Upload Confirmation]] | Implemented | Verifies exactly one image is in S3, creates the job item (`UPLOADED`) |
| [[Lambda - WebSocket Connect]] | Implemented | Validates the Cognito JWT and the job, stores `connectionId` on the job item |
| [[Lambda - WebSocket Disconnect]] | Implemented | Removes `connectionId` and `connectedAt` (finds the job through a GSI) |
| [[Lambda - Start Job]] | Implemented | `UPLOADED` → `IN_PROGRESS`, optional user instruction, sends the paint message |
| [[Lambda - Paint]] | Implemented | OpenAI `images.edit` paints the image → `PAINTED`; failure → `FAILED` + client message |
| [[Lambda - Bedrock Generation]] | Implemented | Bedrock (Claude, Converse API) extracts the colour list from the painted image → `COMPLETED` |
| [[Lambda - Send Result]] (`backend/result`) | Implemented | Vallejo matching, presigned URLs, WebSocket push |
| DynamoDB jobs table | Outside the repo | One item per job — [[Data Model]] |
| SQS: paint, guide-creation, result queues | Outside the repo | Hand-offs between stages — [[SQS Queue Specification]] |
| S3: uploads, static, results, frontend buckets | Outside the repo | [[S3 Bucket Specification]] |
| Secrets Manager | Outside the repo | OpenAI API key (secret `miniature-guide/openai/api-key` by default) |
| [[Lambda - PDF Generation]], [[Lambda - Periodic Cleanup]] | **Planned, no code** | Original goals not (yet) built |
| Infrastructure as code | **None in the repo** | The `lambda_upload` README says the first deployment was done by hand in the console; deploys of code are automated ([[CI-CD]]) |

## 3. Data flow

### 3.1 Upload

```
Browser ──POST /upload-urls──▶ Presigned URL Lambda ──▶ { folder = jobId, uploadItems[1] }
Browser ──PUT file to presigned URL──▶ S3 uploads bucket  uploads/<jobId>/<file>
Browser ──PUT /jobs { jobId }──▶ Upload Confirmation ──▶ lists S3 (exactly 1), PutItem jobStatus = UPLOADED
```

### 3.2 Generation

```
Browser ── WebSocket connect ?jobId&token ──▶ $connect: validate JWT + job, store connectionId
Browser ──POST /jobs/{jobId}/instruction {instruction?}──▶ Start Job
        UPLOADED → IN_PROGRESS (conditional) ── SQS {jobId} ──▶ paint queue
                                                                   │
Paint  ◀───────────────────────────────────────────────────────────┘
  reads image + prompt, OpenAI images.edit, writes painted_images/<jobId>/image_0.png,
  IN_PROGRESS → PAINTED ── SQS {jobId} ──▶ guide-creation queue
  (on failure: IN_PROGRESS → FAILED ── SQS {jobId, status: FAILED, message} ──▶ result queue)
                                                                   │
Bedrock Generation  ◀──────────────────────────────────────────────┘
  reads image + prompt, Bedrock Converse, validates JSON, writes painted_images/<jobId>/result.json,
  SQS {jobId, status: COMPLETED} ──▶ result queue, then PAINTED → COMPLETED
  (on failure: PAINTED → FAILED, no client message)
                                                                   │
Send Result (backend/result)  ◀────────────────────────────────────┘
  GetItem → connectionId; for COMPLETED: result.json → result_vallejo.json, presign 1 h URLs;
  post_to_connection ──▶ Browser { jobId, status, resultUrl?, imageUrl?, message? }
Browser downloads image_0.png and result_vallejo.json from S3 (presigned), shows them, closes the socket
```

The browser opens the WebSocket **after** upload confirmation (the job item must exist, or `$connect` returns 404) and **before** it calls Start Job, so a fast result cannot arrive before a listener exists.

## 4. Design considerations (verified against the code)

- **Queue-based, non-blocking pipeline**: every stage after Start Job is triggered by SQS, so the 30-second REST limit never applies to generation. Start Job's HTTP response only confirms that the job was queued.
- **Conditional writes as the concurrency control**: each status change is a DynamoDB conditional update on the expected previous status, so a duplicate request or redelivered message cannot start a stage twice (Start Job returns 409; Paint and Bedrock raise and leave the item alone).
- **Auth**: REST calls are authorized by the API Gateway Cognito authorizer with the ID token. The WebSocket cannot use that, so `$connect` validates the ID token itself (RS256 against the pool's JWKS, issuer, `token_use = id`, expiry). The token travels in the query string (a browser `WebSocket` cannot set headers). There is no per-job ownership check: job items store no owner at creation, so any signed-in user who knows a `jobId` could connect to it or start it (the only user binding is `userId`/`email` stored at connect time).
- **Delivery is best-effort, with no fallback**: results are only pushed over WebSocket. If the job has no `connectionId` when the result Lambda runs, the result is dropped with a warning; there is no endpoint to fetch a finished result later, and the presigned URLs last one hour.
- **Cost controls**: one image per job, downscaled to at most 1024 px before it goes to OpenAI, `quality="medium"`, `n=1`; bounded timeouts and retries on OpenAI (120 s, 2 retries, one key refresh) and Bedrock (300 s read timeout, 2 attempts).
- **Prompts and palette are data, not code**: prompts and `vallejo_colors.csv` live in the static bucket ([[S3 Bucket Specification]]).
- **Presigned URLs everywhere for large bytes**: uploads (PUT) and downloads (GET) bypass the Lambdas and API Gateway.
- **Observability**: all newer Lambdas log JSON with `jobId` and `stage`; the stage names (for example `paint_error`, `bedrock_error`, `revert_status_error`, `notify_error`) identify where a job failed. No alarms, tracing or dashboards are defined in the repo.
- **Region**: the module READMEs deploy to `eu-central-1`; single-region was an explicit cost-driven choice in earlier design notes (Needs verification that nothing is multi-region).

## 5. Known gaps and risks

These are behaviors of the current code, listed here so they are not rediscovered:

1. **Silent failures**: when [[Lambda - Bedrock Generation]] fails, the job becomes `FAILED` but the client is never notified (it keeps waiting). When Paint's `PAINTED` write or guide-creation send fails, or Bedrock's result send fails, the job is left in `IN_PROGRESS`/`PAINTED` and nothing reaches the client.
2. **No retry path for a failed job**: Start Job only accepts `UPLOADED`; after `FAILED` the user must upload again under a new `jobId`.
3. **Dropped results**: if the user closes the page or the connection is gone, the result is not recoverable ([[Lambda - Send Result]]).
4. **Unconditional connection write**: `$connect` checks job existence and then writes without a condition ([[Lambda - WebSocket Connect]]).
5. **Retention is undefined**: no bucket lifecycle or Lambda deletes uploads, painted images or results, and personal data (`userId`, `email`) stays on the item until TTL — see [[S3 Bucket Specification]] and [[Data Model]].
6. **Presigned upload limits**: only the signed content type constrains the PUT; size and type limits are client-side.
7. **CI gap**: the open-connection deploy workflow watches a non-existent path and never fires on code changes ([[CI-CD]]).
8. **Documentation drift risk**: the planned PDF stage and the Periodic Cleanup Lambda are still described in `CLAUDE.md`/`docs/Architecture design.drawio`; the code has neither.

## 6. Related Pages

- [[Home]] — project overview and current status
- [[API Contract]] — REST and WebSocket shapes
- [[Data Model]] — DynamoDB jobs table
- [[SQS Queue Specification]] — queues between stages
- [[S3 Bucket Specification]] — buckets and key layout
- [[Lambdas]] — Lambda index
- [[Frontend]] — web app
- [[CI-CD]] — workflows
