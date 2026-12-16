# Lambda Functions

The eight implemented functions use `PythonLambda` in `infra/constructs/python_lambda.py`. CDK packages them for Python 3.12, gives each 256 MB and lets CloudFormation generate the function names. The HTTP and WebSocket functions use the 15 s default timeout. `PipelineStack` sets 900 s for Paint and Bedrock and 60 s for Send Result. See [[CI-CD]].

| Lambda | Module | Trigger | Status | Page |
|---|---|---|---|---|
| Presigned URL | `backend/lambda_upload` | API Gateway HTTP API `POST /upload-urls` | **Implemented** | [[Lambda - Presigned URL]] |
| Upload confirmation | `backend/upload-confirmation` | API Gateway HTTP API `PUT /jobs` | **Implemented** | [[Lambda ‐ Upload Confirmation]] |
| `$connect` route handler | `backend/open_connection` | API Gateway WebSocket `$connect` | **Implemented** | [[Lambda - WebSocket Connect]] |
| `$disconnect` route handler | `backend/close_connection` | API Gateway WebSocket `$disconnect` | **Implemented** | [[Lambda - WebSocket Disconnect]] |
| Start job | `backend/start_job` | API Gateway HTTP API `POST /jobs/{jobId}/instruction` | **Implemented** | [[Lambda - Start Job]] |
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
