# Vidinfra Transcoding Profiles

A transcoding profile defines how source videos are encoded within a library: output formats, resolutions, video codecs, per-title encoding, image overlays (watermarks), thumbnail generation, auto-generated subtitles, and DRM. One profile per library can be marked as the default, which is applied to newly created videos.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/libraries/{libraryId}/transcoding/profiles` | List transcoding profiles |
| POST | `/libraries/{libraryId}/transcoding/profiles` | Create a transcoding profile |
| GET | `/libraries/{libraryId}/transcoding/profiles/{profileId}` | Get transcoding profile details |
| PUT | `/libraries/{libraryId}/transcoding/profiles/{profileId}` | Update a transcoding profile |
| DELETE | `/libraries/{libraryId}/transcoding/profiles/{profileId}` | Delete a transcoding profile |
| PATCH | `/libraries/{libraryId}/transcoding/profiles/{profileId}/default` | Mark profile as the library default |

---

## List Transcoding Profiles

```http
GET /libraries/{libraryId}/transcoding/profiles
```

Returns all transcoding profiles in the library.

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/transcoding/profiles \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Create Transcoding Profile

```http
POST /libraries/{libraryId}/transcoding/profiles
```

Creates a transcoding profile. `name` and the `transcoding` object are required. Within `transcoding`, the `format`, `resolutions`, `video_codec`, and `image_overlay` fields are required.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Name used to identify the profile within the library |
| `transcoding` | object | ✅ | Transcoding configuration (see below) |
| `description` | string | ❌ | Short summary describing the profile |

### `transcoding` Object
| Field | Type | Required | Description |
|---|---|---|---|
| `format` | string[] | ✅ | Output container formats (e.g. `hls`, `dash`, `abr`) |
| `resolutions` | string[] | ✅ | Resolutions to produce (e.g. `720p`, `1080p`, `2160p`) |
| `video_codec` | string[] | ✅ | Video codecs to use (e.g. `h264`) |
| `image_overlay` | object | ✅ | Watermark / overlay configuration |
| `per_title_encoding` | boolean | ❌ | Enable per-title encoding optimization (default: true) |
| `thumbnail` | object | ❌ | Thumbnail generation settings |
| `generate_subtitles` | object | ❌ | Auto-generated subtitle settings |
| `drm` | object | ❌ | DRM configuration (Widevine, FairPlay) |
| `basic_drm` | boolean | ❌ | Enable simplified DRM protection |
| `mp4_access` | boolean | ❌ | Allow direct download / playback of MP4 files |
| `keep_original` | boolean | ❌ | Keep the original source file after transcoding |

### `transcoding.image_overlay` Object
| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✅ | URL of the overlay image (watermark or logo) |
| `position` | string | ✅ | Overlay position (e.g. `bottom-right`) |
| `opacity` | number | ❌ | Transparency level (0–1) |
| `size` | object | ❌ | `{ "width", "height" }` in pixels |
| `margin` | object | ❌ | `{ "x", "y" }` offset for the overlay |

### `transcoding.thumbnail` Object
| Field | Type | Required | Description |
|---|---|---|---|
| `mode` | string | ✅ | Thumbnail generation mode (e.g. `auto`) |
| `format` | string | ✅ | Output format (e.g. `jpg`, `webp`) |
| `count` | integer | ✅ | Number of thumbnails to generate |
| `spritesheet` | boolean | ✅ | Whether to generate a sprite sheet |

### `transcoding.generate_subtitles` Object
| Field | Type | Required | Description |
|---|---|---|---|
| `audio_language` | string | ✅ | Source audio language (e.g. `en`) |
| `subtitle_languages` | string[] | ✅ | Target subtitle languages (e.g. `["es", "fr"]`) |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/transcoding/profiles \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Vidinfra Ultra Secure Profile",
    "description": "4K adaptive bitrate profile with watermark and subtitles.",
    "transcoding": {
      "format": ["abr"],
      "resolutions": ["360p", "480p", "720p", "1080p", "2160p"],
      "video_codec": ["h264"],
      "per_title_encoding": true,
      "image_overlay": {
        "url": "https://cdn.vidinfra.com/watermark.png",
        "position": "bottom-right",
        "opacity": 0.8,
        "size": { "width": 120, "height": 40 },
        "margin": { "x": 10, "y": 10 }
      },
      "thumbnail": { "mode": "auto", "format": "jpg", "count": 6, "spritesheet": true },
      "generate_subtitles": { "audio_language": "en", "subtitle_languages": ["es", "fr"] }
    }
  }'
```

