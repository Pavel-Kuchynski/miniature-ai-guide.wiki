# S3 Bucket Specification

[FoundationStack](https://github.com/Pavel-Kuchynski/miniature-ai-guide/blob/main/infra/foundation_stack.py) defines four private S3 buckets. All block public access, require TLS, use S3-managed encryption and are retained on stack deletion.

## 1. Bucket inventory

Four buckets are referenced. The earlier design's separate "Bedrock generation output" and "PDF output" buckets do not exist: all pipeline output goes to the single paint/results bucket.

| # | Bucket | Reference | Purpose |
|---|---|---|---|
| 1 | Uploads | `UPLOAD_BUCKET_NAME` | The user's reference image, `uploads/<jobId>/<safeFileName>` |
| 2 | Static / config | `STATIC_BUCKET_NAME` | Prompts and the Vallejo palette, read by the Lambdas |
| 3 | Paint / results | `PAINT_BUCKET_NAME` | Painted image and result files, `painted_images/<jobId>/…` |
| 4 | Frontend hosting | `FrontendStack` receives the bucket from `FoundationStack` | Built web app |

### 1.1 Uploads bucket

- **Layout**: `uploads/<jobId>/<safeFileName>`. Exactly one non-empty object per job is expected; zero-byte "folder marker" objects are ignored by every reader.
- **Writes**: the browser, with one `PUT` to the presigned URL from [[Lambda - Presigned URL]] (URL lifetime 900 s by default). The Lambda only signs.
- **Reads**: [[Lambda ‐ Upload Confirmation]] and [[Lambda - Start Job]] (`ListObjectsV2` under the prefix); [[Lambda - Paint]] (list plus `GetObject` of the first key in sorted order).
- The uploads bucket allows browser `PUT` from the CloudFront and local development origins.
- S3 Lifecycle expires uploads after one day. [[Lambda - Periodic Cleanup]] remains a proposal.

### 1.2 Static / config bucket

| Key | Read by | Content |
|---|---|---|
| `prompts/paint_images_prompt.txt` | [[Lambda - Paint]] | Painting prompt for OpenAI |
| `prompts/miniature-photo-to-rgb-prompt.md` | [[Lambda - Bedrock Generation]] | Colour-extraction prompt for Bedrock |
| `vallejo/vallejo_colors.csv` | [[Lambda - Send Result]] | Vallejo palette, columns `reference,Color,name,r,g,b,hex` |

`FoundationStack` deploys these three files from `infra/assets/` at the keys shown above. Pruning is disabled. Updates overwrite the seeded keys and leave unrelated objects alone. The pipeline Lambdas have read-only access to the static files they use.

### 1.3 Paint / results bucket

| Key | Written by | Read by |
|---|---|---|
| `painted_images/<jobId>/image_0.png` | [[Lambda - Paint]] (via a 5-minute presigned PUT it signs for itself) | Bedrock Generation (`GetObject`); the browser via a 1-hour presigned URL |
| `painted_images/<jobId>/result.json` | [[Lambda - Bedrock Generation]] (`PutObject`) | Send Result |
| `painted_images/<jobId>/result_vallejo.json` | [[Lambda - Send Result]] (`PutObject`) | The browser via a 1-hour presigned URL |

- **Delivery**: the result Lambda returns presigned GET URLs (`PRESIGNED_URL_TTL_SECONDS = 3600`) for `result_vallejo.json` and `image_0.png` in the WebSocket message. The URLs inherit the signing role's permissions: that role needs `s3:GetObject` on `painted_images/*` or the URLs answer 403.
- **Access**: private; Block Public Access must stay on (presigned URLs work without public access).
- The paint bucket allows browser `GET` from the CloudFront and local development origins.
- S3 Lifecycle expires painted images and results after three days.

### 1.4 Frontend hosting bucket

`FrontendStack` uploads `frontend/dist` and invalidates CloudFront. CloudFront uses Origin Access Control to read the private bucket. See [[CI-CD]] and [[Frontend]].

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

The upload and paint prefixes share the same job ID. `ApiStack` and `PipelineStack` grant each function access to the bucket prefixes it uses. See [[Lambdas]].

## 3. Related Pages

- [[High Level Design]] — architecture
- [[Data Model]] — `imageUrls` references objects in the uploads bucket
- [[Lambdas]] — Lambda index
- [[Lambda - Presigned URL]], [[Lambda ‐ Upload Confirmation]], [[Lambda - Start Job]], [[Lambda - Paint]], [[Lambda - Bedrock Generation]], [[Lambda - Send Result]] — per-Lambda S3 access
- [[Lambda - Periodic Cleanup]] — planned backstop, not built
- [[Home]] — project overview
