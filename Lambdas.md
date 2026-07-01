# Lambda Functions

This page is the index ("block") of all Lambda functions in **Miniature AI Guide**, per the component breakdown in [[High Level Design]] §2. Each Lambda has its own page with implementation details; this page only tracks status and links out.

| Lambda | Status | Page |
|---|---|---|
| Presigned URL (`backend/lambda_upload`) | **Implemented** | [[Lambda - Presigned URL]] |
| Upload confirmation (DynamoDB `PutItem`) | Planned | See [[High Level Design]] §2, §3.1 and [[Data Model]] §2.2 — dedicated page not yet created |
| Start job | Planned | [[Lambda - Start Job]] |
| Periodic cleanup (S3 lifecycle backstop) | Planned | [[Lambda - Periodic Cleanup]] |
| `$connect` route handler | Planned | [[Lambda - WebSocket Connect]] |
| `$disconnect` route handler | Planned | [[Lambda - WebSocket Disconnect]] |
| PDF Lambda | Planned | [[Lambda - PDF Generation]] |

See [[High Level Design]] for how these fit into the overall architecture, data flow, and design trade-offs.

## Related Pages

- [[Home]] — project overview and current status
- [[High Level Design]] — detailed architecture: components, data flow, design trade-offs, and open risks
