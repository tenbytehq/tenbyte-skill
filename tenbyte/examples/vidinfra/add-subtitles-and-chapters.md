# Add Subtitles and Chapters to a Video

Make a video more accessible and navigable: upload subtitle tracks and define a chapter timeline that appears in the player. This walkthrough covers both, plus how to manage them afterward.

## Prerequisites

- A Tenbyte API key with Vidinfra access.
- An existing library `id` and a processed video `id` (see [create-library-and-upload-video.md](create-library-and-upload-video.md)).
- A subtitle file in `.srt` or `.vtt` format.

All requests use the base URL `https://api.tenbyte.io/v1/vidinfra` and the `X-API-Key` header.

---

## Step 1 — Upload a subtitle track

Subtitles are uploaded as `multipart/form-data`. Provide a `title`, a `language` code (e.g. `en`, `es`, `fr`), and the subtitle `file`. All three fields are required.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b/subtitles \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -F "title=English" \
  -F "language=en" \
  -F "file=@./captions/keynote.en.vtt"
```

The response returns the created subtitle, including its `subtitleId`. Repeat the call for each language you want to offer.

```json
{
  "success": true,
  "message": "Subtitle Created Successfully",
  "data": {
    "id": "b2c3d4e5-6f70-4a81-9b2c-3d4e5f60718a",
    "title": "English",
    "language": "en",
    "status": "ready"
  }
}
```

---

## Step 2 — List and manage subtitle tracks

List every subtitle on the video:

```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b/subtitles \
  -H "X-API-Key: <YOUR_API_KEY>"
```

To replace a track's file or rename it, `PUT` to the subtitle path (also `multipart/form-data`; all fields optional on update):

```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b/subtitles/b2c3d4e5-6f70-4a81-9b2c-3d4e5f60718a \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -F "title=English (US)" \
  -F "file=@./captions/keynote.en-us.vtt"
```

Delete a track with `DELETE` on the same `/subtitles/{subtitleId}` path.

---

## Step 3 — Define the chapter timeline

Chapters are upserted in a single `PUT` call. Send a `chapters` array; each entry needs a `title`, a `start_time`, and an `end_time` in **seconds**. `order_index` is optional and controls display order.

```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b/chapters \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "chapters": [
      { "title": "Welcome",        "start_time": 0,   "end_time": 45,  "order_index": 0 },
      { "title": "Product Demo",   "start_time": 45,  "end_time": 320, "order_index": 1 },
      { "title": "Pricing",        "start_time": 320, "end_time": 480, "order_index": 2 },
      { "title": "Q&A",            "start_time": 480, "end_time": 720, "order_index": 3 }
    ]
  }'
```

Because this is an upsert, the array you send becomes the full chapter list — send the complete set every time you change it.

---

## Step 4 — Verify the chapters

Fetch the current chapter list to confirm it matches what you sent.

```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos/efdc380d-3552-4a19-a590-fd16b0e7875b/chapters \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Notes

- Subtitle `title`, `language`, and `file` are all required on **create**; on **update** every field is optional, so you can change just the title or just the file.
- Chapter `start_time` and `end_time` are integer seconds; keep ranges contiguous and non-overlapping for the cleanest player timeline.
- The chapters `PUT` replaces the whole timeline — there is no per-chapter delete, so omit a chapter from the array to remove it.
- Subtitle languages can also be auto-generated at encode time via a transcoding profile's `generate_subtitles` block — see [transcode-with-custom-profile.md](transcode-with-custom-profile.md).
