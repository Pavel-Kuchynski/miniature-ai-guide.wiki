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

