# Livestream Streams

A stream is the top-level Livestream resource. It holds the channel configuration, the ingest method and generated publish credentials, the transcoding ladder, packaging settings, and the playback URLs for delivery.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/streams` | Create a stream |
| GET | `/streams` | List streams |
| GET | `/streams/{streamId}` | Get stream details |
| DELETE | `/streams/{streamId}` | Delete a stream |
| POST | `/streams/{streamId}/stop` | Force-disconnect the encoder |
| POST | `/streams/{streamId}/restart` | Restart the transcoder |
| POST | `/streams/{streamId}/reset-key` | Rotate the stream key |

---

## The Stream Object

| Field | Type | Description |
|---|---|---|
| `id` | string | Stream UUID |
| `organization_id` | string | Owning organization UUID |
| `name` | string | Human-readable channel name |
| `type` | string | `linear` (24/7) or `event` (up to 6h) |
| `mode` | string | `video` or `audio` |
| `status` | string | `idle`, `starting`, `live`, `reconnecting`, `stopping`, or `errored` |
| `region` | string | Region code (e.g. `sg-edge-04`) |
| `stream_key` | string | Auto-generated publish key (push ingest) |
| `ingest` | object | Publish URLs (`rtmp`, `srt`) for push, or `primary`/`backup` endpoints for pull |
| `output_protocols` | array | `hls` and/or `dash` |
| `ladder` | object | `video[]` or `audio[]` renditions |
| `packaging` | object | Per-protocol HLS/DASH packaging |
| `playback` | object | `hls` master playlist URL and/or `dash` manifest URL |
| `recording` | object | Recording config (null when disabled) |
| `webhook_url` | string | Customer endpoint for signed status events |
| `meta` | object | Custom key-value metadata |
| `last_live_at` | string | Timestamp the stream last went live (nullable) |
| `last_ended_at` | string | Timestamp the stream last ended (nullable) |
| `created_at` | string | Creation timestamp |
| `updated_at` | string | Last update timestamp |

### Ingest Object (push)
| Field | Type | Description |
|---|---|---|
| `kind` | string | `push` |
| `protocols` | array | Accepted publish protocols (`rtmp`, `srt`) |
| `rtmp` | string | RTMP publish base URL. Pair with `stream_key`. |
| `srt` | string | SRT publish URL with the key embedded in the streamid |

### Ingest Object (pull)
| Field | Type | Description |
|---|---|---|
| `kind` | string | `pull` |
| `primary` | object | `{ protocol, url }` upstream source |
| `backup` | object | Optional `{ protocol, url }` failover source |

---

## Create Stream

```http
POST /streams
```

Creates a new stream. The response includes the generated `stream_key`, ingest publish URLs (push) and playback URLs.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Channel name (1–255 chars) |
| `type` | string | ✅ | `linear` or `event` |
| `mode` | string | ✅ | `video` or `audio` |
| `region` | string | ✅ | Region code, e.g. `sg-edge-04` |
| `ingest` | object | ✅ | Ingest configuration (see below) |
| `output_protocols` | array | ✅ | 1–2 of `hls`, `dash`. `dash` not allowed when `mode=audio`. |
| `ladder` | object | ✅ | `video[]` (max 6) for video, `audio[]` (max 3) for audio |
| `packaging` | object | ✅ | Per-protocol packaging. `hls` required if `hls` in outputs; `dash` required if `dash` in outputs. |
| `recording` | object | ❌ | Recording config |
| `webhook_url` | string | ❌ | URL to receive signed status events |
| `meta` | object | ❌ | Custom key-value metadata |

### Ingest Request
| Field | Type | Required | Description |
|---|---|---|---|
| `kind` | string | ✅ | `push` or `pull` |
| `protocols` | array | ✅ for push | 1+ of `rtmp`, `srt` |
| `primary` | object | ✅ for pull | `{ protocol, url }`; protocol is `srt`, `rtsp`, `rtmp`, or `udp` |
| `backup` | object | ❌ | Optional fallback `{ protocol, url }` (push secondary or pull failover) |

### Video Rendition (ladder.video[])
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ❌ | Rendition label, e.g. `1080p` |
| `width` | integer | ✅ | Max 2560 |
| `height` | integer | ✅ | One of 240, 360, 480, 720, 1080, 1440 |
| `fps` | integer | ✅ | One of 24, 25, 30, 60 |
| `gop` | integer | ✅ | GOP size |
| `bitrate_kbps` | integer | ✅ | Target video bitrate |
| `max_bitrate_kbps` | integer | ❌ | Max bitrate cap |
| `buf_size_kbps` | integer | ❌ | Rate-control buffer size |
| `crf` | integer | ❌ | 0–51 |
| `codec` | string | ✅ | `h264` or `h265` |
| `preset` | string | ❌ | Encoder preset, e.g. `veryfast` |
| `profile` | string | ❌ | e.g. `main` |
| `level` | string | ❌ | e.g. `4.0` |
| `rate_control` | string | ❌ | `cbr` or `vbr` |
| `bframes` | integer | ❌ | B-frame count |
| `ref_frames` | integer | ❌ | Reference frame count |
| `rc_lookahead` | integer | ❌ | Rate-control lookahead |
| `audio` | object | ✅ | Per-rendition audio (`codec`, `channels`, `sample_rate_hz`, `audio_bitrate_kbps`) |

### Audio Rendition (ladder.audio[])
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ❌ | Rendition label, e.g. `128k` |
| `codec` | string | ✅ | `aac` |
| `channels` | integer | ✅ | 1, 2, or 6 |
| `sample_rate_hz` | integer | ✅ | 22050, 32000, 44100, or 48000 |
| `bitrate_kbps` | integer | ✅ | 64–256 |

### Packaging
| Field | Type | Required | Description |
|---|---|---|---|
| `hls.segment_format` | string | ✅ (hls) | `mpegts` or `fmp4` |
| `hls.playlist_size` | integer | ❌ | Segments in the live playlist |
| `hls.preserved_segments` | integer | ❌ | Segments retained on disk |
| `hls.low_latency` | boolean | ❌ | Enable LL-HLS |
| `dash.segment_format` | string | ✅ (dash) | `fmp4` |
| `dash.window_s` | integer | ❌ | DVR window in seconds |
| `dash.min_buffer_s` | integer | ❌ | Minimum buffer in seconds |

### Example — Video push (RTMP/SRT)
```bash
curl -X POST https://api.tenbyte.io/v1/livestream/streams \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Live TV Channel",
    "type": "linear",
    "mode": "video",
    "region": "sg-edge-04",
    "ingest": { "kind": "push", "protocols": ["rtmp", "srt"] },
    "output_protocols": ["hls", "dash"],
    "ladder": {
      "video": [
        {
          "name": "720p", "width": 1280, "height": 720, "fps": 25, "gop": 50,
          "bitrate_kbps": 1500, "max_bitrate_kbps": 2000, "buf_size_kbps": 4000,
          "codec": "h264", "preset": "veryfast", "profile": "main",
          "level": "4.0", "rate_control": "cbr",
          "audio": { "codec": "aac", "channels": 2, "sample_rate_hz": 48000, "audio_bitrate_kbps": 96 }
        }
      ]
    },
    "packaging": {
      "hls": { "segment_format": "mpegts", "playlist_size": 6, "preserved_segments": 6, "low_latency": false },
      "dash": { "segment_format": "fmp4", "window_s": 60, "min_buffer_s": 4 }
    }
  }'
