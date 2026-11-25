# Miniature AI Guide — Wiki

AI-powered tool that helps painters colour miniature models. A user uploads one reference image of a miniature; the system generates a painted version of it with OpenAI, asks Amazon Bedrock to identify the colours used, matches them to the nearest Vallejo paints, and pushes the result (painted image plus colour list) back to the browser over a WebSocket. Built on AWS serverless architecture.

Documentation for this project is kept here in the wiki instead of Confluence — architecture, decisions and per-module detail live in these pages, alongside [Issues](../../issues) for task tracking. Each backend module in the main repo also has its own `README.md` with environment variables and request/response shapes; where a wiki page and a module README disagree, the code (`handler.py`) is the source of truth.

## Architecture (as built)

```
Frontend (S3 static hosting, Cognito Hosted UI login)
  │
  ├─ POST /upload-urls               → Lambda: Presigned URL        1 presigned S3 PUT URL (uploads/<jobId>/)
  ├─ browser PUT                     → S3 uploads bucket
  ├─ PUT  /jobs                      → Lambda: Upload Confirmation  checks exactly 1 image, creates job (UPLOADED)
  ├─ WebSocket $connect              → Lambda: WebSocket Connect    validates Cognito JWT + job, stores connectionId
  └─ POST /jobs/{jobId}/instruction  → Lambda: Start Job            UPLOADED → IN_PROGRESS, sends SQS message
                                           │
                                           ▼  paint queue  {jobId}
                                      Lambda: Paint                 OpenAI paints the image → PAINTED
                                           │                        (failure: FAILED + message to result queue)
                                           ▼  guide-creation queue  {jobId}
                                      Lambda: Bedrock Generation    Bedrock extracts colour list → COMPLETED
                                           │                        (writes result.json, sends COMPLETED)
                                           ▼  result queue  {jobId, status}
                                      Lambda: Send Result           Vallejo matching, presigned URLs,
                                                                    pushes result over WebSocket
  WebSocket $disconnect              → Lambda: WebSocket Disconnect removes connection metadata
```

Job state lives in one DynamoDB table (`UPLOADED` → `IN_PROGRESS` → `PAINTED` → `COMPLETED`, or `FAILED`) — see [[Data Model]]. Stages are connected by SQS queues — see [[SQS Queue Specification]]. A `docs/Architecture design.drawio` diagram in the main repo still shows an earlier, wider plan (it includes a PDF-generation stage and a `bedrock_generate` queue that do not exist in the code).

## Current status

All Lambdas in the table below except PDF Generation and Periodic Cleanup are implemented in the main repo (`backend/<module>/`) and have a deploy workflow (see [[CI-CD]]). The previous design (Step Functions orchestration, 4 reference images, a PDF painting guide as the deliverable, `pdf_generate` queue) is **not** what the code does today: the pipeline takes **one** image and delivers a painted image plus a Vallejo colour list. PDF generation and the periodic S3 cleanup remain planned, with no code. Infrastructure (API Gateway, Cognito, S3, DynamoDB, SQS, Secrets Manager) is not defined in the repository.

## Pages

- [[High Level Design]] — components, data flow, design considerations, known gaps
- [[API Contract]] — REST endpoints, WebSocket connect URL and message shapes
- [[Data Model]] — DynamoDB table: attributes, status values and transitions, access patterns, GSI
- [[S3 Bucket Specification]] — all buckets, key layout, readers/writers, CORS, lifecycle
- [[SQS Queue Specification]] — the three queues, message shapes, producers and consumers
- [[Lambdas]] — Lambda index with one page per Lambda
- [[Frontend]] — the Vite web app: flow, environment variables, modules
- [[CI-CD]] — GitHub Actions workflows (PR tests, per-Lambda deploy, frontend deploy)

### Lambda pages

- [[Lambda - Presigned URL]] — `backend/lambda_upload`
- [[Lambda ‐ Upload Confirmation]] — `backend/upload-confirmation`
- [[Lambda - WebSocket Connect]] — `backend/open_connection`
- [[Lambda - WebSocket Disconnect]] — `backend/close_connection`
- [[Lambda - Start Job]] — `backend/start_job`
- [[Lambda - Paint]] — `backend/paint`
- [[Lambda - Bedrock Generation]] — `backend/bedrock`
- [[Lambda - Send Result]] — `backend/result`
- [[Lambda - PDF Generation]] — planned, not implemented
- [[Lambda - Periodic Cleanup]] — planned, not implemented
