# Create a Library and Upload Your First Video

This walkthrough takes you from zero to a playable video: create a Vidinfra library, add a video by pulling it from a source URL, and retrieve its playback URLs.

## Prerequisites

- A Tenbyte API key with Vidinfra access.
- A publicly reachable source video URL (e.g. a `.mp4` link). To upload from local disk instead, see [multipart-upload-large-video.md](multipart-upload-large-video.md).

All requests use the base URL `https://api.tenbyte.io/v1/vidinfra` and the `X-API-Key` header.

---

## Step 1 — Create a library

A library is the top-level container for your videos, transcoding profiles, players, and security settings.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Product Launch Videos",
    "region": "us-east-1",
    "usage_type": "marketing",
    "description": "Videos for product launches and announcements.",
    "default_privacy": "unlisted",
    "tags": ["product", "launch", "marketing"]
  }'
```

`name`, `region`, and `usage_type` are required. The response returns the new library `id` — save it; every video and configuration endpoint below is scoped to it.

```json
{
  "success": true,
  "message": "Library Created Successfully",
  "data": {
    "id": "ab0507fa-3020-4cfa-8f6a-a5864e65f06c",
    "name": "Product Launch Videos",
    "region": "us-east-1",
    "usage_type": "marketing",
    "status": "provisioning",
    "default_privacy": "unlisted",
    "distribution_id": "00000000-0000-0000-0000-000000000000"
  }
}
```

The library starts in `provisioning` while Tenbyte sets up its storage and CDN distribution.

---

## Step 2 — Create a video from a source URL

The simplest way to add a video is to pull it from an existing URL. Use the `pull` endpoint with the source `url`.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/pull \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Launch Keynote",
    "description": "Full keynote recording from the spring launch event.",
    "url": "https://example.com/source/keynote.mp4",
    "tags": ["keynote", "2026"]
  }'
```

Only `url` is required. `folder_id` may be supplied to place the video in a folder, or omitted to store it in the library root. The response returns the video `id`.

> The plain `POST /libraries/{libraryId}/videos` endpoint accepts the same body and also requires `url`. Use `pull` when you want Vidinfra to fetch the asset server-side from a remote URL.

---

## Step 3 — Poll the video until processing completes

A freshly created video starts in `created` and moves through transcoding before playback is ready. Fetch the video to check its `status`.

```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b \
  -H "X-API-Key: <YOUR_API_KEY>"
```

Poll every few seconds until `status` reaches a ready state. For event-driven workflows, register a webhook endpoint instead of polling.

---

## Step 4 — Retrieve the playback URLs

Once processing is done, the same `GET` response exposes ready-to-use playback URLs under `data.assets.playback`.

```json
{
  "success": true,
  "message": "Video Fetched Successfully",
  "data": {
    "id": "efdc380d-3552-4a19-a590-fd16b0e7875b",
    "name": "Launch Keynote",
    "status": "ready",
    "library_id": "ab0507fa-3020-4cfa-8f6a-a5864e65f06c",
    "media": {
      "duration_seconds": 120,
      "format": "mp4",
      "resolutions": ["720p", "1080p"]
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

Use `hls_url` / `dash_url` in your own player, or drop the `embed_url` into an iframe for the hosted Vidinfra player.

---

## Next steps

- Apply a custom encoding ladder: [transcode-with-custom-profile.md](transcode-with-custom-profile.md)
- Add captions and a chapter timeline: [add-subtitles-and-chapters.md](add-subtitles-and-chapters.md)
- Lock playback to your domains with signed URLs: [secure-video-with-signed-urls.md](secure-video-with-signed-urls.md)
- Brand the hosted player: [customize-player-theme.md](customize-player-theme.md)
