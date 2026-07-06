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
            "uploadUrl": "https://miniature-ai-guide-uploads-dev.s3.amazonaws.com/uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5/photo1.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIATD277GZJFNCXODYD%2F20260706%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Date=20260706T090815Z&X-Amz-Expires=900&X-Amz-SignedHeaders=content-type%3Bhost&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaDGV1LWNlbnRyYWwtMSJGMEQCIGqKFINFVaURsPBM5UNkfomzSnPy3CMA9iQ6mnAsMdd3AiBhbRHCxnrfESUZLl84d3tQIl9Bt5ouOKn94uLxlqHxxSrmAwhSEAQaDDIxNDQxMjc2ODg1MCIM3i4t%2F9QBd8z%2F2pjVKsMDI3MIvbeG4yhtIUxMfhZs4g25I8OXjh1p%2FJd%2BaE9qzJTbAJBFLz%2B0lTTfil8KSnM%2Fob7mEUBwZAWKzupquqAPI6d77SVJiL9i9O8j34YUp7VPWNiiVyhipP%2B0tTirvTC6T7f%2FtkwQvWa2LqQ8lDyy%2BL1gxDhnDN9MBNg5ENmPZFJhChR72CYTdC%2BEj9ss1ljTGOWpOk1xP7E5jpri24M6%2BKBRW6J71HhKkjcTHKyYTg9zqQm%2FxR%2BIbvWQt%2FHKRwxbULKe0gm3LnO7zaP5UseDnSLhKLDU9b7DcIGnvtH1n6zL56zdks55Hke6%2BT2F9LekbVV5cDcmsc1hz8ksJn%2Fd7jqwU5U9FtL9K9sz8znliO3aW9GERODVt21kSmLC8Aja%2BOUIwrXuMiEX1CnuDX2eivMF0BaxFXAmT%2BOPFrFpHVkfIw7s3bEt%2F2cg2P%2Fv7TulAlbDXk24hZhos2aTbsWAh4T%2FN%2FXy4RcwLcW6sSQ%2BdXceYr4RmI9qJnLgnEdRK242QrUKcaUHivIFLuRwatWHVguJROpd%2BaAftYUqWW6Kb6oXJNnsEK2sTJv1pi7ggGT9bWs8B1n9krbpFOWkaZlMvMYbnTC03q3SBjqiAfYuvV2Z8M%2B5cbQbzE0zY%2BSO9TD2fWMi6AuTNO%2BXWoMSvmfra47TnMqLnENgYbys%2FSveD15T%2BFjPropg%2FfhDpq9ZAFLlXQbsUUp6FJyBOS85Bgl5OV6dB%2Bh6tEBzml%2BCE%2BjCUOOX70QWYdLP3RQH3WbuAEJ2QjhSqBnYx50jch%2FmZxhHx%2F%2BLbF%2FqCWOXENbkO7PQAWxpB0V2MtciWbtKJDsWOQ%3D%3D&X-Amz-Signature=fa95596a860d709f04de4ac19c6fd6ba95925cdcb441f2ee057d7a2e0ee1b2d9",
            "key": "uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5/photo1.jpg",
            "fileName": "photo1.jpg",
            "contentType": "image/jpeg"
        },
        {
            "uploadUrl": "https://miniature-ai-guide-uploads-dev.s3.amazonaws.com/uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5/photo2.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIATD277GZJFNCXODYD%2F20260706%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Date=20260706T090815Z&X-Amz-Expires=900&X-Amz-SignedHeaders=content-type%3Bhost&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaDGV1LWNlbnRyYWwtMSJGMEQCIGqKFINFVaURsPBM5UNkfomzSnPy3CMA9iQ6mnAsMdd3AiBhbRHCxnrfESUZLl84d3tQIl9Bt5ouOKn94uLxlqHxxSrmAwhSEAQaDDIxNDQxMjc2ODg1MCIM3i4t%2F9QBd8z%2F2pjVKsMDI3MIvbeG4yhtIUxMfhZs4g25I8OXjh1p%2FJd%2BaE9qzJTbAJBFLz%2B0lTTfil8KSnM%2Fob7mEUBwZAWKzupquqAPI6d77SVJiL9i9O8j34YUp7VPWNiiVyhipP%2B0tTirvTC6T7f%2FtkwQvWa2LqQ8lDyy%2BL1gxDhnDN9MBNg5ENmPZFJhChR72CYTdC%2BEj9ss1ljTGOWpOk1xP7E5jpri24M6%2BKBRW6J71HhKkjcTHKyYTg9zqQm%2FxR%2BIbvWQt%2FHKRwxbULKe0gm3LnO7zaP5UseDnSLhKLDU9b7DcIGnvtH1n6zL56zdks55Hke6%2BT2F9LekbVV5cDcmsc1hz8ksJn%2Fd7jqwU5U9FtL9K9sz8znliO3aW9GERODVt21kSmLC8Aja%2BOUIwrXuMiEX1CnuDX2eivMF0BaxFXAmT%2BOPFrFpHVkfIw7s3bEt%2F2cg2P%2Fv7TulAlbDXk24hZhos2aTbsWAh4T%2FN%2FXy4RcwLcW6sSQ%2BdXceYr4RmI9qJnLgnEdRK242QrUKcaUHivIFLuRwatWHVguJROpd%2BaAftYUqWW6Kb6oXJNnsEK2sTJv1pi7ggGT9bWs8B1n9krbpFOWkaZlMvMYbnTC03q3SBjqiAfYuvV2Z8M%2B5cbQbzE0zY%2BSO9TD2fWMi6AuTNO%2BXWoMSvmfra47TnMqLnENgYbys%2FSveD15T%2BFjPropg%2FfhDpq9ZAFLlXQbsUUp6FJyBOS85Bgl5OV6dB%2Bh6tEBzml%2BCE%2BjCUOOX70QWYdLP3RQH3WbuAEJ2QjhSqBnYx50jch%2FmZxhHx%2F%2BLbF%2FqCWOXENbkO7PQAWxpB0V2MtciWbtKJDsWOQ%3D%3D&X-Amz-Signature=36126591b16edf6100703ad0d87e5209ced8ec3468a0eed517d8be7b026366e5",
            "key": "uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5/photo2.png",
            "fileName": "photo2.png",
            "contentType": "image/png"
        },
        {
            "uploadUrl": "https://miniature-ai-guide-uploads-dev.s3.amazonaws.com/uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5/doc.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIATD277GZJFNCXODYD%2F20260706%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Date=20260706T090815Z&X-Amz-Expires=900&X-Amz-SignedHeaders=content-type%3Bhost&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaDGV1LWNlbnRyYWwtMSJGMEQCIGqKFINFVaURsPBM5UNkfomzSnPy3CMA9iQ6mnAsMdd3AiBhbRHCxnrfESUZLl84d3tQIl9Bt5ouOKn94uLxlqHxxSrmAwhSEAQaDDIxNDQxMjc2ODg1MCIM3i4t%2F9QBd8z%2F2pjVKsMDI3MIvbeG4yhtIUxMfhZs4g25I8OXjh1p%2FJd%2BaE9qzJTbAJBFLz%2B0lTTfil8KSnM%2Fob7mEUBwZAWKzupquqAPI6d77SVJiL9i9O8j34YUp7VPWNiiVyhipP%2B0tTirvTC6T7f%2FtkwQvWa2LqQ8lDyy%2BL1gxDhnDN9MBNg5ENmPZFJhChR72CYTdC%2BEj9ss1ljTGOWpOk1xP7E5jpri24M6%2BKBRW6J71HhKkjcTHKyYTg9zqQm%2FxR%2BIbvWQt%2FHKRwxbULKe0gm3LnO7zaP5UseDnSLhKLDU9b7DcIGnvtH1n6zL56zdks55Hke6%2BT2F9LekbVV5cDcmsc1hz8ksJn%2Fd7jqwU5U9FtL9K9sz8znliO3aW9GERODVt21kSmLC8Aja%2BOUIwrXuMiEX1CnuDX2eivMF0BaxFXAmT%2BOPFrFpHVkfIw7s3bEt%2F2cg2P%2Fv7TulAlbDXk24hZhos2aTbsWAh4T%2FN%2FXy4RcwLcW6sSQ%2BdXceYr4RmI9qJnLgnEdRK242QrUKcaUHivIFLuRwatWHVguJROpd%2BaAftYUqWW6Kb6oXJNnsEK2sTJv1pi7ggGT9bWs8B1n9krbpFOWkaZlMvMYbnTC03q3SBjqiAfYuvV2Z8M%2B5cbQbzE0zY%2BSO9TD2fWMi6AuTNO%2BXWoMSvmfra47TnMqLnENgYbys%2FSveD15T%2BFjPropg%2FfhDpq9ZAFLlXQbsUUp6FJyBOS85Bgl5OV6dB%2Bh6tEBzml%2BCE%2BjCUOOX70QWYdLP3RQH3WbuAEJ2QjhSqBnYx50jch%2FmZxhHx%2F%2BLbF%2FqCWOXENbkO7PQAWxpB0V2MtciWbtKJDsWOQ%3D%3D&X-Amz-Signature=1f9a61e5a7149ad9156c7718a3c95ba02c637a3e4277d9ecc93df815528c1594",
            "key": "uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5/doc.pdf",
            "fileName": "doc.pdf",
            "contentType": "application/pdf"
        },
        {
            "uploadUrl": "https://miniature-ai-guide-uploads-dev.s3.amazonaws.com/uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5/archive.zip?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIATD277GZJFNCXODYD%2F20260706%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Date=20260706T090815Z&X-Amz-Expires=900&X-Amz-SignedHeaders=content-type%3Bhost&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaDGV1LWNlbnRyYWwtMSJGMEQCIGqKFINFVaURsPBM5UNkfomzSnPy3CMA9iQ6mnAsMdd3AiBhbRHCxnrfESUZLl84d3tQIl9Bt5ouOKn94uLxlqHxxSrmAwhSEAQaDDIxNDQxMjc2ODg1MCIM3i4t%2F9QBd8z%2F2pjVKsMDI3MIvbeG4yhtIUxMfhZs4g25I8OXjh1p%2FJd%2BaE9qzJTbAJBFLz%2B0lTTfil8KSnM%2Fob7mEUBwZAWKzupquqAPI6d77SVJiL9i9O8j34YUp7VPWNiiVyhipP%2B0tTirvTC6T7f%2FtkwQvWa2LqQ8lDyy%2BL1gxDhnDN9MBNg5ENmPZFJhChR72CYTdC%2BEj9ss1ljTGOWpOk1xP7E5jpri24M6%2BKBRW6J71HhKkjcTHKyYTg9zqQm%2FxR%2BIbvWQt%2FHKRwxbULKe0gm3LnO7zaP5UseDnSLhKLDU9b7DcIGnvtH1n6zL56zdks55Hke6%2BT2F9LekbVV5cDcmsc1hz8ksJn%2Fd7jqwU5U9FtL9K9sz8znliO3aW9GERODVt21kSmLC8Aja%2BOUIwrXuMiEX1CnuDX2eivMF0BaxFXAmT%2BOPFrFpHVkfIw7s3bEt%2F2cg2P%2Fv7TulAlbDXk24hZhos2aTbsWAh4T%2FN%2FXy4RcwLcW6sSQ%2BdXceYr4RmI9qJnLgnEdRK242QrUKcaUHivIFLuRwatWHVguJROpd%2BaAftYUqWW6Kb6oXJNnsEK2sTJv1pi7ggGT9bWs8B1n9krbpFOWkaZlMvMYbnTC03q3SBjqiAfYuvV2Z8M%2B5cbQbzE0zY%2BSO9TD2fWMi6AuTNO%2BXWoMSvmfra47TnMqLnENgYbys%2FSveD15T%2BFjPropg%2FfhDpq9ZAFLlXQbsUUp6FJyBOS85Bgl5OV6dB%2Bh6tEBzml%2BCE%2BjCUOOX70QWYdLP3RQH3WbuAEJ2QjhSqBnYx50jch%2FmZxhHx%2F%2BLbF%2FqCWOXENbkO7PQAWxpB0V2MtciWbtKJDsWOQ%3D%3D&X-Amz-Signature=87f8cb88f27a92548877600cdb26a6a09dad1ba722ac2d448937a19af97b4b99",
            "key": "uploads/61c52de1-23ea-42a5-9a3c-52ccb20cb9c5/archive.zip",
            "fileName": "archive.zip",
            "contentType": "application/zip"
        }
    ],
    "expiresIn": 900
}
```
---
