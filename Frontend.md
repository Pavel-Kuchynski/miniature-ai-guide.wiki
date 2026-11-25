# Frontend

The web app in `frontend/` of the main repo: vanilla JavaScript (ES modules), HTML and CSS, bundled with Vite and hosted as a static site in S3 (optionally behind CloudFront). No UI framework. The module README (`frontend/README.md`) is the detailed reference; this page summarizes the parts that matter for the rest of the system. See [[API Contract]] for the endpoints it calls and [[High Level Design]] for the overall flow.

## What the user sees

1. Sign in through the Cognito **Hosted UI** (Authorization Code + PKCE, via `aws-amplify`).
2. Select **one** image (JPEG, PNG, WebP or GIF, at most 15 MB; `validation.js`) and optionally write free-text "wishes" (up to 1000 characters) that are sent as the job `instruction`.
3. *Upload image*: the app requests one presigned URL, `PUT`s the file straight to S3 with a progress bar, and shows a *Generate Instruction* button.
4. *Generate Instruction* runs three steps in order: `PUT /jobs` (create the job), open the status WebSocket (non-fatal if it fails), `POST /jobs/{jobId}/instruction` (start generation). Listening starts before the start call, so a fast result is not missed.
5. When a result message for the job arrives, the app downloads the painted image and the colour list from the presigned URLs and shows them (image zoom, palette with Vallejo reference and name, and a quantity per paint). A failure message shows "Generation failed: …". The socket is closed after the first terminal message. *Start over* resets the view.

## Modules (`frontend/src/`)

| Module | Role |
|---|---|
| `main.js` | Bootstrap: mounts the auth bar and the upload view |
| `auth.js`, `authView.js` | Cognito Hosted UI sign-in/out via Amplify; `getIdToken()` supplies the **ID token** used as the Bearer token. The user pool, app client and Hosted UI domain are constants in `auth.js`, not environment variables |
| `api.js` | `requestUploadUrls`, `createJob`, `requestInstructionGeneration`, plus result downloads (`fetchResultImage`, `fetchResultColors`); all `fetch` calls are isolated here |
| `uploadClient.js` | `PUT` to the presigned URL via `XMLHttpRequest` (for progress); sends the file's own `Content-Type`, which must match the signed one |
| `websocketClient.js` | Opens `<VITE_WS_BASE_URL>?jobId=…&token=…` (10 s timeout), validates result messages (`parseResultMessage`), closes the socket |
| `uploadView.js` | The single view: state machine for select / upload / generate / result |
| `validation.js` | File count (exactly 1), type and size checks |

## Configuration

| Variable | Used by | Description |
|---|---|---|
| `VITE_API_BASE_URL` | `api.js` | REST base URL including the stage; empty means same-origin |
| `VITE_WS_BASE_URL` | `websocketClient.js` | `wss://` URL of the WebSocket API stage |

Set both in `frontend/.env.local` (git-ignored) for development; the deploy workflow takes them from repository variables ([[CI-CD]]). The result Lambda reads an environment variable with the same name, `VITE_WS_BASE_URL` ([[Lambda - Send Result]]).

## Development

From `frontend/`: `npm install`, `npm run dev` (Vite, http://localhost:5173), `npm run build` (output in `dist/`), `npm test` (Vitest + jsdom), `npm run lint`, `npm run format`. CI uses Node 20; the README states Node 18+ as the minimum.

## Browser requirements on the backend

- API Gateway must answer the CORS preflight for `/upload-urls`, `/jobs` and `/jobs/{jobId}/instruction`.
- The uploads bucket needs a CORS rule allowing `PUT` with `Content-Type`, and the results bucket a rule allowing `GET` ([[S3 Bucket Specification]]).
- Error handling shows the `error` field of the response body, so API errors appear as codes such as `InvalidRequest` rather than the longer `message`.

## Related Pages

- [[API Contract]] — endpoints and message shapes
- [[Lambda - Presigned URL]], [[Lambda ‐ Upload Confirmation]], [[Lambda - Start Job]], [[Lambda - WebSocket Connect]], [[Lambda - Send Result]] — the backend pieces it talks to
- [[CI-CD]] — frontend deploy workflow
- [[Home]] — project overview
