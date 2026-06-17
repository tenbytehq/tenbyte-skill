# Vidinfra Chapters

Chapters divide a video into named, time-bounded segments that appear on the player timeline, letting viewers jump directly to a section. Each chapter has a title and a start/end time (in seconds), with an optional ordering index. Chapters are managed as a single set per video via an upsert operation.

## Base URL

```
https://api.tenbyte.io/v1/vidinfra
```

All Vidinfra API endpoints are relative to this base URL. Every request must include the `X-API-Key` header.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| PUT | `/libraries/{libraryId}/videos/{videoId}/chapters` | Upsert (create or replace) the chapter list for a video |
| GET | `/libraries/{libraryId}/videos/{videoId}/chapters` | List the chapters for a video |

---

## Upsert Chapters

```http
PUT /libraries/{libraryId}/videos/{videoId}/chapters
```

Creates or replaces the full set of chapters for a video. Send the complete chapter list — this is an upsert of the entire collection, not an append.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `videoId` | string | ✅ | Unique identifier of the targeted video resource |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `chapters` | array | ✅ | List of chapters to create or update within the video |

### Chapter Object Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `title` | string | ✅ | The title or label of the chapter, displayed on the player timeline |
| `start_time` | integer | ✅ | The starting time of the chapter in seconds |
| `end_time` | integer | ✅ | The ending time of the chapter in seconds |
| `order_index` | integer | ❌ | Optional ordering position of the chapter in the list |

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/chapters \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "chapters": [
      { "title": "Introduction", "start_time": 0, "end_time": 45, "order_index": 0 },
      { "title": "Getting Started", "start_time": 45, "end_time": 180, "order_index": 1 },
      { "title": "Deep Dive", "start_time": 180, "end_time": 420, "order_index": 2 }
    ]
  }'
```

### Response
```json
{
  "data": [
    {
      "id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
      "video_id": "9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
      "title": "Introduction",
      "start_time": 0,
      "end_time": 45,
      "order_index": 0
    },
    {
      "id": "2b3c4d5e-6f7a-4b8c-9d0e-1f2a3b4c5d6e",
      "video_id": "9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
      "title": "Getting Started",
      "start_time": 45,
      "end_time": 180,
      "order_index": 1
    }
  ],
  "message": "Chapters updated successfully",
  "success": true
}
```

---

## List Chapters

```http
GET /libraries/{libraryId}/videos/{videoId}/chapters
```

Returns the chapters currently defined for a video.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `videoId` | string | ✅ | Unique identifier of the targeted video resource |

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/videos/9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d/chapters \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "data": [
    {
      "id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
      "video_id": "9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
      "title": "Introduction",
      "start_time": 0,
      "end_time": 45,
      "order_index": 0
    }
  ],
  "message": "Chapters retrieved successfully",
  "success": true
}
```

---

## Important Notes

- `PUT` is an upsert of the entire chapter set — always send the full list. Chapters omitted from the request are removed.
- `start_time` and `end_time` are expressed in whole seconds (integers).
- `order_index` is optional; when omitted, chapters are ordered by their start time.
- Chapters render on the player timeline, so keep titles short and ranges non-overlapping for the best viewer experience.
