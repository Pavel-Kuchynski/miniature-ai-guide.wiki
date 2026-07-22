## Create new upload uri
- Path: /upload-urls
- Method: POST
- Content-Type: application/json

- body: 
```json
{
  "fileNames": [
    "photo1.jpg",
    "photo2.png",
    "doc.pdf",
    "archive.zip"
  ],
  "contentTypes": [
    "image/jpeg",
    "image/png",
    "application/pdf",
    "application/zip"
  ]
}
```
- responce
```json
{
    "bucket": "miniature-ai-guide-uploads-dev",
    "folder": "61c52de1-23ea-42a5-9a3c-52ccb20cb9c5",
    "prefix": "uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5",
    "uploadItems": [
        {
            "uploadUrl": "<s3-upload-url>",
            "fileName": "photo1.jpg",
            "contentType": "image/jpeg"
        },
        {
            "uploadUrl": "<s3-upload-url>",
            "fileName": "photo2.png",
            "contentType": "image/png"
        },
        {
            "uploadUrl": "<s3-upload-url>",
            "fileName": "doc.pdf",
            "contentType": "application/pdf"
        },
        {
            "uploadUrl": "<s3-upload-url>",
            "fileName": "archive.zip",
            "contentType": "application/zip"
        }
    ],
    "expiresIn": 900
}
```
---
## Create job status.
This api will update job status and save record in database with status `UPLOADED`

- Path: /jobs
- Method: PUT
- Content-Type: application/json

- body:
```json
{
  "jobId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```
- responce
```json
{
  "jobId": "2df8fd91-70d0-4ed2-b542-406806e9d3f2",
  "jobStatus": "UPLOADED"
}
```
## Start job.
**Descrtiption** This api triger to generate pdf instriction. 
- Path: /jobs/{jobId}/instruction
- Method: POST
- Content-Type: application/json
- empty body
- response:
```json
{
  "jobId": "c3bd3f1c-45c5-43c5-adaf-dcdb55b9da46",
  "jobStatus": "IN_PROGRESS"
}
```

