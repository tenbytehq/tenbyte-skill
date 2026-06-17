# Vidinfra Thumbnails

Thumbnails are preview images shown for a video in listings and as the player poster frame. Vidinfra auto-generates thumbnails during transcoding, but you can also upload your own custom images and choose which one is displayed by default. Thumbnails belong to a video, which in turn belongs to a library.

## Base URL

```
https://api.tenbyte.io/v1/vidinfra
```

All Vidinfra API endpoints are relative to this base URL. Every request must include the `X-API-Key` header.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/libraries/{libraryId}/videos/{videoId}/thumbnails` | Upload a custom thumbnail |
| PATCH | `/libraries/{libraryId}/videos/{videoId}/thumbnails/set` | Set the default (preview) thumbnail |
| DELETE | `/libraries/{libraryId}/videos/{videoId}/thumbnails/{fileName}` | Delete a thumbnail by file name |

---

## Upload Thumbnail

```http
POST /libraries/{libraryId}/videos/{videoId}/thumbnails
```

Uploads a custom thumbnail image for a video. This is a `multipart/form-data` request — the image is sent as the `file` form field.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `videoId` | string | ✅ | Unique identifier of the targeted video resource |

### Form Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `file` | file (binary) | ✅ | The thumbnail file to upload. Allowed formats: `.jpg`, `.jpeg`, `.png`, `.gif` |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/thumbnails \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -F "file=@/path/to/poster.png"
```

### Response
```json
{
  "message": "Thumbnail uploaded successfully",
  "success": true
}
```

---

## Set Default Thumbnail

```http
PATCH /libraries/{libraryId}/videos/{videoId}/thumbnails/set
```

Selects which thumbnail is shown as the default video player preview. Pass the URL of an existing thumbnail (auto-generated or uploaded).

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `thumbnail_url` | string | ✅ | URL of the thumbnail to set as the default preview image |

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/thumbnails/set \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "thumbnail_url": "https://cdn.tenbyte.io/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/thumbnails/poster.png"
  }'
```

### Response
```json
{
  "message": "Default thumbnail updated successfully",
  "success": true
}
```

---

## Delete Thumbnail

```http
DELETE /libraries/{libraryId}/videos/{videoId}/thumbnails/{fileName}
```

Removes a thumbnail from a video by its file name.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `videoId` | string | ✅ | Unique identifier of the targeted video resource |
| `fileName` | string | ✅ | File name of the thumbnail to delete (e.g. `poster.png`) |

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/thumbnails/poster.png \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "message": "Thumbnail deleted successfully",
  "success": true
}
```

---

## Important Notes

- Upload is a `multipart/form-data` request — use `-F "file=@..."` in curl, not a JSON body.
- Allowed image formats are `.jpg`, `.jpeg`, `.png`, and `.gif`.
- `set` takes a full `thumbnail_url`, not a file name — use the URL of a thumbnail that already exists on the video.
- Delete is keyed by `fileName` (the thumbnail's file name), not by a UUID.
- Deleting the current default thumbnail will revert the preview to an auto-generated frame.
