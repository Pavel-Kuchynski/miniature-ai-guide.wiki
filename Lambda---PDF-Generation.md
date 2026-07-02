# Lambda: PDF Generation

**Status: Planned** — not yet built. There is no `backend/` module for this Lambda in the repo; everything on this page is design-level, derived from [[High Level Design]] and [[Data Model]], not a description of shipped code. See [[Lambdas]] for the full Lambda index.

## Architecture change note

This Lambda previously ran as the final step of a Step Functions generation pipeline (Bedrock → Validate JSON → **PDF Lambda**), receiving the validated JSON plan as direct Step Functions state input. Per a project-owner decision, Step Functions orchestration has been removed. The pipeline is now: [[Lambda - Start Job]] triggers [[Lambda - Bedrock Generation]], which calls Bedrock and writes the result JSON/images to a separate output S3 bucket under a `<uuid>/` prefix; **this Lambda now needs to pick that output up from S3** rather than receiving it as Step Functions input. How it picks it up (most likely an S3 event trigger, matching this project's general event-driven pattern) is not yet decided — see Open Questions. The failure-delivery mechanism described below (the old Step Functions `Catch` path) also no longer has an owner — see Open Questions.

## Purpose (per [[High Level Design]], as updated)

The final step of the generation pipeline, now expected to run after [[Lambda - Bedrock Generation]] has written its output (result JSON plan + result images) to the generation output bucket under `<uuid>/`. On invocation it:

1. Reads the result JSON painting plan (and result images, as needed) from the generation output bucket under `<uuid>/` — **not** received as direct input the way Step Functions state input previously worked. Whether this Lambda re-validates the JSON on read (now that the old "Validate JSON" Step Functions state no longer exists) is undecided — see Open Questions.
2. Renders the plan into a PDF painting guide.
3. Writes the PDF to the (separate, never-public) S3 PDF output bucket — see [[High Level Design]] §2's "S3 — PDF output bucket" row. Whether this is the same bucket [[Lambda - Bedrock Generation]] writes its JSON/images to, or a distinct bucket, is undecided — see that page's Open Questions.
4. Updates the job's DynamoDB item: `jobStatus = SUCCEEDED`, `pdfUrl` populated, `updatedAt` refreshed (see [[Data Model]] §2.2, §2.3, §3.6).
5. Looks up the job's active WebSocket `connectionId` on the same DynamoDB item and pushes a message containing a presigned PDF GET URL to the frontend via `apigatewaymanagementapi:PostToConnection`.

This is the only Lambda in the design that writes `jobStatus = SUCCEEDED` and populates `pdfUrl` (see [[Data Model]] §2.3) — no other component transitions a job into that state.

**Failure-path behavior — ownership now unresolved.** The old design had the Step Functions `Catch` state handle Bedrock/JSON-validation failures directly: set `jobStatus = FAILED` with `errorMessage` (see [[Data Model]] §2.3, §3.7) and push the error over the same WebSocket `PostToConnection` mechanism. **That `Catch` state no longer exists.** With Step Functions removed, no component in the current docs is confirmed to own this responsibility. [[Lambda - Bedrock Generation]] is a plausible new owner for its own failures (Bedrock throttling, malformed output), and this Lambda is a plausible owner for its own failures (rendering errors, missing/malformed output from the previous step) — but **this is a genuinely open, unresolved question, not a decided design point.** See Open Questions below and on [[Lambda - Bedrock Generation]].

**`GoneException` / `connectionId` cleanup**: if `PostToConnection` raises `GoneException` (the WebSocket connection is already gone by the time this Lambda tries to push to it), the `connectionId` attribute is cleared (`REMOVE connectionId`, not set to null/empty — see [[Data Model]] §4) on that job's DynamoDB item immediately as part of handling the exception. This is treated as a **soft failure, not a job failure** — the job itself already succeeded (PDF rendered and stored, `jobStatus` already `SUCCEEDED`), so a `GoneException` must not cause this Lambda to mark the job `FAILED` or retry PDF generation. This is one of two `connectionId`-clearing paths in the system; the other is the normal-close path in [[Lambda - WebSocket Disconnect]]. The DynamoDB `ttl` attribute (7-day fixed TTL, [[Data Model]] §4) is a backstop for any other connection staleness neither path catches — it is not the primary cleanup mechanism for the `GoneException` case specifically.

## Expected input / output (design-level — nothing implemented yet)

Neither [[High Level Design]] nor [[Data Model]] pins down this Lambda's exact trigger/input contract now that Step Functions has been removed. The following is a reasonable design-level shape consistent with the updated pipeline description, not a confirmed contract.

**Trigger mechanism**: **open — not decided.** The most likely candidate, given this project's general serverless/event-driven pattern, is an S3 event trigger (`s3:ObjectCreated:*`) on the generation output bucket/prefix that [[Lambda - Bedrock Generation]] writes to. This is a reasonable guess, not a confirmed decision — flagged explicitly rather than presented as settled.

**Input (illustrative)** — if S3-event-triggered, the native S3 event payload (bucket/key of the newly created object), from which this Lambda would derive the `jobId` (e.g., by parsing the `<uuid>/` prefix from the object key) and then read the full result JSON/images itself, rather than receiving the plan inline:
```json
{
  "Records": [
    {
      "s3": {
        "bucket": { "name": "<generation-output-bucket>" },
        "object": { "key": "3fa2...c9/plan.json" }
      }
    }
  ]
}
```
The exact shape of the result JSON plan depends entirely on the schema [[Lambda - Bedrock Generation]]'s output must satisfy — that schema is **not yet designed** (carried over from the pre-change open question about the JSON schema Bedrock's output must satisfy). Whether this Lambda fires once per output object (risking a partial read if images and JSON land as separate S3 events) or waits for some "all outputs written" signal is also undecided.

