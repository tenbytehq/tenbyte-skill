# Vidinfra Subtitles

Subtitles (closed captions) are uploaded per video and displayed in the player as selectable tracks. Each subtitle has a display title and a language code, and is backed by an uploaded `.srt` or `.vtt` file. Subtitles belong to a video, which in turn belongs to a library.

## Base URL

```
https://api.tenbyte.io/v1/vidinfra
```

All Vidinfra API endpoints are relative to this base URL. Every request must include the `X-API-Key` header.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/libraries/{libraryId}/videos/{videoId}/subtitles` | Upload a subtitle file for a video |
| GET | `/libraries/{libraryId}/videos/{videoId}/subtitles` | List subtitles for a video |
| GET | `/libraries/{libraryId}/videos/{videoId}/subtitles/{subtitleId}` | Get a single subtitle |
| PUT | `/libraries/{libraryId}/videos/{videoId}/subtitles/{subtitleId}` | Update a subtitle |
| DELETE | `/libraries/{libraryId}/videos/{videoId}/subtitles/{subtitleId}` | Delete a subtitle |

---

## Create Subtitle

```http
POST /libraries/{libraryId}/videos/{videoId}/subtitles
```

Uploads a new subtitle file for a video. This is a `multipart/form-data` request — the subtitle file is sent as a form field alongside the title and language.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `videoId` | string | ✅ | Unique identifier of the targeted video resource |

### Form Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `title` | string | ✅ | The display name of the subtitle track (e.g. `English`) |
| `language` | string | ✅ | Language code of the subtitle (e.g. `en`, `es`, `fr`) |
| `file` | file (binary) | ✅ | The subtitle file to upload, usually `.srt` or `.vtt` |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/subtitles \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -F "title=English" \
  -F "language=en" \
  -F "file=@/path/to/english.srt"
```

### Response
```json
{
  "id": "2b1c3d4e-5f6a-4b7c-8d9e-0a1b2c3d4e5f",
  "video_id": "9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
  "title": "English",
  "language": "en",
  "path": "subtitles/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/en.vtt",
  "created_at": "2026-06-14T08:12:00Z",
  "updated_at": "2026-06-14T08:12:00Z",
  "deleted_at": null
}
```

---

## List Subtitles

```http
GET /libraries/{libraryId}/videos/{videoId}/subtitles
```

Returns the subtitle tracks attached to a video.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `page` | string | Page number |
| `limit` | string | Items per page |
| `filter[name][eq]` | string | Filter by name |
| `filter[distribution_id][eq]` | string | Filter by distribution ID |
| `filter[status]` | string | Filter by status |
| `sort` | string | Sort field, prefix `-` for descending |

### Example
```bash
curl "https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/subtitles" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "data": [
    {
      "id": "2b1c3d4e-5f6a-4b7c-8d9e-0a1b2c3d4e5f",
      "video_id": "9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
      "title": "English",
      "language": "en",
      "path": "subtitles/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/en.vtt",
      "created_at": "2026-06-14T08:12:00Z",
      "updated_at": "2026-06-14T08:12:00Z"
    }
  ]
}
```

---

## Get Subtitle

```http
GET /libraries/{libraryId}/videos/{videoId}/subtitles/{subtitleId}
```

Returns a single subtitle track by ID.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `videoId` | string | ✅ | Unique identifier of the targeted video resource |
| `subtitleId` | string | ✅ | Unique identifier of the subtitle |

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/subtitles/2b1c3d4e-5f6a-4b7c-8d9e-0a1b2c3d4e5f \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Update Subtitle

```http
PUT /libraries/{libraryId}/videos/{videoId}/subtitles/{subtitleId}
```

Updates a subtitle's title, language, or replaces its file. This is a `multipart/form-data` request. All fields are optional — send only what you want to change.

### Form Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `title` | string | ❌ | The display name of the subtitle track |
| `language` | string | ❌ | Language code of the subtitle (e.g. `en`, `es`, `fr`) |
| `file` | file (binary) | ❌ | Replacement subtitle file (`.srt` or `.vtt`) |

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/subtitles/2b1c3d4e-5f6a-4b7c-8d9e-0a1b2c3d4e5f \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -F "title=English (US)" \
  -F "language=en"
```

### Response
```json
{
  "id": "2b1c3d4e-5f6a-4b7c-8d9e-0a1b2c3d4e5f",
  "video_id": "9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
  "title": "English (US)",
  "language": "en",
  "path": "subtitles/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/en.vtt",
  "created_at": "2026-06-14T08:12:00Z",
  "updated_at": "2026-06-14T09:30:00Z",
  "deleted_at": null
}
```

---

## Delete Subtitle

```http
DELETE /libraries/{libraryId}/videos/{videoId}/subtitles/{subtitleId}
```

Permanently removes a subtitle track from a video.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/subtitles/2b1c3d4e-5f6a-4b7c-8d9e-0a1b2c3d4e5f \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "message": "Subtitle deleted successfully",
  "success": true
}
```

---

## Important Notes

- Create and Update are `multipart/form-data` requests — use `-F` (form fields) in curl, not a JSON body.
- `title`, `language`, and `file` are all required when uploading a new subtitle (POST); on update (PUT) all fields are optional.
- Supported subtitle file formats are `.srt` and `.vtt`.
- Use a standard language code (e.g. `en`, `es`, `fr`) so the player can label the track correctly.
- Deleting a subtitle is irreversible.
