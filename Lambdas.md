# Lambda Functions

This page is the index ("block") of all Lambda functions in **Miniature AI Guide**, per the component breakdown in [[High Level Design]] §2. Each Lambda has its own page with implementation details; this page only tracks status and links out.

| Lambda | Status | Page |
|---|---|---|
| Presigned URL (`backend/lambda_upload`) | **Implemented** | [[Lambda - Presigned URL]] |
| Upload confirmation (DynamoDB `PutItem`) | **Implemented**| [[Lambda ‐ Upload Confirmation]] |
| Start job | **Implemented**| [[Lambda - Start Job]] |
| Paint | Planed | [[Lambda - Paint]] 
| Bedrock generation | Planned | [[Lambda - Bedrock Generation]] |
| Periodic cleanup (S3 lifecycle backstop) | Planned | [[Lambda - Periodic Cleanup]] |
| `$connect` route handler | **Implemented**| [[Lambda - WebSocket Connect]] |
| `$disconnect` route handler | **Implemented**| [[Lambda - WebSocket Disconnect]] |
| PDF Lambda | Planned | [[Lambda - PDF Generation]] |

**Architecture note**: the generation pipeline no longer uses Step Functions to orchestrate Bedrock invocation, JSON validation, and PDF rendering as separate states. Per a project-owner decision, a single Lambda ([[Lambda - Bedrock Generation]]) calls Amazon Bedrock and writes the result JSON/images directly to a separate output S3 bucket under a `<uuid>/` prefix; [[Lambda - PDF Generation]] then picks that up (trigger mechanism not yet decided — see that page) to render the final PDF. See [[High Level Design]] for the updated pipeline shape.

See [[High Level Design]] for how these fit into the overall architecture, data flow, and design trade-offs.

## Related Pages

- [[Home]] — project overview and current status
- [[High Level Design]] — detailed architecture: components, data flow, design trade-offs, and open risks
- [[S3 Bucket Specification]] — all S3 buckets these Lambdas read from/write to: purpose, access control, and lifecycle policies