```

### Example — Video pull (SRT primary + backup)
```bash
curl -X POST https://api.tenbyte.io/v1/livestream/streams \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Live TV Channel",
    "type": "linear",
    "mode": "video",
    "region": "sg-edge-04",
    "ingest": {
      "kind": "pull",
      "primary": { "protocol": "srt", "url": "srt://ingest.upstream.tv:9000?streamid=ch4-main&latency=200" },
      "backup":  { "protocol": "srt", "url": "srt://ingest-backup.upstream.tv:9000?streamid=ch4-bk" }
    },
    "output_protocols": ["hls", "dash"],
    "ladder": {
      "video": [
        {
          "name": "1080p", "width": 1920, "height": 1080, "fps": 25, "gop": 50,
          "bitrate_kbps": 3000, "max_bitrate_kbps": 3500, "buf_size_kbps": 6000,
          "codec": "h264", "preset": "veryfast", "profile": "main", "level": "4.0", "rate_control": "cbr",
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

### Response (`201 Created`)
```json
{
  "success": true,
  "message": "Created Successfully",
  "data": {
    "id": "0000cf2e-ae90-46bc-b119-f5f626258434",
    "organization_id": "7f8c3a2e-1d4b-4e5a-9c6d-2b8e1f3a4d5c",
    "name": "Live TV Channel",
    "type": "linear",
    "mode": "video",
    "status": "idle",
    "region": "sg-edge-04",
    "stream_key": "9f4c8a1e-2b6d-4e3f-8a7c-1d5b9e6f3a2c",
    "ingest": {
      "kind": "push",
      "protocols": ["rtmp", "srt"],
      "rtmp": "rtmp://ingest.sg.vidinfra.com:1935/live",
      "srt": "srt://ingest.sg.vidinfra.com:9710?streamid=#!::r=live/9f4c8a1e-2b6d-4e3f-8a7c-1d5b9e6f3a2c,m=publish"
    },
    "output_protocols": ["hls", "dash"],
    "playback": {
      "hls": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8",
      "dash": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/manifest.mpd"
    },
    "meta": {},
    "created_at": "2026-04-26T10:15:30Z",
    "updated_at": "2026-04-26T10:15:30Z"
  }
}
```

---

## List Streams

```http
GET /streams
```

Returns a paginated list of streams. List rows exclude publish credentials (`stream_key`, ingest URLs) and heavy config blocks (`ladder`, `packaging`, `playback`, `recording`, `meta`) — those appear only on the detail resource.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `page` | integer | Page number, 1-based (default: 1) |
| `per_page` | integer | Items per page (default: 10, max: 100) |
| `order` | string | `asc` or `desc` by creation time (default: `desc`) |

### Example
```bash
curl "https://api.tenbyte.io/v1/livestream/streams?page=1&per_page=10&order=desc" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "Fetched Successfully",
  "data": [
    {
      "id": "0000cf2e-ae90-46bc-b119-f5f626258434",
      "organization_id": "7f8c3a2e-1d4b-4e5a-9c6d-2b8e1f3a4d5c",
      "name": "Live TV Channel",
      "type": "linear",
      "mode": "video",
      "status": "live",
      "region": "sg-edge-04",
      "ingest": { "kind": "push", "protocols": ["rtmp", "srt"] },
      "output_protocols": ["hls", "dash"],
      "last_live_at": "2026-04-26T11:00:00Z",
      "last_ended_at": null,
      "created_at": "2026-04-26T10:15:30Z",
      "updated_at": "2026-04-26T11:00:05Z"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "per_page": 10, "total": 1, "total_pages": 1 }
  }
}
```

---

## Get Stream Details

```http
GET /streams/{streamId}
```

Returns the full stream resource including `stream_key`, ingest URLs, ladder, packaging and playback URLs.

### Example
```bash
curl https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "Fetched Successfully",
  "data": {
    "id": "0000cf2e-ae90-46bc-b119-f5f626258434",
    "name": "Live TV Channel",
    "mode": "video",
    "status": "live",
    "region": "sg-edge-04",
    "stream_key": "9f4c8a1e-2b6d-4e3f-8a7c-1d5b9e6f3a2c",
    "playback": {
      "hls": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8",
      "dash": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/manifest.mpd"
    },
    "last_live_at": "2026-04-26T11:00:00Z",
    "created_at": "2026-04-26T10:15:30Z",
    "updated_at": "2026-04-26T11:00:05Z"
  }
}
```

---

## Delete Stream

```http
DELETE /streams/{streamId}
```

Stops the stream if live, removes the stream key, and deletes the stream object. Recordings are **not** deleted. Returns `204 No Content`.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Stop Stream

```http
POST /streams/{streamId}/stop
```

Force-disconnects the encoder. The stream object stays and can go live again later.

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434/stop \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{ "success": true, "message": "Stream stopped", "data": {} }
```

---

## Restart Stream

```http
POST /streams/{streamId}/restart
```

Restarts the transcoding process on the transcoder service and sets status to `starting`. Fails with `409 Conflict` if the stream is already live.

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434/restart \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{ "success": true, "message": "Stream restarting", "data": {} }
```

---

## Reset Stream Key

```http
POST /streams/{streamId}/reset-key
```

Generates a new `stream_key`. The old key is invalidated immediately and any active stream using it is disconnected. Returns the full stream resource with the new key and regenerated ingest URLs.

### Example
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
    "stream_key": "1b2c3d4e-5f6a-7b8c-9d0e-1f2a3b4c5d6e",
    "ingest": {
      "kind": "push",
      "protocols": ["rtmp", "srt"],
      "rtmp": "rtmp://ingest.sg.vidinfra.com:1935/live",
      "srt": "srt://ingest.sg.vidinfra.com:9710?streamid=#!::r=live/1b2c3d4e-5f6a-7b8c-9d0e-1f2a3b4c5d6e,m=publish"
    }
  }
}
```

---

## Important Notes

- A newly created stream is `idle` — it only becomes `live` after an encoder connects (push) or the pull source comes online and the first keyframe is received.
- `output_protocols` accepts 1–2 entries; `dash` is rejected for `mode=audio` streams.
- Mixing `video[]` and `audio[]` in the same `ladder` is rejected; populate the one matching `mode`.
- `restart` returns `409 Conflict` if the stream is already live; `stop` it first.
- `reset-key` disconnects any active publisher — re-point your encoder to the new key afterwards.
- `delete` returns `409 Conflict` in some states (e.g. "cannot delete stream while live"); stop the stream first if needed.
