# Data Model

This page documents the DynamoDB table behind **Miniature AI Guide** as the code uses it today: attributes, `jobStatus` values and transitions, access patterns and the secondary index. It was rewritten from the code in `backend/*/handler.py`; the table itself is not defined in the repo (no IaC), so table settings such as billing mode and whether TTL is switched on are Needs verification.

## 1. Overview

One item = one job. The job ID is the UUID that [[Lambda - Presigned URL]] generates for the `uploads/<uuid>/` prefix; the same string is the S3 prefix, the DynamoDB key, the `jobId` in SQS messages and WebSocket messages, and in log lines. There is a single table (the name comes from `JOBS_TABLE_NAME`; the module READMEs use `miniature-ai-jobs` as an example and `docs/IAM-PERMISSIONS-AMD-ROLES.md` calls it `MiniatureGuideJobs`) with one entity type. State is decentralized: each Lambda writes the status transitions it owns, and every transition after creation is a **conditional write** on the previous status.

## 2. Table

| Key | Attribute | Type |
|---|---|---|
| Partition key | `jobId` | String |
| (none) | no sort key | |

**Global secondary index `connectionId-index`**: partition key `connectionId` (String). Required by [[Lambda - WebSocket Disconnect]] to find the job for a bare `connectionId`. (The earlier design concluded no GSI was needed; the implementation added this one.)

### 2.1 Attributes

| Attribute | Type | Written by | Notes |
|---|---|---|---|
| `jobId` | S | [[Lambda ‐ Upload Confirmation]] (`PutItem`) | Partition key |
| `imageUrls` | L of S | Upload Confirmation | `s3://<bucket>/uploads/<jobId>/<file>` for each uploaded image; exactly one entry (sorted by key) |
| `jobStatus` | S | see §2.2 | `UPLOADED`, `IN_PROGRESS`, `PAINTED`, `COMPLETED`, `FAILED` |
| `createdAt` | S | Upload Confirmation | ISO-8601 UTC |
| `updatedAt` | S | every status writer | ISO-8601 UTC |
| `ttl` | N | Upload Confirmation | Epoch seconds, creation time + 7 days (`JOB_TTL_SECONDS`), set once and never extended |
| `instruction` | S | [[Lambda - Start Job]] | Optional trimmed user text; removed again if Start Job reverts the job |
| `connectionId` | S | [[Lambda - WebSocket Connect]] (sets), [[Lambda - WebSocket Disconnect]] (removes) | Current API Gateway WebSocket connection. Absent, not empty, when none |
| `connectedAt` | N | WebSocket Connect (sets), WebSocket Disconnect (removes) | Epoch seconds |
| `userId` | S | WebSocket Connect | Cognito `sub`. **Not removed** on disconnect |
| `email` | S | WebSocket Connect | Cognito `email` claim or empty string. **Not removed** on disconnect |

No code writes `pdfUrl`, `errorMessage` or a `SUCCEEDED` status; those belonged to the earlier PDF-centred design. The reason for a failure is carried in the SQS/WebSocket message (`message`), not stored on the item.

### 2.2 `jobStatus` values and transitions

```
(no item) ──Upload Confirmation──▶ UPLOADED ──Start Job──▶ IN_PROGRESS ──Paint──▶ PAINTED ──Bedrock──▶ COMPLETED
                                       ▲                        │                    │
                                       └── Start Job revert ────┘ (SQS send failed)  │
                                                  IN_PROGRESS ──Paint──▶ FAILED      PAINTED ──Bedrock──▶ FAILED
```

| Transition | Writer | Condition expression |
|---|---|---|
| (none) → `UPLOADED` | [[Lambda ‐ Upload Confirmation]] | `attribute_not_exists(jobId)` |
| `UPLOADED` → `IN_PROGRESS` | [[Lambda - Start Job]] | `jobStatus = UPLOADED`; also sets `instruction` when given |
| `IN_PROGRESS` → `UPLOADED` | Start Job (revert after a failed SQS send) | `jobStatus = IN_PROGRESS`; removes `instruction` if this request stored it |
| `IN_PROGRESS` → `PAINTED` or `FAILED` | [[Lambda - Paint]] | `jobStatus = IN_PROGRESS` |
| `PAINTED` → `COMPLETED` or `FAILED` | [[Lambda - Bedrock Generation]] | `jobStatus = PAINTED` |

