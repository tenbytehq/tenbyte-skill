# Transcode Videos with a Custom Profile

A transcoding profile defines the encoding ladder — formats, resolutions, codecs, overlays, thumbnails, and DRM — applied to videos in a library. This walkthrough creates a custom profile, marks it as the library default, and confirms how it applies to videos.

## Prerequisites

- A Tenbyte API key with Vidinfra access.
- An existing library `id` (see [create-library-and-upload-video.md](create-library-and-upload-video.md)).

All requests use the base URL `https://api.tenbyte.io/v1/vidinfra` and the `X-API-Key` header.

---

## Step 1 — Create a transcoding profile

Send the profile `name` and a `transcoding` object. Within `transcoding`, `format`, `resolutions`, `video_codec`, and `image_overlay` are required; the remaining blocks (`thumbnail`, `generate_subtitles`, `drm`, etc.) are optional refinements.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/transcoding/profiles \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Web Adaptive 1080p",
    "description": "HLS + DASH ladder up to 1080p with a corner watermark.",
    "transcoding": {
      "format": ["hls", "dash"],
      "resolutions": ["360p", "480p", "720p", "1080p"],
      "video_codec": ["h264"],
      "per_title_encoding": true,
      "image_overlay": {
        "url": "https://cdn.example.com/branding/watermark.png",
        "position": "bottom-right",
        "opacity": 0.6,
        "size": { "width": 160, "height": 48 },
        "margin": { "x": 24, "y": 24 }
      },
      "thumbnail": {
        "mode": "auto",
        "format": "webp",
        "count": 10,
        "spritesheet": true
      },
      "mp4_access": true,
      "keep_original": true
    }
  }'
```

The response returns the profile `id`. Save it for the next step.

```json
{
  "success": true,
  "message": "Transcoding Profile Created Successfully",
  "data": {
    "id": "7c4d1e90-2a3b-4f5c-8d6e-9a0b1c2d3e4f",
    "name": "Web Adaptive 1080p",
    "transcoding": {
      "format": ["hls", "dash"],
      "resolutions": ["360p", "480p", "720p", "1080p"],
      "video_codec": ["h264"]
    }
  }
}
```

> `image_overlay` is required by the schema even if you do not want a visible watermark. Set a low `opacity` or a small overlay if you only need it to satisfy the schema.

---

## Step 2 — Mark the profile as the library default

New videos in the library are encoded with the default profile. Promote the profile you just created using its `id`.

```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/transcoding/profiles/7c4d1e90-2a3b-4f5c-8d6e-9a0b1c2d3e4f/default \
  -H "X-API-Key: <YOUR_API_KEY>"
```

No request body is required — the profile in the path becomes the default, and the previous default is demoted automatically.

---

## Step 3 — Apply the profile to videos

With the profile set as default, videos created or pulled afterward use it automatically. Add a new video to the library and it will be encoded with the `Web Adaptive 1080p` ladder.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/pull \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Tutorial Part 1",
    "url": "https://example.com/source/tutorial-1.mp4"
  }'
```

Once processing completes, `GET /libraries/{libraryId}/videos/{videoId}` exposes the encoded `resolutions` and the `hls_url` / `dash_url` produced by this profile.

---

## Step 4 — Update or list profiles later

List every profile in the library:

```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/transcoding/profiles \
  -H "X-API-Key: <YOUR_API_KEY>"
```

Update a profile in place with `PUT /libraries/{libraryId}/transcoding/profiles/{profileId}` (full replace — include `name` and the complete `transcoding` object), or remove one with `DELETE` on the same path.

---

## Notes

- `format`, `resolutions`, `video_codec`, and `image_overlay` are mandatory inside `transcoding`; omitting any of them returns a validation error.
- `per_title_encoding` defaults to `true` and optimizes bitrate per asset.
- Setting a default only affects videos encoded **after** the change — re-encode existing videos if you need them on the new ladder.
- DRM (`drm.widevine` / `drm.fairplay`) and auto-subtitle generation (`generate_subtitles`) are configured within the same `transcoding` object when needed.
