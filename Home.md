# Miniature AI Guide — Wiki

AI-powered tool that helps painters colour miniature models. A user uploads one reference image of a miniature; the system generates a painted version of it with OpenAI, asks Amazon Bedrock to identify the colours used, matches them to the nearest Vallejo paints, and pushes the result (painted image plus colour list) back to the browser over a WebSocket. Built on AWS serverless architecture.

Documentation for this project is kept here in the wiki instead of Confluence — architecture, decisions and per-module detail live in these pages, alongside [Issues](../../issues) for task tracking. Each backend module in the main repo also has its own `README.md` with environment variables and request/response shapes; where a wiki page and a module README disagree, the code (`handler.py`) is the source of truth.

## Architecture (as built)

```
Frontend (CloudFront, private S3 bucket, Cognito Hosted UI login)
  │
  ├─ POST /upload-urls               → Lambda: Presigned URL        1 presigned S3 PUT URL (uploads/<jobId>/)
  ├─ browser PUT                     → S3 uploads bucket
  ├─ PUT  /jobs                      → Lambda: Upload Confirmation  checks exactly 1 image, creates job (UPLOADED)
  ├─ WebSocket $connect              → Lambda: WebSocket Connect    validates Cognito JWT + job, stores connectionId
  └─ POST /jobs/{jobId}/instruction  → Lambda: Start Job            UPLOADED → IN_PROGRESS, sends SQS message
                                           │
                                           ▼  paint queue  {jobId}
                                      Lambda: Paint                 OpenAI paints the image → PAINTED
                                           │                        (PAINTED or FAILED message to result queue)
                                           ▼  guide-creation queue  {jobId}
                                      Lambda: Bedrock Generation    Bedrock extracts colour list → COMPLETED
                                           │                        (COMPLETED or FAILED message to result queue)
                                           ▼  result queue  {jobId, status}
                                      Lambda: Send Result           Vallejo matching, presigned URLs,
                                                                    pushes result over WebSocket
  WebSocket $disconnect              → Lambda: WebSocket Disconnect removes connection metadata
```

Job state lives in one DynamoDB table (`UPLOADED` → `IN_PROGRESS` → `PAINTED` → `COMPLETED`, or `FAILED`) — see [[Data Model]]. Stages are connected by SQS queues — see [[SQS Queue Specification]]. A `docs/Architecture design.drawio` diagram in the main repo still shows an earlier, wider plan (it includes a PDF-generation stage and a `bedrock_generate` queue that do not exist in the code).

## Current status

The eight implemented Lambdas live under `backend/`. The Python CDK app in `infra/` defines them and their triggers, roles, storage, APIs, CloudFront distribution and alarms. Cognito and the OpenAI secret are configured separately. PDF generation and periodic S3 cleanup remain planned.

## Pages

- [[High Level Design]] — components, data flow, design considerations, known gaps
- [[API Contract]] — REST endpoints, WebSocket connect URL and message shapes
- [[Data Model]] — DynamoDB table: attributes, status values and transitions, access patterns, GSI
- [[S3 Bucket Specification]] — all buckets, key layout, readers/writers, CORS, lifecycle
- [[SQS Queue Specification]] — the three queues, message shapes, producers and consumers
- [[Lambdas]] — Lambda index with one page per Lambda
- [[Frontend]] — the Vite web app: flow, environment variables, modules
- [[CI-CD]] — pull request checks and the CDK deploy workflow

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
