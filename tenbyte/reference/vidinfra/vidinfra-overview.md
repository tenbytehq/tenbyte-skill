# Vidinfra Overview

Tenbyte Vidinfra is a video infrastructure platform for ingesting, transcoding, storing, and delivering video at scale. You organize content into **libraries**, upload or pull **videos**, control encoding output with **transcoding profiles**, customize playback with **player themes**, and structure assets using **folders**.

## Base URL

```
https://api.tenbyte.io/v1/vidinfra
```

All Vidinfra API endpoints are relative to this base URL.

---

## Core Concepts

### Library
A library is the top-level resource in Vidinfra. It is a self-contained container for videos, folders, transcoding profiles, player themes, and security settings. Every other Vidinfra resource belongs to a library. Each library is provisioned with its own CDN distribution for delivery.

### Folder
Folders organize videos within a library into a hierarchy. A folder can have a `parent_id` to nest it under another folder, or sit at the library root when `parent_id` is null.

### Video
A video is a single media asset inside a library. Videos are created from a source `url` (uploaded or external), transcoded into the formats and resolutions defined by the library's transcoding profile, and delivered with generated assets (HLS/DASH manifests, thumbnails, sprites, embed URLs).

### Transcoding Profile
A transcoding profile defines how source videos are encoded: output formats (HLS, DASH, ABR), resolutions, video codecs, per-title encoding, image overlays (watermarks), thumbnail generation, auto-generated subtitles, and DRM. One profile per library can be marked as the default applied to new videos.

### Player Theme
A player theme controls the look and behaviour of the video player: appearance (colors, fonts, logo), controls (play/pause, captions, fullscreen, casting), playback speeds, dynamic watermark, and analytics integrations. One player can be marked as the default for the library.

---

## Resource Hierarchy

```
Organization
   └── Library
         ├── Folders               (/folders)
         │     └── Videos
         ├── Videos                (/videos)
         ├── Transcoding Profiles  (/transcoding/profiles)
         ├── Player Themes         (/players)
         └── Security              (/security)
```

---

## Library Lifecycle

```
Create Library
       ↓
  provisioning
       ↓
    active
       ↓
    Delete
```

When you create a library it enters `provisioning` while Tenbyte sets up its storage zone and CDN distribution. Once the distribution is ready the library becomes usable for uploads and delivery.

---

## Resources Within a Library

| Resource | Path | Description |
|---|---|---|
| Folders | `/libraries/{libraryId}/folders` | Organize videos into a hierarchy |
| Videos | `/libraries/{libraryId}/videos` | Media assets in the library |
| Transcoding Profiles | `/libraries/{libraryId}/transcoding/profiles` | Encoding configuration |
| Player Themes | `/libraries/{libraryId}/players` | Player appearance and controls |
| Metrics | `/libraries/{libraryId}/metrics` | Usage and delivery metrics |
| Security | `/libraries/{libraryId}/security` | Referrer and country access policies |

---

## Standard Response Shape

Successful responses are wrapped in a consistent envelope:

```json
{
  "success": true,
  "message": "Library Fetched Successfully",
  "data": { }
}
```

List endpoints add a `meta` object containing pagination details:

```json
{
  "success": true,
  "message": "Libraries Fetched Successfully",
  "data": [],
  "meta": {
    "pagination": { "page": 1, "page_size": 20, "total": 2, "total_pages": 1 }
  }
}
```

---

## Important Notes

- A library must finish provisioning before its CDN distribution can deliver content — allow a short delay after creation.
- Required fields when creating a library are `name`, `region`, and `usage_type`.
- Deleting a library is irreversible and removes all its videos, folders, transcoding profiles, and player themes.
- `region` is set at creation and determines where the library's content is stored and served from.
- All endpoints require authentication via `X-API-Key` (or a Bearer JWT). See `vidinfra-authentication.md`.
