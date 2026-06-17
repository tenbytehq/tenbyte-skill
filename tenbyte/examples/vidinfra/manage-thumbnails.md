# Manage Video Thumbnails

Control the poster image viewers see before playback: upload a custom thumbnail, set the default preview, and delete thumbnails you no longer need.

## Prerequisites

- A Tenbyte API key with Vidinfra access.
- An existing library `id` and a processed video `id` (see [create-library-and-upload-video.md](create-library-and-upload-video.md)).
- A thumbnail image in `.jpg`, `.jpeg`, `.png`, or `.gif` format.

All requests use the base URL `https://api.tenbyte.io/v1/vidinfra` and the `X-API-Key` header.

---

## Step 1 — Upload a custom thumbnail

Thumbnails are uploaded as `multipart/form-data` with a single `file` field. Vidinfra also auto-generates thumbnails during transcoding, but a custom upload lets you pick the exact frame or a designed poster.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b/thumbnails \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -F "file=@./posters/keynote-poster.png"
```

The response includes the uploaded thumbnail's URL. Note the file name / URL — you'll use it to set it as the default.

```json
{
  "success": true,
  "message": "Thumbnail Uploaded Successfully",
  "data": {
    "url": "https://cdn.videosaas.io/1c299f17/keynote-poster.png"
  }
}
```

---

## Step 2 — List the current thumbnails

The video detail response carries the full thumbnail set under `data.assets.thumbnails`, including the active `default_url`, the `preview_url`, and all available `urls`.

```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b \
  -H "X-API-Key: <YOUR_API_KEY>"
```

```json
{
  "data": {
    "assets": {
      "thumbnails": {
        "preview_url": "https://cdn.videosaas.io/1c299f17/preview.webp",
        "default_url": "https://cdn.videosaas.io/1c299f17/thumbnail.jpg",
        "urls": [
          "https://cdn.videosaas.io/1c299f17/thumbnail.jpg",
          "https://cdn.videosaas.io/1c299f17/keynote-poster.png"
        ]
      }
    }
  }
}
```

---

## Step 3 — Set the default thumbnail

Promote one of the thumbnails to be the player's preview image by sending its `thumbnail_url`.

```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b/thumbnails/set \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "thumbnail_url": "https://cdn.videosaas.io/1c299f17/keynote-poster.png"
  }'
```

After this call, `data.assets.thumbnails.default_url` reflects the URL you selected.

---

## Step 4 — Delete a thumbnail

Remove a thumbnail by its file name — the last path segment of its URL. In the example below the file is `keynote-poster.png`.

```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b/thumbnails/keynote-poster.png \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Notes

- Allowed upload formats are `.jpg`, `.jpeg`, `.png`, and `.gif`.
- The "set default" endpoint takes a full `thumbnail_url`, while the delete endpoint takes only the `fileName` (the URL's last path segment) — don't mix them up.
- Avoid deleting the thumbnail that is currently the default; set a different default first, then delete the old one.
- Auto-generated thumbnail count and format are controlled by the `thumbnail` block of the transcoding profile — see [transcode-with-custom-profile.md](transcode-with-custom-profile.md).
