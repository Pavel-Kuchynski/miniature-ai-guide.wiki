# Lambda: Presigned URL (`backend/lambda_upload`)

**Status: Implemented.** Entry point `handler.lambda_handler`; event parsing helpers in `event_parser.py`. See [[Lambdas]] for the index and [[High Level Design]] for where this fits in the upload flow.

## Purpose

Issues an S3 presigned `PUT` URL for the reference image, under a fresh UUID prefix `uploads/<uuid>/`. The UUID is generated on every call (`uuid.uuid4()`) and **is the job ID** for the rest of the pipeline: the frontend passes it on as `jobId` to [[Lambda ‐ Upload Confirmation]], the WebSocket connect URL and [[Lambda - Start Job]]. The Lambda itself never touches object bytes and never writes to DynamoDB.

The project originally issued 4 URLs per call. Since the move to a single reference image (`UPLOAD_IMAGE_COUNT = 1` in `handler.py`), **exactly one** upload item is returned per invocation.

## Trigger and contract

API Gateway REST, `POST /upload-urls`, authorized with the Cognito ID token (see [[API Contract]]).

- `fileNames` / `contentTypes` (or the singular `fileName` / `contentType`) can come from the query string or the JSON body (including a base64-encoded body). **Body values override query values.** Values may be lists, comma-separated strings or scalars.
- Only the **first** file name and content type are used; extra entries are ignored.
- A missing file name falls back to `file_1.bin`. A missing content type falls back to the first supplied content type, else `application/octet-stream`.
- File names are sanitized (`os.path.basename` after normalizing `\` to `/`, characters outside `A-Za-z0-9._-` replaced with `_`, truncated to 255 characters; empty, `.`, `..` or all-underscore results fall back to `file_<n>.bin`).
- The `ContentType` is signed into the URL: the browser's `PUT` must send the same `Content-Type` header or S3 returns 403 `SignatureDoesNotMatch`.

**Success (200)**: `{ bucket, folder, prefix, uploadItems: [{ uploadUrl, key, fileName, contentType }], expiresIn }`. `folder` holds the UUID (it is a key prefix, not a real S3 folder); `prefix` is `uploads/<uuid>`. Responses carry permissive CORS headers (`Access-Control-Allow-Origin: *`, methods `OPTIONS,POST`).

**Errors (500)**, body `{ "error": "<text>" }`:

| Cause | `error` |
|---|---|
| `UPLOAD_BUCKET_NAME` unset | `Server misconfiguration: UPLOAD_BUCKET_NAME is not set.` |
| `UPLOAD_URL_EXPIRES_SECONDS` not an integer, `<= 0`, or `> 604800` | `Server misconfiguration: UPLOAD_URL_EXPIRES_SECONDS is invalid.` |
| boto3 `ClientError` / `ParamValidationError` while presigning | `Failed to create upload URL.` |

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `UPLOAD_BUCKET_NAME` | yes | Uploads bucket (see [[S3 Bucket Specification]]) |
| `UPLOAD_URL_EXPIRES_SECONDS` | no | URL lifetime in seconds, default `900`, maximum `604800` (7 days, the S3 presigned-URL limit) |

## Logging

Structured JSON logs. `jobId` in the log context is read from the request (body first, then query string) and is `unknown` when the caller sends none — the new UUID is **not** the logged `jobId`, because it is created after the log context is built.

## IAM and deployment

- Needs `s3:PutObject` on `uploads/*` of the uploads bucket (a presigned URL inherits the signing role's permissions) plus CloudWatch Logs.
- Per the module README: region `eu-central-1`, runtime Python 3.12, 128 MB, 10 s timeout, deployed manually through the console originally; function name comes from the `LAMBDA_UPLOAD_FUNCTION_NAME` repo variable in the deploy workflow (see [[CI-CD]]).
- No server-side limit on file size or content type beyond what is signed into the URL; the frontend validates type and size (15 MB) client-side only.

## Testing

From `backend/lambda_upload/`: `pip install -r requirements.txt -r requirements-dev.txt`, then `python -m unittest discover -s tests` (the suite is `unittest`-based; CI runs it with pytest).

## Related Pages

- [[Lambda ‐ Upload Confirmation]] — the next step: verifies the object landed in S3 and creates the job
- [[Lambda - Periodic Cleanup]] — planned backstop for expiring uploads
- [[S3 Bucket Specification]] — uploads bucket layout, CORS and lifecycle
- [[API Contract]] — exact endpoint shapes
- [[Lambdas]] — Lambda index
- [[High Level Design]] — architecture
- [[Home]] — project overview