**Output / side effects (illustrative)**:
- S3 PDF output bucket: a new PDF object, key naming convention undecided (a plausible pattern consistent with the uploads bucket's `uploads/<uuid>/` convention would be something like `pdfs/<jobId>/guide.pdf`, but this is **not confirmed by any doc**).
- DynamoDB `UpdateItem` on `jobId` (per [[Data Model]] §3.6): `jobStatus = SUCCEEDED`, `pdfUrl`, `updatedAt`.
- WebSocket push payload (illustrative, shape not specified anywhere):
```json
{
  "jobId": "3fa2...c9",
  "status": "SUCCEEDED",
  "pdfUrl": "https://<bucket>.s3.amazonaws.com/pdfs/3fa2...c9/guide.pdf?X-Amz-..."
}
```
The exact field names are undecided. Since there's no longer a Step Functions execution to return a value to, this Lambda's own return value (if S3-event-triggered) has no caller waiting on it — only the DynamoDB update and WebSocket push are externally observable outcomes.

**`pdfUrl` storage vs. delivery**: [[Data Model]] §2.2 notes `pdfUrl` may be stored as either the full presigned GET URL or as the durable S3 key with the presigned URL minted on demand — this page's data flow assumes the latter is more robust (a presigned URL baked in at write time would eventually expire while sitting in DynamoDB, becoming a stale value on an item with a 7-day TTL), but **this is not resolved by any existing doc** — see Open Questions.

## Env vars / config (plausible, not confirmed)

No implementation exists, so these are inferred from this Lambda's stated responsibilities and the naming pattern already established by [[Lambda - Presigned URL]] (`UPLOAD_BUCKET_NAME`) and [[Lambda - Start Job]] (`JOBS_TABLE_NAME`) — not confirmed values:

| Env var (proposed) | Purpose |
|---|---|
| `GENERATION_OUTPUT_BUCKET_NAME` | S3 bucket to read [[Lambda - Bedrock Generation]]'s result JSON/images from, under `<uuid>/`. Whether this is the same bucket as `OUTPUT_BUCKET_NAME` below is undecided — see [[Lambda - Bedrock Generation]]'s Open Questions. |
| `OUTPUT_BUCKET_NAME` | S3 bucket to write the generated PDF to. Distinct from `UPLOAD_BUCKET_NAME` — per [[High Level Design]] §2, the output bucket is a separate bucket with its own (5-day) lifecycle policy. |
| `JOBS_TABLE_NAME` | Name of the DynamoDB jobs/correlation table (`MiniatureGuideJobs`, name indicative — [[Data Model]] §2), for the `UpdateItem` calls described above. |
| `WEBSOCKET_API_ENDPOINT` | The API Gateway WebSocket Management API endpoint (`https://{api-id}.execute-api.{region}.amazonaws.com/{stage}`) used to construct the `apigatewaymanagementapi` client for `PostToConnection`. |
| `PDF_URL_EXPIRES_SECONDS` | Presigned GET URL TTL for the delivered PDF link, if minted per-request rather than stored. No default is specified anywhere — [[Lambda - Presigned URL]]'s 900s default is for a short-lived upload PUT URL and isn't necessarily an appropriate default for a PDF the user is meant to download over WebSocket delivery; needs its own decision. |

None of these names are fixed in any doc — they should be pinned in the CDK stack when this Lambda is built (per [[High Level Design]] §4's AWS CDK decision), following whatever naming convention the CDK stack establishes.

## PDF rendering approach (open — not decided)

**No PDF rendering library or tool is specified anywhere in [[High Level Design]], [[Data Model]], `docs/globalIdea.md`, or `docs/progect_structure.md`.** This is a genuine open design question, not an oversight to quietly fill in — do not treat any specific library choice below as decided. Options an implementer would plausibly weigh (listed for context only, not as a recommendation):

- A pure-Python PDF generation library (e.g., ReportLab-style programmatic layout) — keeps the Lambda dependency footprint small and avoids a headless-browser cold-start/package-size penalty.
- HTML/CSS-to-PDF rendering (e.g., a headless Chromium-based tool) — easier to design visually rich guides, but meaningfully larger deployment package and slower cold start, which matters less here since this Lambda runs asynchronously off the user's synchronous request path regardless of trigger mechanism (per [[High Level Design]] §4's cold-start discussion), but still affects execution cost/duration.
- A managed/external rendering service — not mentioned anywhere in existing docs and would be a new dependency outside the current all-AWS-native design; would need explicit justification if proposed.

This decision should be made and documented (here and/or in [[High Level Design]] §4) before implementation begins, alongside a decision on the PDF's visual structure (how the validated JSON plan's steps map to pages/sections/images).

