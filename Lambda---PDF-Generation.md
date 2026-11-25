# Lambda: PDF Generation

**Status: Planned — not implemented.** There is no `backend/` module, deploy workflow or queue for this Lambda. See [[Lambdas]] for the index.

## Where this stands

The project's original goal was a step-by-step **PDF painting guide** as the deliverable (still stated in `CLAUDE.md` and shown in `docs/Architecture design.drawio`). The pipeline that is actually built ends earlier: [[Lambda - Bedrock Generation]] stores a colour list (`result.json`), [[Lambda - Send Result]] matches it to Vallejo paints and delivers the painted image plus the colour list to the browser, and the frontend renders them directly. Nothing renders a PDF.

Consequently, parts of the earlier design for this page no longer apply and were removed:

- A `pdf_generate` SQS queue fed by Bedrock Generation — does not exist; Bedrock Generation sends only to the result queue ([[SQS Queue Specification]]).
- A separate PDF output bucket with a 5-day expiry — does not exist ([[S3 Bucket Specification]]).
- `jobStatus = SUCCEEDED`, `pdfUrl` and `errorMessage` on the job item — the code never writes them; the terminal statuses are `COMPLETED` and `FAILED` ([[Data Model]]).
- Failure notification by this Lambda — the pipeline's failure messages come from [[Lambda - Paint]] and the result Lambda.

## If PDF generation is added later

Needs verification with the project owner before building; the points below are open design questions, not decisions:

- **Trigger**: a new SQS queue fed by [[Lambda - Bedrock Generation]] (or by [[Lambda - Send Result]]), following the "one queue per hand-off" pattern used by the rest of the pipeline.
- **Input**: `result_vallejo.json` and `image_0.png` under `painted_images/<jobId>/` in the paint bucket are the natural inputs; the painted image and Vallejo colour list already exist there.
- **Output location and delivery**: a new key or bucket, delivered through a presigned GET URL over the existing WebSocket message.
- **Status model**: whether a new job status (for example a post-`COMPLETED` state) is needed, and who owns it. Status writes in this system are owned by the Lambda that finishes a stage and are conditional on the previous status.
- **Rendering approach** (library, HTML-to-PDF or direct), retry policy, and idempotency are all undecided.

## Related Pages

- [[Lambda - Bedrock Generation]] — produces `result.json`
- [[Lambda - Send Result]] — delivers the current result to the browser
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
