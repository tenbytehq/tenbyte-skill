# Vidinfra S3 Multipart Upload

Large video files are uploaded to Vidinfra using S3-compatible multipart upload. You initialize an upload, request a presigned URL for each part, upload the bytes of each part directly to storage with `PUT`, then complete the upload to assemble the final object. Parts can be uploaded in parallel and retried independently, which makes this the recommended path for large or unreliable transfers. If you stop partway, you can abort the upload to release the partial storage.

## Base URL

```
https://api.tenbyte.io/v1/vidinfra
```

All Vidinfra API endpoints are relative to this base URL. Every request must include the `X-API-Key` header.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/libraries/{libraryId}/uploads/s3/multipart` | Initialize a multipart upload |
| GET | `/libraries/{libraryId}/uploads/s3/multipart/{uploadId}/{partNumber}` | Get a presigned URL for a part |
| GET | `/libraries/{libraryId}/uploads/s3/multipart/{uploadId}` | List uploaded parts |
| DELETE | `/libraries/{libraryId}/uploads/s3/multipart/{uploadId}` | Abort the multipart upload |
| POST | `/libraries/{libraryId}/uploads/s3/multipart/{uploadId}/complete` | Complete the multipart upload |

---

## Upload Flow

```
1. POST   /uploads/s3/multipart                       → initialize → { uploadId, key }
2. GET    /uploads/s3/multipart/{uploadId}/{partNumber} → presigned URL for each part
3. PUT    <presigned URL>  (direct to storage)        → upload bytes, capture ETag per part
4. GET    /uploads/s3/multipart/{uploadId}            → (optional) list parts already received
5. POST   /uploads/s3/multipart/{uploadId}/complete   → assemble final object
   (or)
   DELETE /uploads/s3/multipart/{uploadId}            → abort and release partial storage
```

Split the file into parts locally (commonly 5–100 MB each), number them starting at `1`, and upload each part to the presigned URL returned in step 2. The storage backend returns an `ETag` header for each successful part `PUT` — keep these together with their part numbers for the complete step.

---

## Initialize Multipart Upload

```http
POST /libraries/{libraryId}/uploads/s3/multipart
```

Starts a new multipart upload and returns the `uploadId` used in every subsequent step.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `filename` | string | ✅ | Original file name including extension (e.g. `video.mp4`) |
| `type` | string | ✅ | MIME type of the file (e.g. `video/mp4`, `image/jpeg`) |
| `metadata` | object | ✅ | Context associating the file with a library, folder, and source |

### Metadata Object Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library where the file is uploaded |
| `folderId` | string | ✅ | Unique identifier of the folder where the file is stored |
| `source` | string | ✅ | Origin of the upload (e.g. `dashboard`, `api`, `integration`) |
| `tags` | array | ✅ | List of tags to categorize the uploaded file |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/uploads/s3/multipart \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "filename": "keynote.mp4",
    "type": "video/mp4",
    "metadata": {
      "libraryId": "4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f",
      "folderId": "3c2b1a0f-9e8d-4c7b-6a5f-4e3d2c1b0a9f",
      "source": "api",
      "tags": ["keynote", "2026"]
    }
  }'
```

### Response
```json
{
  "uploadId": "a1B2c3D4e5F6g7H8i9J0kLmNoPqRsTuV",
  "key": "uploads/4f0d8c1e/keynote.mp4"
}
```

---

## Get Part Upload URL

```http
GET /libraries/{libraryId}/uploads/s3/multipart/{uploadId}/{partNumber}
```

Returns a presigned URL for uploading a single part. Request one URL per part, then `PUT` the part's bytes directly to that URL.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `uploadId` | string | ✅ | Unique identifier of the multipart upload |
| `partNumber` | string | ✅ | Part number within the multipart upload (starts at `1`) |

### Example — get the URL, then upload the part
```bash
# 1. Get the presigned URL for part 1
curl https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/uploads/s3/multipart/a1B2c3D4e5F6g7H8i9J0kLmNoPqRsTuV/1 \
  -H "X-API-Key: <YOUR_API_KEY>"

# 2. Upload the part bytes directly to the returned URL (capture the ETag)
curl -X PUT "<PRESIGNED_URL>" \
  --upload-file part-1.bin \
  -D -
```

### Response
```json
{
  "url": "https://storage.tenbyte.io/uploads/4f0d8c1e/keynote.mp4?partNumber=1&uploadId=a1B2c3D4e5F6g7H8i9J0kLmNoPqRsTuV&X-Amz-Signature=..."
}
```

---

## List Uploaded Parts

```http
GET /libraries/{libraryId}/uploads/s3/multipart/{uploadId}
```

Lists the parts that have been received so far for a multipart upload. Useful to resume an interrupted upload or to verify all parts and their ETags before completing.

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/uploads/s3/multipart/a1B2c3D4e5F6g7H8i9J0kLmNoPqRsTuV \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "parts": [
    { "PartNumber": 1, "ETag": "\"d41d8cd98f00b204e9800998ecf8427e\"", "Size": 8388608 },
    { "PartNumber": 2, "ETag": "\"098f6bcd4621d373cade4e832627b4f6\"", "Size": 8388608 }
  ]
}
```

---

## Abort Multipart Upload

```http
DELETE /libraries/{libraryId}/uploads/s3/multipart/{uploadId}
```

Cancels the multipart upload and discards any parts already received. **Aborting releases the partial storage** held by the in-progress upload.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/uploads/s3/multipart/a1B2c3D4e5F6g7H8i9J0kLmNoPqRsTuV \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Complete Multipart Upload

```http
POST /libraries/{libraryId}/uploads/s3/multipart/{uploadId}/complete
```

Finalizes the upload by assembling all uploaded parts into the final object. Supply the part numbers and their ETags (as captured from each part `PUT`), in order.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `uploadId` | string | ✅ | Unique identifier of the multipart upload |

### Request Body
Provide the ordered list of parts to assemble. Each entry pairs a part number with the ETag returned when that part was uploaded.

```json
{
  "parts": [
    { "PartNumber": 1, "ETag": "\"d41d8cd98f00b204e9800998ecf8427e\"" },
    { "PartNumber": 2, "ETag": "\"098f6bcd4621d373cade4e832627b4f6\"" }
  ]
}
```

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/uploads/s3/multipart/a1B2c3D4e5F6g7H8i9J0kLmNoPqRsTuV/complete \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "parts": [
      { "PartNumber": 1, "ETag": "\"d41d8cd98f00b204e9800998ecf8427e\"" },
      { "PartNumber": 2, "ETag": "\"098f6bcd4621d373cade4e832627b4f6\"" }
    ]
  }'
```

### Response
```json
{
  "location": "https://storage.tenbyte.io/uploads/4f0d8c1e/keynote.mp4",
  "key": "uploads/4f0d8c1e/keynote.mp4"
}
```

---

## Important Notes

- Part numbers start at `1` and must be consecutive; assemble them in ascending order on complete.
- Upload part bytes with a direct `PUT` to the presigned URL — those requests go to storage, not to the Vidinfra API, and do not carry the `X-API-Key` header.
- Capture the `ETag` response header from each part `PUT`; the complete step requires the part number + ETag pairs.
- Use **List Uploaded Parts** to resume an interrupted upload without re-uploading completed parts.
- **Aborting** (`DELETE`) releases the partial storage held by an unfinished upload — call it if you cancel a transfer.
- Once **complete** succeeds, the assembled video enters the normal transcoding pipeline.