## IAM considerations (least privilege, per [[High Level Design]] §4)

- **S3 (read, generation output bucket)**: `s3:GetObject` scoped to the specific generation output bucket/prefix (`<uuid>/*`) that [[Lambda - Bedrock Generation]] writes to — this Lambda now needs read access to that bucket, which it did not need under the old Step-Functions-input design.
- **S3 (write, PDF output bucket)**: `s3:PutObject` scoped to the specific PDF output bucket, ideally further scoped to a `pdfs/*` (or equivalent) prefix if one is adopted — not bucket-wide, not `s3:*`. This Lambda should have **no access** to the uploads bucket.
- **S3 (presigned URL generation)**: if `pdfUrl` is minted as a presigned GET URL at write time (or on demand), the execution role needs whatever permission underlies `generate_presigned_url` for `get_object` — note this typically requires no extra IAM action beyond `s3:GetObject` on the target object, since presigned URL generation is a local SDK operation backed by the caller's own credentials, not a separate IAM-checked API call.
- **DynamoDB**: `dynamodb:UpdateItem` scoped to the specific jobs table ARN only, ideally further scoped (via IAM condition keys, if practical) to updates keyed by the `jobId` this Lambda derives from the triggering S3 event — no `Scan`, no wildcard table access, consistent with [[Data Model]] §3's "every access is a direct key-based operation" rule. This Lambda does not need `GetItem` on any other job's item.
- **WebSocket management**: `execute-api:ManageConnections` (the action underlying `PostToConnection`) scoped to the specific WebSocket API's ARN — not a wildcard across all API Gateway APIs in the account.
- **No other AWS API access should be required.** As with [[Lambda - Presigned URL]] and [[Lambda - Start Job]], confirm these scopes once captured in the AWS CDK IaC (per [[High Level Design]] §4) rather than granting broad managed policies.
- **Auth / deployment posture**: this Lambda is not fronted by API Gateway at all — it's invoked by an S3 event (most likely candidate — see Open Questions) or some other backend trigger, not directly reachable by an end user. There is no live risk today regardless, since nothing in this pipeline is deployed. The relevant pre-deployment gate for this Lambda specifically is IAM scoping (above), not Cognito/API Gateway auth — that gate applies to the REST/WebSocket entry points ([[Lambda - Presigned URL]], [[Lambda - Start Job]], the `$connect` route), not to this Lambda.

