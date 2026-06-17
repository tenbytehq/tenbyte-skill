# Vidinfra Videos

A video is a single media asset inside a library. Videos are created from a source `url`, transcoded into the formats and resolutions defined by the library's transcoding profile, and delivered with generated assets (HLS/DASH manifests, thumbnails, sprites, embed URLs). All video endpoints are scoped to a single library.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/libraries/{libraryId}/videos` | List videos |
| POST | `/libraries/{libraryId}/videos` | Create a video |
| GET | `/libraries/{libraryId}/videos/{videoId}` | Get video details |
| PATCH | `/libraries/{libraryId}/videos/{videoId}` | Update a video |
| DELETE | `/libraries/{libraryId}/videos/{videoId}` | Delete a video |
| GET | `/libraries/{libraryId}/videos/custom/{customFiled}/{customId}` | Get a video by a custom field |
| GET | `/libraries/{libraryId}/videos/search` | Search videos |
| PATCH | `/libraries/{libraryId}/videos/bulk-move` | Move multiple videos to a folder |
| POST | `/libraries/{libraryId}/videos/pull` | Pull a video from a remote URL |
| GET | `/libraries/{libraryId}/videos/{videoId}/timelines` | Get video timeline markers |

---

## List Videos

```http
GET /libraries/{libraryId}/videos
```

Returns videos in the library. Filter by folder with the `folder_id` query parameter.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `limit` | integer | Maximum number of videos to return |
| `folder_id` | string | List videos in this folder only |

### Example
```bash
curl "https://api.tenbyte.io/v1/vidinfra/libraries/15365862-ee75-420f-aab4-6b4ce3fb790a/videos?folder_id=9bd1d640-fe39-4194-9f17-df9c6ee0683f" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Create Video

```http
POST /libraries/{libraryId}/videos
```

Creates a video from a source URL. Only `url` is required; transcoding starts automatically based on the library's default transcoding profile.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✅ | Source URL of the uploaded or external video file |
| `name` | string | ❌ | Title or display name of the video |
| `description` | string | ❌ | Short summary or context about the video |
| `metadata` | object[] | ❌ | Array of `{ "key", "value" }` custom attributes |
| `tags` | string[] | ❌ | Tags for categorizing the video |
| `folder_id` | string | ❌ | Folder to create the video in. Use null for library root. |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/314221a1-3cbf-4d3c-846e-f6c22bc43064/videos \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Launch Keynote",
    "description": "Recording of the product launch keynote.",
    "url": "https://uploads.example.com/keynote.mp4",
    "tags": ["keynote", "launch"],
    "metadata": [
      { "key": "presenter", "value": "Jane Doe" }
    ],
    "folder_id": "9bd1d640-fe39-4194-9f17-df9c6ee0683f"
  }'
```

### Response
```json
{
  "success": true,
  "message": "Video Created Successfully",
  "data": {
    "id": "505362a2-7f3e-4bb3-b646-6571c079f635",
    "name": "Launch Keynote",
    "assets": {
      "thumbnails": {
        "preview_url": "https://cdn.vidinfra.com/505362a2-7f3e-4bb3-b646-6571c079f635/preview.webp",
        "sprite_vtt_url": "https://cdn.vidinfra.com/505362a2-7f3e-4bb3-b646-6571c079f635/sprite.vtt",
        "default_url": "https://cdn.vidinfra.com/505362a2-7f3e-4bb3-b646-6571c079f635/thumbnail.jpg"
      },
      "playback": {
        "direct_play_url": "/stream/314221a1-3cbf-4d3c-846e-f6c22bc43064/default/505362a2-7f3e-4bb3-b646-6571c079f635",
        "hls_url": "https://cdn.vidinfra.com/505362a2-7f3e-4bb3-b646-6571c079f635/playlist.m3u8",
        "dash_url": "https://cdn.vidinfra.com/505362a2-7f3e-4bb3-b646-6571c079f635/playlist.mpd"
      }
    },
    "created_at": "2025-11-10T14:44:36.377486+06:00",
    "updated_at": "2025-11-10T14:44:36.377486+06:00"
  }
}
```

---

## Get Video Details

```http
GET /libraries/{libraryId}/videos/{videoId}
```

Returns full details for a video including media properties, generated assets, metadata, and tags.

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/15365862-ee75-420f-aab4-6b4ce3fb790a/videos/efdc380d-3552-4a19-a590-fd16b0e7875b \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "Video Fetched Successfully",
  "data": {
    "id": "efdc380d-3552-4a19-a590-fd16b0e7875b",
    "name": "Test video",
    "description": "this is my description",
    "status": "created",
    "library_id": "15365862-ee75-420f-aab4-6b4ce3fb790a",
    "organization_id": "a7f590b4-3fd7-42a4-82bb-a7cfa6aa9d04",
    "folder_id": "9bd1d640-fe39-4194-9f17-df9c6ee0683f",
    "metadata": { "details": "this is my meta details", "note": "this is my meta data" },
    "tags": ["Marketing"],
    "media": {
      "duration_seconds": 120,
      "format": "mp4",
      "codec": "h264",
      "resolutions": ["720p", "1080p"],
      "size_bytes": 10485760,
      "raw_size_bytes": 158008374
    },
    "assets": {
      "thumbnails": {
        "preview_url": "https://cdn.videosaas.io/1c299f17/preview.webp",
        "default_url": "https://cdn.videosaas.io/1c299f17/thumbnail.jpg"
      },
      "playback": {
        "hls_url": "https://cdn.videosaas.io/1c299f17/playlist.m3u8",
        "dash_url": "https://cdn.videosaas.io/1c299f17/playlist.mpd",
        "embed_url": "https://player.videosaas.io/embed/b6464f0a-058d-4974-9c6e-e4d7e957c47f"
      }
    }
  }
}
```

---

## Update Video

```http
PATCH /libraries/{libraryId}/videos/{videoId}
```

Updates editable fields on a video. All fields are optional; only the supplied fields are changed.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ❌ | Title or display name of the video |
| `description` | string | ❌ | Short summary or context about the video |
| `url` | string | ❌ | Source URL of the video file |
| `metadata` | object[] | ❌ | Array of `{ "key", "value" }` custom attributes |
| `folder_id` | string | ❌ | Folder to move the video to. Use null for library root. |
| `tags` | string[] | ❌ | Tags for categorizing the video |

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/15365862-ee75-420f-aab4-6b4ce3fb790a/videos/efdc380d-3552-4a19-a590-fd16b0e7875b \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Updated title", "tags": ["Marketing", "Launch"] }'
```

