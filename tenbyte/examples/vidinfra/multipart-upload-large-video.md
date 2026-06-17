# Upload a Large Video with S3 Multipart Upload

For large local files, upload directly to Vidinfra storage using an S3-style multipart flow: initialize the upload, request a pre-signed URL for each part, `PUT` the parts to S3, then complete the upload. This walkthrough also shows how to abort cleanly when something goes wrong.

## Prerequisites

- A Tenbyte API key with Vidinfra access.
- An existing library `id` (see [create-library-and-upload-video.md](create-library-and-upload-video.md)).
- A large local video file, split into parts of at least 5 MB each (S3's minimum part size, except the final part).

All requests use the base URL `https://api.tenbyte.io/v1/vidinfra` and the `X-API-Key` header.

---

## Step 1 — Initialize the multipart upload

Tell Vidinfra the filename and MIME type, and which library/folder the file belongs to. The `metadata` object requires `libraryId`, `folderId`, `source`, and `tags`.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/uploads/s3/multipart \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "filename": "keynote-4k.mp4",
    "type": "video/mp4",
    "metadata": {
      "libraryId": "ab0507fa-3020-4cfa-8f6a-a5864e65f06c",
      "folderId": "9bd1d640-fe39-4194-9f17-df9c6ee0683f",
      "source": "api",
      "tags": ["keynote", "4k"]
    }
  }'
```

The response returns an `uploadId` and the object `key` that identify this upload for the remaining steps.

```json
{
  "success": true,
  "data": {
    "uploadId": "a7f590b4-3fd7-42a4-82bb-a7cfa6aa9d04",
    "key": "ab0507fa/keynote-4k.mp4"
  }
}
```

---

## Step 2 — Get a pre-signed URL for each part

Split your file into parts numbered `1, 2, 3, …`. For each part, request a pre-signed `PUT` URL. The `partNumber` is the final path segment.

```bash
curl "https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/uploads/s3/multipart/a7f590b4-3fd7-42a4-82bb-a7cfa6aa9d04/1" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

The response contains the pre-signed S3 URL for that part:

```json
{
  "success": true,
  "data": {
    "url": "https://s3.amazonaws.com/vidinfra/ab0507fa/keynote-4k.mp4?partNumber=1&uploadId=...&X-Amz-Signature=..."
  }
}
```

---

## Step 3 — Upload each part directly to S3

`PUT` the raw bytes of the part to the pre-signed URL. This request goes to S3, **not** to the Tenbyte API, so no `X-API-Key` header is needed. Capture the `ETag` returned in the response headers — you need it to complete the upload.

```bash
curl -X PUT \
  --upload-file part-1.bin \
  -D - \
  "https://s3.amazonaws.com/vidinfra/ab0507fa/keynote-4k.mp4?partNumber=1&uploadId=...&X-Amz-Signature=..."
```

Look for a header like `ETag: "d41d8cd98f00b204e9800998ecf8427e"` in the response. Repeat Steps 2–3 for every part, building a list of `{ partNumber, etag }` pairs.

> You can verify which parts S3 has received with `GET /libraries/{libraryId}/uploads/s3/multipart/{uploadId}` (List Uploaded Parts).

---

## Step 4 — Complete the upload

Once all parts are uploaded, finalize the upload so Vidinfra merges the parts into a single object and begins processing.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/uploads/s3/multipart/a7f590b4-3fd7-42a4-82bb-a7cfa6aa9d04/complete \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "parts": [
      { "PartNumber": 1, "ETag": "d41d8cd98f00b204e9800998ecf8427e" },
      { "PartNumber": 2, "ETag": "098f6bcd4621d373cade4e832627b4f6" }
    ]
  }'
```

After completion the file is processed like any other video in the library, and its playback URLs become available via `GET /libraries/{libraryId}/videos/{videoId}`.

---

## Step 5 — Abort on failure

If an upload fails midway or you want to cancel, abort it to release the staged parts and avoid orphaned storage.

```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/uploads/s3/multipart/a7f590b4-3fd7-42a4-82bb-a7cfa6aa9d04 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Notes

- Minimum part size is 5 MB for every part except the last; 8–16 MB parts are a good default for large files.
- Part numbers must be sequential and unique; the `complete` call must list every uploaded part with its matching `ETag`.
- Pre-signed part URLs are short-lived — request them just before uploading each part.
- The `complete` request body is not enumerated in the OpenAPI spec; the standard S3 multipart shape shown here (a `parts` array of `PartNumber`/`ETag`) is the expected payload. Confirm exact casing against the live API if a request is rejected.