## Data flow

This Lambda sits at the very end of the generation pipeline, now triggered by [[Lambda - Bedrock Generation]]'s output rather than by a Step Functions state transition — see [[High Level Design]] §3.2 and [[Lambda - Bedrock Generation]] for the updated pipeline:

```
Lambda: Bedrock Generation [planned]
   │  writes result JSON plan + result images to the generation output
   │  bucket under <uuid>/ (see that page for its own retry/error handling,
   │  which now has no Step Functions Retry block to fall back on)
   ▼
Trigger — NOT DECIDED (most likely an S3 event trigger, e.g.
s3:ObjectCreated:* on the generation output bucket/prefix, matching this
project's general event-driven pattern; see Open Questions)
   ▼
Lambda: PDF Generation  ← THIS LAMBDA, PLANNED
   │  1. Read result JSON plan (and images, as needed) from the generation
   │     output bucket under <uuid>/ — re-validation on read undecided
   │     (see Open Questions; the old "Validate JSON" Step Functions state
   │     no longer exists)
   │  2. Render plan → PDF
   │  3. S3 PutObject → PDF output bucket (separate from uploads bucket;
   │     possibly the same bucket as the generation output bucket — undecided)
   │  4. DynamoDB UpdateItem(jobId): jobStatus = SUCCEEDED, pdfUrl,
   │     updatedAt                              (Data Model §3.6)
   │  5. DynamoDB GetItem/read connectionId for this jobId
   │       │
   │       ├─▶ if present: apigatewaymanagementapi:PostToConnection
   │       │     with a message containing the presigned PDF GET URL
   │       │       │
   │       │       └─▶ if PostToConnection raises GoneException:
   │       │             UpdateItem(jobId): REMOVE connectionId
   │       │             (soft failure — job stays SUCCEEDED)
   │       │
   │       └─▶ if absent (no active connection): no push is possible;
   │             per High Level Design §4/§5, this is a decided
   │             "no fallback" gap — the result sits in DynamoDB/S3
   │             until the user re-triggers generation, but is not
   │             otherwise proactively re-delivered
   ▼
Frontend receives the WebSocket push and lets the user download the PDF
directly from S3 via the presigned URL [planned]
```

