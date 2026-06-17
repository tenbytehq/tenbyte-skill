# Securely Rotate a Stream Key

If a stream key leaks, or you rotate keys on a schedule, you can issue a fresh `stream_key` without deleting the stream or changing its playback URLs. This walkthrough rotates the key and re-points the encoder.

## Prerequisites

- A Tenbyte API key (`X-API-Key`).
- The `streamId` of the push-ingest stream whose key you want to rotate.

---

## Step 1 — Understand the impact

`POST /streams/{streamId}/reset-key` does the following:

- Generates a **new** `stream_key`.
- Invalidates the **old** key immediately.
- Disconnects any encoder currently publishing with the old key.
- Returns the full stream resource with the new key and regenerated ingest URLs.

Playback URLs (`playback.hls` / `playback.dash`) do **not** change — viewers are unaffected aside from the brief interruption while you reconnect the encoder.

> Plan rotation for a maintenance window if the stream is live, since the active publisher is dropped.

---

## Step 2 — Reset the key

```bash
curl -X POST https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434/reset-key \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "Updated Successfully",
  "data": {
    "id": "0000cf2e-ae90-46bc-b119-f5f626258434",
    "status": "idle",
    "stream_key": "1b2c3d4e-5f6a-7b8c-9d0e-1f2a3b4c5d6e",
    "ingest": {
      "kind": "push",
      "protocols": ["rtmp", "srt"],
      "rtmp": "rtmp://ingest.sg.vidinfra.com:1935/live",
      "srt": "srt://ingest.sg.vidinfra.com:9710?streamid=#!::r=live/1b2c3d4e-5f6a-7b8c-9d0e-1f2a3b4c5d6e,m=publish"
    },
    "playback": {
      "hls": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8"
    }
  }
}
```

Record the new `stream_key` and the regenerated `ingest.rtmp` / `ingest.srt` values.

---

## Step 3 — Re-point your encoder

Update your encoder with the new credentials:

- **OBS**: Settings → Stream → replace the **Stream Key** with `1b2c3d4e-5f6a-7b8c-9d0e-1f2a3b4c5d6e`. The server URL is unchanged.
- **FFmpeg (RTMP)**: append the new key to the RTMP base:

```bash
ffmpeg -re -i input.mp4 \
  -c:v libx264 -preset veryfast -b:v 2000k -g 60 -c:a aac -b:a 128k -ar 48000 \
  -f flv "rtmp://ingest.sg.vidinfra.com:1935/live/1b2c3d4e-5f6a-7b8c-9d0e-1f2a3b4c5d6e"
```

- **SRT**: use the new `ingest.srt` URL verbatim (the new key is already embedded in the streamid).

---

## Step 4 — Confirm it's live again

```bash
curl https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434 \
  -H "X-API-Key: <YOUR_API_KEY>" | jq '.data.status'
```

```json
"live"
```

---

## Notes

- The old key stops working the instant the reset succeeds — distribute the new key before reconnecting.
- Store stream keys as secrets; never commit them or embed them in client-side code.
- Resetting the key does not change playback URLs, the ladder, packaging, or recording config.
- Rotate immediately on any suspected leak, and consider scheduled rotation for long-running `linear` channels.

## Next steps

- Bring the stream back online: `examples/livestream/create-and-start-stream.md`
- Full endpoint reference: `reference/livestream/livestream-streams.md`
