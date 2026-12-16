# High Level Design

The [CDK app](https://github.com/Pavel-Kuchynski/miniature-ai-guide/tree/main/infra) defines the application infrastructure. Cognito, the OpenAI secret and AWS account prerequisites are configured separately. See [[CI-CD]].

## 1. System context

**Actor**: one end user who wants to know how to paint a miniature. Cognito provides per-user identity; there are no roles, tenants or admin users.

**Flow in one sentence**: the user uploads **one** reference image, clicks *Generate Instruction*, and a few minutes later the browser receives a painted version of the image plus a list of the colours used, each matched to the nearest Vallejo paint.

What is deliberately different from the earlier design: one image instead of four (cost control; `UPLOAD_IMAGE_COUNT`, `EXPECTED_IMAGE_COUNT`, `REFERENCE_IMAGE_COUNT` are all `1`), OpenAI paints the image and Bedrock only extracts colours, there is no Step Functions workflow, and there is no PDF.

## 2. Components

| Component | Status | Role |
|---|---|---|
| Frontend (CloudFront and private S3, Vite) | Implemented | Cognito sign-in, image selection and upload, job start, WebSocket result view — see [[Frontend]] |
| API Gateway HTTP API + JWT authorizer | `ApiStack` | `POST /upload-urls`, `PUT /jobs`, `POST /jobs/{jobId}/instruction`; clients send the Cognito **ID token** |
| API Gateway WebSocket API | `WebSocketApiStack` | `$connect` → [[Lambda - WebSocket Connect]], `$disconnect` → [[Lambda - WebSocket Disconnect]]; the server pushes the result with the management API |
| [[Lambda - Presigned URL]] | Implemented | Issues one presigned S3 PUT URL under `uploads/<uuid>/`; the UUID is the job ID |
| [[Lambda ‐ Upload Confirmation]] | Implemented | Verifies exactly one image is in S3, creates the job item (`UPLOADED`) |
| [[Lambda - WebSocket Connect]] | Implemented | Validates the Cognito JWT and the job, stores `connectionId` on the job item |
| [[Lambda - WebSocket Disconnect]] | Implemented | Removes `connectionId` and `connectedAt` (finds the job through a GSI) |
| [[Lambda - Start Job]] | Implemented | `UPLOADED` → `IN_PROGRESS`, optional user instruction, sends the paint message |
| [[Lambda - Paint]] | Implemented | OpenAI `images.edit` paints the image → `PAINTED`; failure → `FAILED` + client message |
| [[Lambda - Bedrock Generation]] | Implemented | Bedrock (Claude, Converse API) extracts the colour list from the painted image → `COMPLETED` |
| [[Lambda - Send Result]] (`backend/result`) | Implemented | Vallejo matching, presigned URLs, WebSocket push |
| DynamoDB jobs table | `FoundationStack` | One item per job — [[Data Model]] |
| SQS: paint, guide-creation, result queues | `FoundationStack` | Each queue has its own DLQ — [[SQS Queue Specification]] |
| S3: uploads, static, results, frontend buckets | `FoundationStack` | [[S3 Bucket Specification]] |
| Secrets Manager | Account setup | Paint reads the OpenAI API key from the secret named by `OPENAI_SECRET_NAME`. |
| [[Lambda - PDF Generation]], [[Lambda - Periodic Cleanup]] | **Planned, no code** | Original goals not (yet) built |
| Infrastructure as code | Python CDK | [[CI-CD]] deploys the six stacks through `deploy.yml`. |

## 3. Data flow

### 3.1 Upload

```
Browser ──POST /upload-urls──▶ Presigned URL Lambda ──▶ { folder = jobId, uploadItems[1] }
Browser ──PUT file to presigned URL──▶ S3 uploads bucket  uploads/<jobId>/<file>
Browser ──PUT /jobs { jobId }──▶ Upload Confirmation ──▶ lists S3 (exactly 1), PutItem jobStatus = UPLOADED
```

### 3.2 Generation

```
Browser ── WebSocket connect ?jobId&token&accessToken ──▶ $connect: validate JWT + job, store connectionId
Browser ──POST /jobs/{jobId}/instruction {instruction?}──▶ Start Job
        UPLOADED → IN_PROGRESS (conditional) ── SQS {jobId} ──▶ paint queue
                                                                   │
Paint  ◀───────────────────────────────────────────────────────────┘
  reads image + prompt, OpenAI images.edit, writes painted_images/<jobId>/image_0.png,
  IN_PROGRESS → PAINTED ── SQS {jobId} ──▶ guide-creation queue
  best-effort PAINTED message ──▶ result queue
  (on failure: IN_PROGRESS → FAILED ── SQS {jobId, status: FAILED, message} ──▶ result queue)
                                                                   │
Bedrock Generation  ◀──────────────────────────────────────────────┘
  reads image + prompt, Bedrock Converse, validates JSON, writes painted_images/<jobId>/result.json,
  SQS {jobId, status: COMPLETED} ──▶ result queue, then PAINTED → COMPLETED
  (on processing failure: PAINTED → FAILED, failure notification ──▶ result queue)
                                                                   │
Send Result (backend/result)  ◀────────────────────────────────────┘
  GetItem → connectionId. PAINTED: presign image. COMPLETED: enrich palette and presign both files.
  post_to_connection ──▶ Browser { jobId, status, resultUrl?, imageUrl?, message? }
Browser downloads image_0.png and result_vallejo.json from S3 (presigned), shows them, closes the socket
```

The browser opens the WebSocket **after** upload confirmation (the job item must exist, or `$connect` returns 404) and **before** it calls Start Job, so a fast result cannot arrive before a listener exists.

## 4. Design considerations (verified against the code)

- **Asynchronous generation** begins when Start Job queues the work and returns to the browser.
- **Redelivery** uses conditional status updates and stored S3 outputs. Paint can reuse the painted image and Bedrock can reuse `result.json`. See [[SQS Queue Specification]].
- **Authentication and ownership** use a Cognito JWT authorizer for HTTP and token validation in the WebSocket connect handler. Upload Confirmation records the caller's `sub` as `userId`. Start Job and WebSocket Connect check that owner.
- **Delivery is best-effort, with no fallback**: results are only pushed over WebSocket. If the job has no `connectionId` when the result Lambda runs, the result is dropped with a warning; there is no endpoint to fetch a finished result later, and the presigned URLs last one hour.
- **Cost controls**: one image per job, downscaled to at most 1024 px before it goes to OpenAI, `quality="medium"`, `n=1`; bounded timeouts and retries on OpenAI (120 s, 2 retries, one key refresh) and Bedrock (300 s read timeout, 2 attempts).
- **Prompts and palette** come from `infra/assets/`. `FoundationStack` copies them to the static bucket. See [[S3 Bucket Specification]].
- **Presigned URLs everywhere for large bytes**: uploads (PUT) and downloads (GET) bypass the Lambdas and API Gateway.
- **Monitoring** covers the three DLQs, age of the oldest paint message and pipeline Lambda errors and throttles. The ten CloudWatch alarms have no notification actions. Both API stages write access logs.
- **Region** comes from the `AWS_REGION` repository variable.

## 5. Known gaps and risks

1. Start Job accepts only `UPLOADED` jobs. Retrying a failed job requires a new upload.
2. The WebSocket is the only delivery path. A disconnected client can miss a result or a failure notification.
3. The frontend checks file size and type. The presigned PUT constrains the signed content type.

## 6. Related Pages

- [[Home]] — project overview and current status
- [[API Contract]] — REST and WebSocket shapes
- [[Data Model]] — DynamoDB jobs table
- [[SQS Queue Specification]] — queues between stages
- [[S3 Bucket Specification]] — buckets and key layout
- [[Lambdas]] — Lambda index
- [[Frontend]] — web app
- [[CI-CD]] — workflows
