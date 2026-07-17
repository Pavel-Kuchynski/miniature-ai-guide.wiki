# Lambda: Send Result

**Status: Planned** — not yet built. There is no `backend/` module for this Lambda in the repo; everything on this page is design-level, derived from [[Data Model]] and [[Lambda - Bedrock Generation]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

> **Note**: this page is newly written to capture decisions made while resolving the "failure delivery has no owner" gap flagged on [[Lambda - Bedrock Generation]]'s Open Questions. If a fuller version of this page already exists elsewhere in this vault, reconcile rather than overwrite — this version should be treated as a merge candidate, not an authoritative replacement.

## Purpose

The pipeline's single delivery point to the frontend over WebSocket. Triggered by the **`result` SQS queue**, to which [[Lambda - Start Job]], [[Lambda - Bedrock Generation]], and [[Lambda - PDF Generation]] each send a notification after writing their own outcome to DynamoDB. On invocation it:

1. Reads the message (illustrative shape: `{ jobId, status, message?, pdfUrl?, errorMessage? }`).
2. `GetItem` on the jobs table by `jobId` to read `connectionId`.
3. If `connectionId` is present, calls `PostToConnection` (API Gateway Management API) to push the message to that WebSocket connection.
4. If `PostToConnection` raises `GoneException` (the connection is no longer open), clears `connectionId` on the item (`UpdateItem`, `REMOVE connectionId`).

**Confirmed design rule — this Lambda is not a source of truth.** It does **not** write `jobStatus`, `errorMessage`, or `pdfUrl` to DynamoDB under any circumstance. Those are written directly, synchronously, by whichever pipeline Lambda produced the outcome, **before** that Lambda sends the `result`-queue message this Lambda consumes (see [[Data Model]] §1's Failure-ownership resolution and §3.9). The only DynamoDB write this Lambda ever performs is clearing `connectionId` on `GoneException` — the same responsibility [[Data Model]] had originally (pre-this-decision) assigned to [[Lambda - PDF Generation]].

This design deliberately keeps this Lambda "thin": because DynamoDB is always written first and independently by the producing Lambda, a dropped, delayed, duplicated, or out-of-order message on the `result` queue can never corrupt a job's actual recorded state — at worst, the frontend sees a stale or missing progress update while the job itself is tracked correctly in DynamoDB. See [[Data Model]] §3.9 for the full rationale, including why this makes standard (non-FIFO) SQS ordering a merely cosmetic concern here rather than a correctness one.

## Expected input / output (design-level — nothing implemented yet)

**Trigger**: SQS, consuming from the `result` queue.

**Input (illustrative — exact shape not yet pinned)**:
```json
{
  "jobId": "3fa2...c9",
  "status": "SUCCEEDED",
  "pdfUrl": "https://..."
}
```
or
```json
{
  "jobId": "3fa2...c9",
  "status": "IN_PROGRESS",
  "message": "Generation complete, preparing PDF..."
}
```
or
```json
{
  "jobId": "3fa2...c9",
  "status": "FAILED",
  "errorMessage": "Bedrock retries exhausted"
}
```
The exact field names and whether `status` mirrors the `jobStatus` enum verbatim (per [[Data Model]] §2.3) or uses a broader set of values for finer-grained progress messages is not yet decided — see Open Questions.

**Output / side effects**:
- WebSocket: message pushed to the frontend via `PostToConnection`, if a `connectionId` is on file for the job.
- DynamoDB: `UpdateItem` clearing `connectionId`, but **only** on `GoneException` from `PostToConnection` — no other DynamoDB write.

## Env vars / config (plausible, not confirmed)

| Env var (proposed) | Purpose |
|---|---|
| `RESULT_QUEUE_URL` | URL of the `result` SQS queue this Lambda consumes from. |
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — [[Data Model]] §2), for the `connectionId` read and clear-on-`GoneException` write. |
| `WEBSOCKET_API_ENDPOINT` | The API Gateway Management API endpoint for the WebSocket API, needed to construct the `PostToConnection` client. |

None of these names are fixed in any doc — pin in the CDK stack when this Lambda is built.

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **SQS (consume)**: `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` on the `result` queue only.
- **DynamoDB**: `dynamodb:GetItem` (always) and `dynamodb:UpdateItem` (only exercised on `GoneException`), scoped to the jobs table ARN only — no `Scan`, no write access to any attribute other than `connectionId`.
- **API Gateway Management API**: `execute-api:ManageConnections` (i.e. `PostToConnection`) scoped to the specific WebSocket API ARN only.
- **No other AWS API access should be required.**
- **Auth / deployment posture**: not fronted by API Gateway itself — invoked only via the `result` queue, not directly reachable by an end user.

## Data flow

```
result SQS queue [planned]
   (populated by Lambda: Start Job, Lambda: Bedrock Generation,
    and Lambda: PDF Generation — each after writing its own outcome
    to DynamoDB directly)
   ▼
Lambda: Send Result  ← THIS LAMBDA, PLANNED
   │  1. Read { jobId, status, ... } from the SQS message
   │  2. GetItem(jobId) → connectionId
   │       │
   │       ├─▶ no connectionId present → nothing to push, done
   │       ▼
   │  3. PostToConnection(connectionId, message)
   │       │
   │       ├─▶ GoneException → UpdateItem(jobId): REMOVE connectionId
   │       ▼
   │  4. Done — no other DynamoDB write under any outcome
   ▼
Frontend (WebSocket client) — renders live progress / final result
```

## Open questions & risks

- **Exact message schema**: field names and the full set of `status`/progress-message values this Lambda might receive are not pinned — see Expected input/output above.
- **Ordering**: standard (non-FIFO) SQS does not guarantee delivery order for the `result` queue. Per [[Data Model]] §3.9 this is a cosmetic risk only (a stale progress message could momentarily be shown), not a correctness risk, since this Lambda never writes job state itself. FIFO (`MessageGroupId = jobId`) is a candidate mitigation if even cosmetic out-of-order display is undesirable, but is not required — no preference has been set yet on standard vs. FIFO for this queue.
- **Idempotency / duplicate delivery**: SQS's at-least-once delivery means this Lambda may receive the same message more than once. Because `PostToConnection` and the `GoneException`-triggered `connectionId` clear are both naturally idempotent (pushing the same message twice, or clearing an already-absent `connectionId`, are both harmless), no additional de-duplication logic is currently planned — flagged here in case real-world behavior proves otherwise.
- **Observability**: no structured logging/tracing convention defined yet specifically for this Lambda.

## Related Pages

- [[Lambda - Start Job]] — one of three producers sending to the `result` queue this Lambda consumes
- [[Lambda - Bedrock Generation]] — another producer; also where the "failure delivery has no owner" gap was originally flagged before this Lambda was designed to close it
- [[Lambda - PDF Generation]] — the third producer
- [[Lambda - WebSocket Connect]] / [[Lambda - WebSocket Disconnect]] — the other writers of `connectionId`; this Lambda is the third, narrowly scoped to the `GoneException` clear path
- [[Data Model]] — DynamoDB schema and access patterns this Lambda reads/writes (§2.2, §3.9, §3.10)
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs
- [[Home]] — project overview and current status