**Failure path (no confirmed owner)**: if [[Lambda - Bedrock Generation]] fails (Bedrock throttling exhausted, malformed output) before ever writing to the output bucket, this Lambda is never triggered at all — so it cannot be the failure-delivery owner for *that* failure class. Whichever component ends up owning failure delivery (see Open Questions and [[Lambda - Bedrock Generation]]'s own Open Questions) would need to set `jobStatus = FAILED`/`errorMessage` and push over WebSocket using the same mechanism shown above, but this responsibility has no confirmed owner in current docs.

The `connectionId` this Lambda reads was written earlier by [[Lambda - WebSocket Connect]] at `$connect` time and may already have been cleared by [[Lambda - WebSocket Disconnect]] if the connection closed normally before this Lambda runs — in that case `connectionId` is simply absent on the item and no push is attempted (the same "no fallback" gap applies). This Lambda does not distinguish between "never connected" and "connected then disconnected" — both look identical (absent attribute) by the time it reads the item.

## Open questions & risks

None of the following are resolved by [[High Level Design]] or [[Data Model]] — they're flagged here explicitly rather than presented as decided:

- **Trigger mechanism from [[Lambda - Bedrock Generation]]'s output undecided**: an S3 event trigger is the most likely candidate given this project's general event-driven pattern, but this is not confirmed by any doc. Alternatives (e.g., Bedrock Generation directly invoking this Lambda, matching Start Job's likely direct-invoke pattern) are not ruled out either.
- **Failure-delivery ownership has no confirmed owner (new gap introduced by this architecture change)**: the old Step Functions `Catch` state owned setting `jobStatus = FAILED`/`errorMessage` and pushing the error over WebSocket. With Step Functions removed, **this responsibility is currently unowned** in the docs. Candidates include [[Lambda - Bedrock Generation]] handling its own failures, this Lambda handling failures for issues it detects on read (e.g., malformed/missing output), or a new dedicated error-handling component — none of these is decided. This is flagged as the most significant unresolved gap from the Step Functions removal, not a minor detail.
- **JSON re-validation on read undecided**: the old "Validate JSON" Step Functions state no longer exists as a separate gate. Whether this Lambda re-validates the plan JSON before rendering (and what it does on a validation failure, given the ownership gap above), or trusts [[Lambda - Bedrock Generation]]'s output unconditionally, is not specified anywhere.
- **PDF rendering library/tool undecided**: see the dedicated section above. This remains an open implementation question independent of the Step Functions removal.
- **Idempotency if invoked twice for the same job undecided**: multiple S3 events (or retries of whatever trigger mechanism is chosen) could in principle invoke this Lambda more than once for the same job (e.g., if Bedrock Generation writes multiple output objects, or the trigger retries after a transient failure). Whether a second invocation should overwrite the first PDF, produce a duplicate S3 object, or be guarded against entirely (e.g., checking `jobStatus` isn't already `SUCCEEDED` before re-rendering) is not specified anywhere.
- **Partial-failure behavior undecided**: what happens if the S3 `PutObject` succeeds but the subsequent DynamoDB `UpdateItem` fails (or vice versa)? This would leave the PDF sitting in S3 with a job record still showing a pre-`SUCCEEDED` status (or a `SUCCEEDED` record with `pdfUrl` pointing at an object that doesn't exist). No compensation/rollback strategy is described anywhere — without Step Functions, there's no built-in task-level retry to lean on either, so this Lambda would need its own retry/idempotency handling if this is deemed worth addressing.
- **Output S3 key naming convention undecided**: no doc specifies the object key pattern under the PDF output bucket (this page's `pdfs/<jobId>/guide.pdf` above is illustrative only).
- **`pdfUrl` storage form undecided**: whether DynamoDB's `pdfUrl` attribute stores a durable S3 key/URI (with a presigned GET minted fresh on each access) or a presigned URL baked in at write time (which would itself expire independent of the object's 5-day lifecycle) is not resolved — see [[Data Model]] §2.2's own note on this ambiguity.
- **`PDF_URL_EXPIRES_SECONDS` (or equivalent) value undecided**: no default expiry is specified for the delivered PDF's presigned GET URL, unlike the upload flow's documented 900s default (see [[Lambda - Presigned URL]]). Needs its own decision — likely informed by how the URL is delivered (immediate WebSocket push vs. any future on-demand re-mint).
- **Output bucket identity and lifecycle/retention undecided**: whether the generation output bucket (read by this Lambda) and the PDF output bucket (written by this Lambda) are the same bucket or two distinct buckets is not resolved — see [[Lambda - Bedrock Generation]]'s Open Questions. The PDF output bucket's own lifecycle is decided at the bucket level (5 days, per [[High Level Design]] §4), but this Lambda's interaction with it (object-level metadata/tags, if any) is not detailed.
- **No-active-connection-at-delivery-time gap**: per [[High Level Design]] §4/§5, this is a deliberate, decided "no fallback" trade-off at the architecture level, not something this Lambda is expected to solve — flagged here only so it's not mistaken for an oversight specific to this Lambda's implementation.
- **Observability**: like the rest of the pipeline, no structured logging/tracing convention is defined yet for this Lambda specifically (see [[High Level Design]] §4's general observability recommendation) — worth deciding what gets logged around PDF rendering failures, since without Step Functions' visual execution history, this is now even more important for diagnosing a stuck or silently failed job.

## Related Pages

- [[Lambda - Bedrock Generation]] — the new previous step in the pipeline; this Lambda now reads its output from S3 instead of receiving validated JSON as Step Functions state input
- [[Lambda - WebSocket Disconnect]] — the complementary `connectionId`-clearing path (normal close, vs. this page's `GoneException` path)
- [[Lambda - WebSocket Connect]] — writes the `connectionId` this Lambda later reads
- [[Lambda - Start Job]] — the pipeline's entry point; a second example of documenting a planned Lambda at design level
- [[Data Model]] — DynamoDB schema and access patterns this Lambda reads/writes (§2.2, §2.3, §3.6, §4)
- [[Lambdas]] — Lambda function index
- [[High Level Design]] — full architecture, data flow, and cross-cutting design trade-offs (§2, §3.2, §4)
- [[S3 Bucket Specification]] — the PDF output bucket's full purpose, access control, and 5-day lifecycle policy
- [[Home]] — project overview and current status