### Response
```json
{
  "success": true,
  "message": "Transcoding Profile Created Successfully",
  "data": {
    "id": "c0b6e2a4-1d11-4f3e-9c77-7a2b9e0d4f55",
    "name": "Vidinfra Ultra Secure Profile",
    "description": "4K adaptive bitrate profile with watermark and subtitles.",
    "transcoding": {
      "format": ["abr"],
      "resolutions": ["360p", "480p", "720p", "1080p", "2160p"],
      "video_codec": ["h264"],
      "thumbnail": { "mode": "auto", "format": "jpg", "count": 6, "spritesheet": true },
      "generate_subtitles": { "audio_language": "en", "subtitle_languages": ["es", "fr"] },
      "image_overlay": {
        "url": "https://cdn.vidinfra.com/watermark.png",
        "position": "bottom-right",
        "opacity": 0.8
      }
    },
    "created_by": "2fa3fe27-ffcd-470b-becf-83f6f22a93ab",
    "updated_by": null,
    "created_at": "2025-10-16T10:20:10.613203744+06:00",
    "updated_at": "2025-10-16T10:20:10.613203744+06:00"
  }
}
```

---

## Get Transcoding Profile

```http
GET /libraries/{libraryId}/transcoding/profiles/{profileId}
```

Returns full details for a single transcoding profile.

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/transcoding/profiles/c0b6e2a4-1d11-4f3e-9c77-7a2b9e0d4f55 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Update Transcoding Profile

```http
PUT /libraries/{libraryId}/transcoding/profiles/{profileId}
```

Updates a transcoding profile. Send the same structure as create, including the full `transcoding` object.

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/transcoding/profiles/c0b6e2a4-1d11-4f3e-9c77-7a2b9e0d4f55 \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Vidinfra Standard Profile",
    "transcoding": {
      "format": ["hls"],
      "resolutions": ["720p", "1080p"],
      "video_codec": ["h264"],
      "image_overlay": {
        "url": "https://cdn.vidinfra.com/watermark.png",
        "position": "top-right"
      }
    }
  }'
```

---

## Delete Transcoding Profile

```http
DELETE /libraries/{libraryId}/transcoding/profiles/{profileId}
```

Deletes a transcoding profile.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/transcoding/profiles/c0b6e2a4-1d11-4f3e-9c77-7a2b9e0d4f55 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Mark Profile as Default

```http
PATCH /libraries/{libraryId}/transcoding/profiles/{profileId}/default
```

Marks the profile as the library's default. The default profile is applied to videos created without an explicit profile.

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/transcoding/profiles/c0b6e2a4-1d11-4f3e-9c77-7a2b9e0d4f55/default \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Important Notes

- `name` and `transcoding` are required to create a profile; inside `transcoding`, the `format`, `resolutions`, `video_codec`, and `image_overlay` fields are required.
- `image_overlay` requires `url` and `position`; if you do not want a watermark, you must still supply a valid overlay object.
- `per_title_encoding` defaults to `true` when omitted.
- DRM configuration (`drm`) requires complete Widevine and FairPlay sub-objects when supplied; use `basic_drm` for simplified protection.
- Only one profile can be the library default at a time — marking a new one as default clears the previous default.
