# S3 Bucket Specification

Cross-cutting reference for every S3 bucket **Miniature AI Guide** uses, rebuilt from the code (`backend/*/handler.py`, `.github/workflows/`) and the module READMEs. The buckets and their policies are not defined in the repo (no IaC); bucket names come from environment variables, and settings such as lifecycle rules, encryption and CORS are marked Needs verification where the repo cannot confirm them.

## 1. Bucket inventory

Four buckets are referenced. The earlier design's separate "Bedrock generation output" and "PDF output" buckets do not exist: all pipeline output goes to the single paint/results bucket.

| # | Bucket | Env var / variable | Purpose |
|---|---|---|---|
| 1 | Uploads | `UPLOAD_BUCKET_NAME` | The user's reference image, `uploads/<jobId>/<safeFileName>` |
| 2 | Static / config | `STATIC_BUCKET_NAME` | Prompts and the Vallejo palette, read by the Lambdas |
| 3 | Paint / results | `PAINT_BUCKET_NAME` | Painted image and result files, `painted_images/<jobId>/…` |
| 4 | Frontend hosting | `FRONTEND_S3_BUCKET` (GitHub variable) | The built web app |

### 1.1 Uploads bucket

- **Layout**: `uploads/<jobId>/<safeFileName>`. Exactly one non-empty object per job is expected; zero-byte "folder marker" objects are ignored by every reader.
- **Writes**: the browser, with one `PUT` to the presigned URL from [[Lambda - Presigned URL]] (URL lifetime 900 s by default). The Lambda only signs.
- **Reads**: [[Lambda ‐ Upload Confirmation]] and [[Lambda - Start Job]] (`ListObjectsV2` under the prefix); [[Lambda - Paint]] (list plus `GetObject` of the first key in sorted order).
- **Access**: private (Block Public Access enabled, no versioning, per the `lambda_upload` README; the dev bucket there is `miniature-ai-guide-uploads-dev`). **CORS** must allow `PUT` with the `Content-Type` header from the frontend's origin, otherwise the browser reports "Network error while uploading to S3" (see `frontend/README.md`).
- **Lifecycle**: not defined in the repo. Earlier design notes stated a 24-hour expiry on `uploads/` (plus [[Lambda - Periodic Cleanup]] as a backstop, which is not built) — Needs verification.

### 1.2 Static / config bucket

| Key | Read by | Content |
|---|---|---|
| `prompts/paint_images_prompt.txt` | [[Lambda - Paint]] | Painting prompt for OpenAI (a copy of `docs/paint_images_prompt.txt` in the main repo) |
| `prompts/miniature-photo-to-rgb-prompt.md` | [[Lambda - Bedrock Generation]] | Colour-extraction prompt for Bedrock (copy in `docs/miniature-photo-to-rgb-prompt.md`) |
| `vallejo/vallejo_colors.csv` | [[Lambda - Send Result]] | Vallejo palette, columns `reference,Color,name,r,g,b,hex` |

The repo does not say how these objects get into the bucket; changing the files under `docs/` does not update the bucket by itself. Access is read-only (`GetObject`) for the Lambdas.

### 1.3 Paint / results bucket

| Key | Written by | Read by |
|---|---|---|
| `painted_images/<jobId>/image_0.png` | [[Lambda - Paint]] (via a 5-minute presigned PUT it signs for itself) | Bedrock Generation (`GetObject`); the browser via a 1-hour presigned URL |
| `painted_images/<jobId>/result.json` | [[Lambda - Bedrock Generation]] (`PutObject`) | Send Result |
| `painted_images/<jobId>/result_vallejo.json` | [[Lambda - Send Result]] (`PutObject`) | The browser via a 1-hour presigned URL |

- **Delivery**: the result Lambda returns presigned GET URLs (`PRESIGNED_URL_TTL_SECONDS = 3600`) for `result_vallejo.json` and `image_0.png` in the WebSocket message. The URLs inherit the signing role's permissions: that role needs `s3:GetObject` on `painted_images/*` or the URLs answer 403.
- **Access**: private; Block Public Access must stay on (presigned URLs work without public access).
- **CORS**: required for browser `GET` from the frontend's origin — only the `GET` method is needed. Setup steps are in `docs/s3-cors-setup.md` in the main repo (written in Russian; it names `result.json`, but the browser actually downloads `result_vallejo.json`; both live under the same prefix, so the same rule covers them).
- **Lifecycle**: not defined in the repo. Nothing in the code deletes these objects, so retention is whatever the bucket configuration says — Needs verification. The earlier 5-day expiry applied to PDFs, which are not produced.

### 1.4 Frontend hosting bucket

Written by `deploy-frontend.yml`: `aws s3 sync ./dist s3://$FRONTEND_S3_BUCKET --delete`, followed by a CloudFront invalidation when `CLOUDFRONT_DISTRIBUTION_ID` is set. `docs/IAM-PERMISSIONS-AMD-ROLES.md` describes a policy that grants read access to a CloudFront distribution only (private bucket behind CloudFront with Origin Access Control). See [[CI-CD]] and [[Frontend]].

## 2. Data flow across buckets

```
Browser ──PUT (presigned)──▶ [1 Uploads]  uploads/<jobId>/<file>
                                  │  list: Upload Confirmation, Start Job
                                  │  list + get: Paint
                                  ▼
            [2 Static] prompts/paint_images_prompt.txt ──▶ Paint ──▶ [3 Results] painted_images/<jobId>/image_0.png
                                                                              │ get
            [2 Static] prompts/miniature-photo-to-rgb-prompt.md ──▶ Bedrock ──▶ painted_images/<jobId>/result.json
                                                                              │ get
            [2 Static] vallejo/vallejo_colors.csv ──▶ Send Result ──▶ painted_images/<jobId>/result_vallejo.json
                                                                              │
Browser ◀──GET (presigned, 1 h)── image_0.png, result_vallejo.json ◀──────────┘
```

All three prefixes use the same `<jobId>` UUID (`uploads/<jobId>/…` in bucket 1, `painted_images/<jobId>/…` in bucket 3). The earlier note about an inconsistent bare `<uuid>/` prefix no longer applies.

## 3. Open questions and risks

- **Lifecycle and retention**: no rule is visible in the repo for any bucket, and no Lambda deletes data. Uploaded photos and generated images could be retained indefinitely if no rules exist — Needs verification.
- **Encryption and versioning** are not mentioned anywhere in the code or READMEs (only "no versioning" for the dev uploads bucket).
- **CORS** has to be configured on two buckets (PUT on uploads, GET on results); both are manual and per-origin.
- **Prompt and palette deployment** into the static bucket is manual and undocumented.
- **IAM** policies are only partly documented: examples exist for `bedrock`, `result` and in `docs/IAM-PERMISSIONS-AMD-ROLES.md` for the upload-side Lambdas and the WebSocket Lambdas; none is stored for `paint`.

## 4. Related Pages

- [[High Level Design]] — architecture
- [[Data Model]] — `imageUrls` references objects in the uploads bucket
- [[Lambdas]] — Lambda index
- [[Lambda - Presigned URL]], [[Lambda ‐ Upload Confirmation]], [[Lambda - Start Job]], [[Lambda - Paint]], [[Lambda - Bedrock Generation]], [[Lambda - Send Result]] — per-Lambda S3 access
- [[Lambda - Periodic Cleanup]] — planned backstop, not built
- [[Home]] — project overview
