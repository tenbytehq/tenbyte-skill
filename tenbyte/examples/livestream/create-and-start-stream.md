# Create and Start a Live Stream

This walkthrough creates a push-ingest video stream, configures an encoder (OBS or FFmpeg) with the generated ingest URL and stream key, and takes it live. By the end you'll have an HLS/DASH playback URL serving your broadcast.

## Prerequisites

- A Tenbyte API key (`X-API-Key`). See `reference/livestream/livestream-authentication.md`.
- An encoder: [OBS Studio](https://obsproject.com) or [FFmpeg](https://ffmpeg.org).
- A source to broadcast (camera, screen, or a video file for FFmpeg).

---

## Step 1 — Create the stream

Create a `video` stream with `push` ingest accepting RTMP and SRT, transcoding to a 720p rendition, delivered over HLS and DASH.

```bash
curl -X POST https://api.tenbyte.io/v1/livestream/streams \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My First Live Stream",
    "type": "event",
    "mode": "video",
    "region": "sg-edge-04",
    "ingest": { "kind": "push", "protocols": ["rtmp", "srt"] },
    "output_protocols": ["hls", "dash"],
    "ladder": {
      "video": [
        {
          "name": "720p", "width": 1280, "height": 720, "fps": 30, "gop": 60,
          "bitrate_kbps": 2000, "max_bitrate_kbps": 2500, "buf_size_kbps": 4000,
          "codec": "h264", "preset": "veryfast", "profile": "main",
          "level": "4.0", "rate_control": "cbr",
          "audio": { "codec": "aac", "channels": 2, "sample_rate_hz": 48000, "audio_bitrate_kbps": 128 }
        }
      ]
    },
    "packaging": {
      "hls": { "segment_format": "mpegts", "playlist_size": 6, "preserved_segments": 6, "low_latency": false },
      "dash": { "segment_format": "fmp4", "window_s": 60, "min_buffer_s": 4 }
    }
  }'
```

The response includes everything you need to go live:

```json
{
  "success": true,
  "message": "Created Successfully",
  "data": {
    "id": "0000cf2e-ae90-46bc-b119-f5f626258434",
    "status": "idle",
    "stream_key": "9f4c8a1e-2b6d-4e3f-8a7c-1d5b9e6f3a2c",
    "ingest": {
      "kind": "push",
      "protocols": ["rtmp", "srt"],
      "rtmp": "rtmp://ingest.sg.vidinfra.com:1935/live",
      "srt": "srt://ingest.sg.vidinfra.com:9710?streamid=#!::r=live/9f4c8a1e-2b6d-4e3f-8a7c-1d5b9e6f3a2c,m=publish"
    },
    "playback": {
      "hls": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8",
      "dash": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/manifest.mpd"
    }
  }
}
```

Note the `ingest.rtmp` URL, the `stream_key`, and the `playback.hls` URL.

---

## Step 2 — Configure your encoder

### Option A — OBS Studio (RTMP)

1. Open **Settings → Stream**.
2. Set **Service** to **Custom...**.
3. **Server**: the `ingest.rtmp` value — `rtmp://ingest.sg.vidinfra.com:1935/live`
4. **Stream Key**: the `stream_key` value — `9f4c8a1e-2b6d-4e3f-8a7c-1d5b9e6f3a2c`
5. Apply, then set your output bitrate to roughly match the ladder (≈2000 kbps for 720p).

### Option B — FFmpeg (RTMP push from a file)

```bash
ffmpeg -re -i input.mp4 \
  -c:v libx264 -preset veryfast -b:v 2000k -maxrate 2500k -bufsize 4000k \
  -g 60 -c:a aac -b:a 128k -ar 48000 \
  -f flv "rtmp://ingest.sg.vidinfra.com:1935/live/9f4c8a1e-2b6d-4e3f-8a7c-1d5b9e6f3a2c"
```

The RTMP URL is the `ingest.rtmp` base with the `stream_key` appended as the path.

### Option C — SRT

Use the `ingest.srt` URL directly — the stream key is already embedded in the SRT `streamid`:

```bash
ffmpeg -re -i input.mp4 \
  -c:v libx264 -preset veryfast -b:v 2000k -maxrate 2500k -bufsize 4000k \
  -g 60 -c:a aac -b:a 128k -ar 48000 -f mpegts \
  "srt://ingest.sg.vidinfra.com:9710?streamid=#!::r=live/9f4c8a1e-2b6d-4e3f-8a7c-1d5b9e6f3a2c,m=publish"
```

---

## Step 3 — Go live

Start streaming in OBS (**Start Streaming**) or run the FFmpeg command. The transcoder moves the stream from `idle` → `starting` → `live` once it receives the first keyframe.

Poll the stream to confirm it went live:

```bash
curl https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434 \
  -H "X-API-Key: <YOUR_API_KEY>" | jq '.data.status'
```

```json
"live"
```

---

## Step 4 — Verify playback

Open the HLS playback URL in a compatible player (Safari plays it natively) or with `ffplay`:

```bash
ffplay "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8"
```

See `examples/livestream/playback-live-stream.md` to embed it in a web page.

---

## Step 5 — Stop the stream

When finished, stop the encoder, or force a disconnect server-side:

```bash
curl -X POST https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434/stop \
  -H "X-API-Key: <YOUR_API_KEY>"
```

The stream returns to `idle` and can go live again later with the same key.

---

## Notes

- The stream stays `idle` until your encoder actually connects — double-check the server URL and key if it never goes live.
- Match your encoder's output bitrate, framerate, and keyframe interval (GOP) to the ladder for clean transcoding.
- For pull ingest (Tenbyte pulls from your upstream) use `ingest.kind: "pull"` with a `primary` endpoint instead — no encoder push needed.
- `event` streams run up to 6 hours; use `linear` for 24/7 channels.

## Next steps

- Embed playback: `examples/livestream/playback-live-stream.md`
- React to live/errored transitions: `examples/livestream/handle-stream-webhooks.md`
- Rotate a leaked key: `examples/livestream/reset-stream-key.md`
