# API Contract

Endpoints the frontend calls, verified against `frontend/src/api.js`, `frontend/src/websocketClient.js` and the Lambda handlers. The API Gateway configuration itself (routes, authorizer, CORS, stage) is not stored in the repo, so route paths are taken from the client code and the module READMEs.

**Base URL**: `VITE_API_BASE_URL`, the Invoke URL of the API Gateway stage including the stage path (for example `https://<api-id>.execute-api.eu-central-1.amazonaws.com/<stage>`). **Auth**: every REST call sends `Authorization: Bearer <Cognito ID token>` (the ID token, not the access token — the Cognito User Pool authorizer rejects the access token with 401). Error bodies differ per Lambda (see below); the frontend shows the `error` field of the body, or a generic message when the body has none.

## 1. Request upload URL

Handled by [[Lambda - Presigned URL]].

- `POST /upload-urls`, `Content-Type: application/json`
- Body (only the **first** entry of each list is used; the UI sends one file):

```json
{ "fileNames": ["miniature.jpg"], "contentTypes": ["image/jpeg"] }
```

- 200:

```json
{
  "bucket": "<uploads-bucket>",
  "folder": "61c52de1-23ea-42a5-9a3c-52ccb20cb9c5",
  "prefix": "uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5",
  "uploadItems": [
    { "uploadUrl": "<presigned-put-url>", "key": "uploads/61c5.../miniature.jpg",
      "fileName": "miniature.jpg", "contentType": "image/jpeg" }
  ],
  "expiresIn": 900
}
```

`folder` is the **jobId** used by every later call. The browser then `PUT`s the file to `uploadUrl` with the same `Content-Type` that was signed. The client rejects any response whose `uploadItems` does not contain exactly one item.

- 500: `{ "error": "<text>" }` (misconfiguration or presign failure).

## 2. Confirm upload and create the job

Handled by [[Lambda ‐ Upload Confirmation]].

- `PUT /jobs`, `Content-Type: application/json`, body `{ "jobId": "<uuid>" }`
- 201 (created) or 200 (already confirmed): `{ "jobId": "<uuid>", "jobStatus": "UPLOADED" }`
- 400 `{ "error": "InvalidRequest", "message": "jobId is required" }`
- 422 `{ "error": "MissingImages", "message": "Expected 1 image, found N", "imageCount": N }`
- 500 `{ "error": "InternalError", "message": "..." }`

## 3. Open the WebSocket

Handled by [[Lambda - WebSocket Connect]] (`$connect`) and [[Lambda - WebSocket Disconnect]] (`$disconnect`).

- URL: `<VITE_WS_BASE_URL>?jobId=<jobId>&token=<Cognito ID token>` (`wss://<api-id>.execute-api.<region>.amazonaws.com/<stage>`). The job must already exist (step 2).
- The handshake is rejected when `$connect` returns a non-200 status: 400 (missing `jobId`/connection id), 401 (missing, invalid or expired token), 404 (`jobId does not exist`), 500. The browser client gives up after 10 s.
- The frontend opens the socket after step 2 and before step 4, so a fast result cannot be missed. A failed connect is non-fatal to the flow, but then the result will never reach the browser.

## 4. Start the job

Handled by [[Lambda - Start Job]].

- `POST /jobs/{jobId}/instruction`, `Content-Type: application/json`
- Body (optional): `{ "instruction": "Paint the cloak red" }` — free text, up to 1000 characters in the UI; blank values are ignored.
- 200: `{ "jobId": "<uuid>", "jobStatus": "IN_PROGRESS" }`
- 400 `InvalidRequest` (messages: `jobId is required`, `Request body must be valid JSON`, `Request body must be a JSON object`, `instruction must be a string`)
- 404 `{ "error": "NotFound", "message": "jobId does not exist" }`
- 409 `{ "error": "Conflict", "message": "jobId is already in progress or completed" }`
- 422 `{ "error": "InvalidImageCount", "message": "Exactly 1 image is required for jobId <id>", "imageCount": N }`
- 500 `{ "error": "InternalError", "message": "<fixed text>" }`

Despite the path (`/instruction`), the call starts the whole generation pipeline. The response does not contain a result: the result arrives over the WebSocket.

## 5. Result messages (WebSocket, server to client)

Sent by [[Lambda - Send Result]] to the connection stored for the job. There are no client-to-server messages. A job normally produces two pushes: `PAINTED` (the painted image, as soon as [[Lambda - Paint]] has finished) and later `COMPLETED` (the colour list) or `FAILED`.

Image ready (first push):

```json
{
  "jobId": "<uuid>",
  "status": "PAINTED",
  "imageUrl": "<presigned GET url for image_0.png>"
}
```

This message carries no `resultUrl`: the colours are not ready yet. The client keeps the WebSocket open after it. The queue behind it is a standard queue, so a `PAINTED` message can arrive twice or after `COMPLETED`; the client must ignore it then.

Success (second push, also carries the image URL again):

```json
{
  "jobId": "<uuid>",
  "status": "COMPLETED",
  "resultUrl": "<presigned GET url for result_vallejo.json>",
  "imageUrl": "<presigned GET url for image_0.png>"
}
```

Failure: `{ "jobId": "<uuid>", "status": "FAILED", "message": "<reason>" }` where `message` is optional. Reasons currently produced: `Painting failed: <ExceptionClassName>` (from [[Lambda - Paint]]), `Guide generation failed: <ExceptionClassName>` (from [[Lambda - Bedrock Generation]]) and `Result failed: ValueError` (from the result Lambda when the result data is invalid). A `FAILED` message can follow a `PAINTED` message (for example when Bedrock fails); the client keeps the already shown image and shows the error. The client should treat every status other than `PAINTED` and `COMPLETED` as a failure.

All presigned URLs are valid for one hour. The browser downloads the image directly from S3 (the paint bucket needs a CORS rule allowing `GET` from the site's origin; see [[S3 Bucket Specification]]).

`result_vallejo.json` (downloaded from `resultUrl`):

```json
{
  "colors": [
    {
      "detail": "helmet trim, chest armor",
      "quantity": 2,
      "paint": "2E4A6B",
      "vallejo_color": { "reference": "70.741", "Color": "70.741", "name": "Cam. Black Green",
                         "r": 42, "g": 45, "b": 40, "hex": "#2A2D28" }
    }
  ]
}
```

One entry per Vallejo paint; `detail` may list several details joined with `", "`, and `quantity` is how many details share the paint. The frontend normalizes `paint` and `vallejo_color.hex` to `#RRGGBB` and treats a missing or non-positive `quantity` as absent. The client closes the socket after the first terminal message for its job and ignores messages for other jobs.

## Related Pages

- [[High Level Design]] — flow and architecture
- [[Frontend]] — the client that makes these calls
- [[Lambdas]] — Lambda index
- [[Data Model]] — status values
- [[Home]] — project overview