---

## Delete Video

```http
DELETE /libraries/{libraryId}/videos/{videoId}
```

Permanently deletes a video and its generated assets.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/15365862-ee75-420f-aab4-6b4ce3fb790a/videos/efdc380d-3552-4a19-a590-fd16b0e7875b \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Get Video By Custom Field

```http
GET /libraries/{libraryId}/videos/custom/{customFiled}/{customId}
```

Retrieves a video by a custom field name and value rather than the Vidinfra video ID. Useful for looking up a video by an external identifier you stored.

### Path Parameters
| Parameter | Type | Description |
|---|---|---|
| `customFiled` | string | The custom field name used to match the video |
| `customId` | string | The custom field value (UUID) to look up |

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/15365862-ee75-420f-aab4-6b4ce3fb790a/videos/custom/external_id/b6464f0a-058d-4974-9c6e-e4d7e957c47f \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Search Videos

```http
GET /libraries/{libraryId}/videos/search
```

Searches videos in the library by a query string.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `q` | string | Search query (matches name, description, and tags) |

### Example
```bash
curl "https://api.tenbyte.io/v1/vidinfra/libraries/15365862-ee75-420f-aab4-6b4ce3fb790a/videos/search?q=keynote" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Bulk Move Videos

```http
PATCH /libraries/{libraryId}/videos/bulk-move
```

Moves several videos into the same folder in one request. Both fields are required.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `new_folder_id` | string | ✅ | ID of the folder to move the videos into |
| `video_ids` | string[] | ✅ | IDs of the videos to move |

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/15365862-ee75-420f-aab4-6b4ce3fb790a/videos/bulk-move \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "new_folder_id": "9bd1d640-fe39-4194-9f17-df9c6ee0683f",
    "video_ids": [
      "efdc380d-3552-4a19-a590-fd16b0e7875b",
      "505362a2-7f3e-4bb3-b646-6571c079f635"
    ]
  }'
```

---

## Pull Video

```http
POST /libraries/{libraryId}/videos/pull
```

Ingests a video by pulling it from a remote source URL. Same body as creating a video; only `url` is required. Tenbyte fetches the file asynchronously and begins transcoding.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✅ | Source URL to pull the video from |
| `name` | string | ❌ | Title or display name of the video |
| `description` | string | ❌ | Short summary or context about the video |
| `metadata` | object[] | ❌ | Array of `{ "key", "value" }` custom attributes |
| `tags` | string[] | ❌ | Tags for categorizing the video |
| `folder_id` | string | ❌ | Folder to create the video in. Use null for library root. |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/314221a1-3cbf-4d3c-846e-f6c22bc43064/videos/pull \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Remote Promo",
    "url": "https://example.com/source/promo.mp4",
    "tags": ["promo"]
  }'
```

### Response
```json
{
  "success": true,
  "message": "Video Pulled Successfully",
  "data": {
    "id": "44802b1a-cadf-40d0-92a8-24de96382402",
    "assets": {
      "thumbnails": {
        "preview_url": "https://example.com/44802b1a-cadf-40d0-92a8-24de96382402/preview.webp",
        "default_url": "https://example.com/44802b1a-cadf-40d0-92a8-24de96382402/thumbnail.jpg"
      },
      "playback": {
        "hls_url": "https://example.com/44802b1a-cadf-40d0-92a8-24de96382402/playlist.m3u8",
        "dash_url": "https://example.com/44802b1a-cadf-40d0-92a8-24de96382402/playlist.mpd"
      }
    },
    "created_at": "2025-11-09T11:38:37.855064+06:00",
    "updated_at": "2025-11-10T14:51:04.93815986+06:00"
  }
}
```

---

## Get Video Timelines

```http
GET /libraries/{libraryId}/videos/{videoId}/timelines
```

Returns timeline markers (events) for the video, each with a timestamp, title, and description.

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/15365862-ee75-420f-aab4-6b4ce3fb790a/videos/efdc380d-3552-4a19-a590-fd16b0e7875b/timelines \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "Video Timelines Fetched Successfully",
  "data": [
    {
      "id": "f1a2b3c4-d5e6-47a8-99b0-001122334455",
      "video_id": "efdc380d-3552-4a19-a590-fd16b0e7875b",
      "event": "chapter",
      "title": "Introduction",
      "description": "Opening remarks",
      "timestamp": "00:00:10"
    }
  ]
}
```

---

## Important Notes

- `url` is the only required field when creating or pulling a video. Transcoding begins automatically using the library's default transcoding profile.
- A newly created video starts in the `created` status and progresses as transcoding completes; playback and thumbnail assets are populated on the video record.
- Use `PATCH` (not `PUT`) to update a video — only the fields you send are changed.
- `bulk-move` requires both `new_folder_id` and `video_ids`; set the folder to library root by moving via a null/root folder where supported.
- The custom-field lookup path is `videos/custom/{customFiled}/{customId}` (note the field name spelling in the route).
