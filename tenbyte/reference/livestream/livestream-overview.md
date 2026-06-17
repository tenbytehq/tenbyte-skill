# Livestream Overview

Tenbyte Livestream is live video and audio transcoding infrastructure as a service. You ingest a source via RTMP/SRT (push) or pull from an upstream source, Tenbyte transcodes it to an adaptive bitrate ladder, and delivers it to viewers via HLS and/or DASH. It supports linear (24/7) and event channels, multi-rendition ladders, low-latency HLS, and optional recording.

## Base URL

```
https://api.tenbyte.io/v1/livestream
```

All Livestream API endpoints are relative to this base URL.

---

## Core Concepts

### Stream
A stream is the top-level resource. It holds the channel configuration (name, type, mode, region), the ingest method, the transcoding ladder, packaging settings, generated publish credentials, and playback URLs. Each stream belongs to an organization.

### Stream Type
| Type | Description |
|---|---|
| `linear` | 24/7 always-on channel |
| `event` | Short-lived event channel (up to 6h) |

### Stream Mode
| Mode | Description |
|---|---|
| `video` | Video + audio. Up to 6 video renditions. HLS and/or DASH output. |
| `audio` | Audio only (e.g. radio). Up to 3 audio renditions. HLS output only — `dash` is not allowed. |

### Ingest Protocols
| Kind | Protocols | Description |
|---|---|---|
| `push` | `rtmp`, `srt` | Encoder pushes to Tenbyte. The server emits RTMP/SRT publish URLs derived from the auto-generated stream key. |
| `pull` | `srt`, `rtsp`, `rtmp`, `udp` | Tenbyte pulls from your upstream source. You provide a `primary` endpoint and an optional `backup` failover. |

### Delivery Formats
| Format | Description |
|---|---|
| `hls` | HTTP Live Streaming — master playlist (`.m3u8`). Supports `mpegts` or `fmp4` segments and low-latency mode. |
| `dash` | MPEG-DASH — manifest (`.mpd`) with `fmp4` segments. Not available for `audio` streams. |

### Region
Streams are pinned to an edge region via a region code, e.g. `sg-edge-04` or `bd-edge-01`. The region determines the ingest host and the closest transcoding nodes.

### Stream Status
| Status | Meaning |
|---|---|
| `idle` | Stream created, no encoder connected |
| `starting` | Transcoder is spinning up / waiting for first keyframe |
| `live` | Stream is live and being delivered |
| `reconnecting` | Source dropped, attempting to recover |
| `stopping` | Stream is shutting down |
| `errored` | Transcoder failed (e.g. encoder timeout) |

---

## Stream Lifecycle

```
Create Stream (idle)
       ↓
  encoder connects / pull starts
       ↓
   starting  →  live  ←→  reconnecting
       ↓           ↓
   errored      stop / encoder disconnects
                   ↓
                 idle  (can go live again)
                   ↓
                Delete
```

When you create a stream it starts in `idle`. Once an encoder connects (push) or the pull source becomes available, the transcoder moves to `starting`, then `live` after the first keyframe is received. Use `POST /streams/{streamId}/stop` to force-disconnect, `POST /streams/{streamId}/restart` to restart the transcoder, and `POST /streams/{streamId}/reset-key` to rotate the publish key. Status transitions are reported by the transcoder via the webhook callback.

---

## Resources Within a Stream

| Field | Description |
|---|---|
| `ingest` | Publish URLs (`rtmp`, `srt`) for push, or `primary`/`backup` endpoints for pull |
| `ladder` | The transcoding renditions (`video[]` or `audio[]`) |
| `packaging` | Per-protocol HLS/DASH packaging settings |
| `playback` | HLS master playlist and/or DASH manifest URLs |
| `recording` | Optional recording config (library or S3 target) |
| `webhook_url` | Customer endpoint that receives signed status events |

---

## Important Notes

- `dash` is not allowed when `mode=audio` — audio streams are HLS only.
- Video ladders allow up to 6 renditions; audio ladders allow up to 3. Mixing `video[]` and `audio[]` in one ladder is rejected.
- For `push` ingest, the `stream_key` is auto-generated and embedded in the SRT publish URL; the RTMP publish URL pairs the base URL with the `stream_key`.
- For `pull` ingest you provide `primary` (required) and may add `backup` for failover.
- Deleting a stream stops it if live and removes the stream key, but does not delete recordings.
- All endpoints accept either an `X-API-Key` header or a Bearer JWT. See the authentication reference.
