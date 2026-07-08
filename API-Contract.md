## Create new upload uri
- Name: /upload-urls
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
---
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