[[Lambda - Send Result]] never writes the table. Each module keeps its own `job_status.py` listing only the statuses it handles (`start_job`: `UPLOADED`, `IN_PROGRESS`; `paint`: `IN_PROGRESS`, `PAINTED`, `FAILED`; `bedrock`: `PAINTED`, `COMPLETED`, `FAILED`; `result`: `PAINTED`, `COMPLETED`, `FAILED` — the values it receives in queue messages). The `paint` Lambda raises `ValueError` if it reads a status outside its own enum.

`PAINTED` is also the `status` of the "image ready" message that [[Lambda - Paint]] sends to the result queue after the `PAINTED` write and the guide-creation message; it is not a new job status, and the job stays `PAINTED` until Bedrock writes `COMPLETED`.

`COMPLETED` is written *after* the result notification is sent, so briefly the client can have the result while the item still says `PAINTED`. A job in `FAILED` or `COMPLETED` cannot be restarted: Start Job only accepts `UPLOADED` (409 otherwise), so a retry after a pipeline failure currently requires a new upload and a new `jobId`.

## 3. Access patterns

Every access is a key-based `GetItem`/`PutItem`/`UpdateItem`; the only `Query` is on the GSI. No `Scan` is used.

| Component | Operation | Details |
|---|---|---|
| [[Lambda ‐ Upload Confirmation]] | `PutItem`, then `GetItem` on conflict | Conditional on `attribute_not_exists(jobId)`; the fallback read is consistent |
| [[Lambda - WebSocket Connect]] | `GetItem`, `UpdateItem` | Existence check (eventually consistent), then `SET connectionId, connectedAt, userId, email` with **no** condition expression |
| [[Lambda - Start Job]] | `GetItem` (consistent), `UpdateItem` ×1–2 | Status check; conditional move to `IN_PROGRESS`; conditional revert |
| [[Lambda - Paint]] | `GetItem` (consistent), `UpdateItem` | Reads `jobStatus` and `instruction`; conditional write of `PAINTED`/`FAILED` |
| [[Lambda - Bedrock Generation]] | `GetItem` (consistent), `UpdateItem` | Conditional write of `COMPLETED`/`FAILED` |
| [[Lambda - Send Result]] | `GetItem` | Reads `connectionId` only (eventually consistent) |
| [[Lambda - WebSocket Disconnect]] | `Query` on `connectionId-index`, `UpdateItem` | `REMOVE connectionId, connectedAt` with `attribute_exists(jobId)` |

## 4. TTL

`ttl` is written once at creation as `now + 7 days`. A 7-day window comfortably outlives the pipeline's runtime; whether DynamoDB TTL is enabled on that attribute is a table setting outside the repo (Needs verification). Nothing in the code depends on the item disappearing.

## 5. Capacity

Not defined in the repo. The access pattern (single-item operations, spiky low volume) fits on-demand billing, which earlier design notes stated as the intent — Needs verification against the real table.

## 6. Related Pages

- [[High Level Design]] — architecture
- [[Lambda ‐ Upload Confirmation]], [[Lambda - Start Job]], [[Lambda - Paint]], [[Lambda - Bedrock Generation]] — status writers
- [[Lambda - WebSocket Connect]], [[Lambda - WebSocket Disconnect]], [[Lambda - Send Result]] — connection attributes and the GSI
- [[SQS Queue Specification]] — messages that carry job outcomes to the client
- [[S3 Bucket Specification]] — objects referenced by `imageUrls`
- [[Lambdas]] — Lambda index
- [[Home]] — project overview
