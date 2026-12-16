# Frontend

CloudFront serves the Vite build from a private S3 bucket. The [frontend README](https://github.com/Pavel-Kuchynski/miniature-ai-guide/blob/main/frontend/README.md) covers development and deployment. See [[API Contract]] for the endpoints.

## What the user sees

1. Sign in through the Cognito **Hosted UI** (Authorization Code + PKCE, via `aws-amplify`).
2. Select **one** image (JPEG, PNG, WebP or GIF, at most 15 MB; `validation.js`) and optionally write free-text "wishes" (up to 500 characters) that are sent as the job `instruction`.
3. *Upload image*: the app requests one presigned URL, `PUT`s the file straight to S3 with a progress bar, and shows a *Generate Instruction* button.
4. *Generate Instruction* runs three steps in order: `PUT /jobs` (create the job), open the status WebSocket (non-fatal if it fails), `POST /jobs/{jobId}/instruction` (start generation). Listening starts before the start call, so a fast result is not missed.
5. Results arrive in two steps. On the first message (`PAINTED`) the app downloads only the painted image from the presigned URL and shows it (image zoom works) with the info message "Image is ready. Analysing colours…", while the socket stays open. On `COMPLETED` it downloads the colour list and adds the palette (Vallejo reference and name, and a quantity per paint) under the image, which is not downloaded again; then the socket is closed. If no `PAINTED` message came first, `COMPLETED` loads both. A `PAINTED` that is late, duplicated, for another job or after *Start over* is ignored. A failure message shows "Generation failed: …", keeps an image that is already shown and closes the socket. *Start over* resets the view.

## Modules (`frontend/src/`)

| Module | Role |
|---|---|
| `main.js` | Bootstrap: mounts the auth bar and the upload view |
| `auth.js`, `authView.js` | Configure Amplify from required Vite build values, handle Hosted UI login and logout, and supply tokens for HTTP and WebSocket requests. |
| `api.js` | `requestUploadUrls`, `createJob`, `requestInstructionGeneration`, plus result downloads (`fetchResultImage`, `fetchResultColors`); all `fetch` calls are isolated here |
| `uploadClient.js` | `PUT` to the presigned URL via `XMLHttpRequest` (for progress); sends the file's own `Content-Type`, which must match the signed one |
| `websocketClient.js` | Opens `<VITE_WS_BASE_URL>?jobId=…&token=…&accessToken=…` (10 s timeout), validates result messages (`parseResultMessage`: `PAINTED` needs `imageUrl`, `COMPLETED` needs `resultUrl` and `imageUrl`), closes the socket |
| `uploadView.js` | The single view: state machine for select / upload / generate / result |
| `validation.js` | File count (exactly 1), type and size checks |

## Configuration

| Variable | Used by | Description |
|---|---|---|
| `VITE_API_BASE_URL` | `api.js` | HTTP API base URL including the stage; empty means same-origin |
| `VITE_WS_BASE_URL` | `websocketClient.js` | `wss://` URL of the WebSocket API stage |
| `VITE_COGNITO_USER_POOL_ID` | `auth.js` | Cognito user pool ID |
| `VITE_COGNITO_CLIENT_ID` | `auth.js` | App client ID |
| `VITE_COGNITO_HOSTED_UI_DOMAIN` | `auth.js` | Hosted UI hostname without a scheme |
| `VITE_FRONTEND_REDIRECT_URLS` | `auth.js` | Comma-separated callback and sign-out URLs registered on the app client |

Set all six values in the git-ignored `frontend/.env.local` for development. [[CI-CD]] reads the API URLs from CDK outputs and supplies the four authentication settings from GitHub repository variables with the `VITE_` prefix added at build time. [[Lambda - Send Result]] receives its `VITE_WS_BASE_URL` directly from the WebSocket stage.

## Development

From `frontend/`: `npm install`, `npm run dev` (Vite, http://localhost:5173), `npm run build` (output in `dist/`), `npm test` (Vitest + jsdom), `npm run lint`, `npm run format`. CI uses Node.js 24.

## Browser requirements on the backend

- API Gateway must answer the CORS preflight for `/upload-urls`, `/jobs` and `/jobs/{jobId}/instruction`.
- The uploads bucket needs a CORS rule allowing `PUT` with `Content-Type`, and the results bucket a rule allowing `GET` ([[S3 Bucket Specification]]).
- Error handling shows the `error` field of the response body, so API errors appear as codes such as `InvalidRequest` rather than the longer `message`.

## Related Pages

- [[API Contract]] — endpoints and message shapes
- [[Lambda - Presigned URL]], [[Lambda ‐ Upload Confirmation]], [[Lambda - Start Job]], [[Lambda - WebSocket Connect]], [[Lambda - Send Result]] — the backend pieces it talks to
- [[CI-CD]] — frontend build and deployment
- [[Home]] — project overview
