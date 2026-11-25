# Lambda Functions

Index of all Lambda functions in **Miniature AI Guide**. Each Lambda has its own page with implementation details; this page only tracks status, trigger and module path. Status below reflects the code in the main repo (`backend/<module>/`); a Lambda is "Implemented" when its handler and deploy workflow exist (see [[CI-CD]]). Infrastructure (function configuration, triggers, IAM) is not defined in the repo.

| Lambda | Module | Trigger | Status | Page |
|---|---|---|---|---|
| Presigned URL | `backend/lambda_upload` | API Gateway REST `POST /upload-urls` | **Implemented** | [[Lambda - Presigned URL]] |
| Upload confirmation | `backend/upload-confirmation` | API Gateway REST `PUT /jobs` | **Implemented** | [[Lambda ‐ Upload Confirmation]] |
| `$connect` route handler | `backend/open_connection` | API Gateway WebSocket `$connect` | **Implemented** | [[Lambda - WebSocket Connect]] |
| `$disconnect` route handler | `backend/close_connection` | API Gateway WebSocket `$disconnect` | **Implemented** | [[Lambda - WebSocket Disconnect]] |
| Start job | `backend/start_job` | API Gateway REST `POST /jobs/{jobId}/instruction` | **Implemented** | [[Lambda - Start Job]] |
| Paint | `backend/paint` | SQS paint queue | **Implemented** | [[Lambda - Paint]] |
| Bedrock generation | `backend/bedrock` | SQS guide-creation queue | **Implemented** | [[Lambda - Bedrock Generation]] |
| Send result | `backend/result` | SQS result queue | **Implemented** | [[Lambda - Send Result]] |
| PDF generation | — | — | Planned, no code | [[Lambda - PDF Generation]] |
| Periodic cleanup (S3 lifecycle backstop) | — | EventBridge schedule (planned) | Planned, no code | [[Lambda - Periodic Cleanup]] |

**Pipeline note**: the generation pipeline is `start_job` → paint queue → `paint` → guide-creation queue → `bedrock` → result queue → `result` (→ WebSocket). There is no Step Functions state machine and no PDF step. Job statuses are written by `upload-confirmation`, `start_job`, `paint` and `bedrock` only; `result` never writes DynamoDB — see [[Data Model]].

Conventions shared by the newer modules (`start_job`, `paint`, `bedrock`, `result`): flat module imports, a cached boto3 client factory `_get_client`, structured JSON logging with `jobId` and `stage` (`StructuredLoggerAdapter`), required environment variables read with `os.environ[...]` at call time (an unset variable raises `KeyError` at the point of use), and pytest-based tests.

## Related Pages

- [[Home]] — project overview and current status
- [[High Level Design]] — architecture, data flow and design considerations
- [[S3 Bucket Specification]] — the buckets these Lambdas read from and write to
- [[SQS Queue Specification]] — the queues that connect the pipeline stages
- [[Data Model]] — the DynamoDB jobs table
