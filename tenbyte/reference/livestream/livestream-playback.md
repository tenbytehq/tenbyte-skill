# Livestream Playback

Tenbyte delivers live streams to viewers as adaptive-bitrate HLS and/or DASH. Each stream exposes ready-to-play playback URLs in its `playback` object — an HLS master playlist and/or a DASH manifest. These URLs are public delivery endpoints; viewers do not need an API key to play them.

---

## Playback URLs

The `playback` object is part of the stream resource (`GET /streams/{streamId}`):

| Field | Type | Description |
|---|---|---|
| `hls` | string | HLS master playlist URL (`master.m3u8`). Null when `hls` is not in `output_protocols`. |
| `dash` | string | DASH manifest URL (`manifest.mpd`). Null when `dash` is not in `output_protocols`. |

### Example
```json
{
  "playback": {
    "hls": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8",
    "dash": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/manifest.mpd"
  }
}
```

Fetch the playback URLs at any time:

```bash
curl https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434 \
  -H "X-API-Key: <YOUR_API_KEY>" | jq '.data.playback'
```

> The playlist returns segments only while the stream is `live`. If the stream is `idle`, the player will buffer until the encoder connects and the first segments are published.

---

## Format Selection

| Format | URL | Best for |
|---|---|---|
| HLS | `.../master.m3u8` | Safari, iOS, broadest device support; LL-HLS for low latency |
| DASH | `.../manifest.mpd` | Browsers via dash.js / Shaka; not available for audio streams |

The master playlist references every rendition in your ladder, and the player switches bitrate automatically based on bandwidth. Audio-only streams expose HLS only.

---

## HLS Packaging Options

HLS behaviour is controlled by the stream's `packaging.hls` settings:

| Setting | Effect on playback |
|---|---|
| `segment_format` | `mpegts` (broad compatibility) or `fmp4` (CMAF, shared with DASH) |
| `playlist_size` | Number of segments visible in the live edge playlist |
| `preserved_segments` | Segments retained behind the live edge — enables a DVR / rewind window |
| `low_latency` | Enables LL-HLS partial segments for reduced glass-to-glass latency |

### DVR window
A larger `preserved_segments` (HLS) or `window_s` (DASH) keeps more content available behind the live edge, letting viewers pause and rewind. Set these when creating the stream via `packaging`.

---

## Web Player Integration

### HLS.js
```html
<video id="player" controls autoplay muted playsinline></video>
<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
<script>
  const video = document.getElementById("player");
  const src = "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8";

  if (video.canPlayType("application/vnd.apple.mpegurl")) {
    // Native HLS (Safari / iOS)
    video.src = src;
  } else if (Hls.isSupported()) {
    const hls = new Hls({ lowLatencyMode: true });
    hls.loadSource(src);
    hls.attachMedia(video);
  }
</script>
```

### Video.js
```html
<link href="https://vjs.zencdn.net/8/video-js.css" rel="stylesheet" />
<video-js id="player" class="vjs-default-skin" controls autoplay muted playsinline></video-js>
<script src="https://vjs.zencdn.net/8/video.min.js"></script>
<script>
  const player = videojs("player");
  player.src({
    src: "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8",
    type: "application/x-mpegURL"
  });
</script>
```

### DASH (dash.js)
```html
<video id="player" controls autoplay muted playsinline></video>
<script src="https://cdn.dashjs.org/latest/dash.all.min.js"></script>
<script>
  const url = "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/manifest.mpd";
  dashjs.MediaPlayer().create().initialize(document.getElementById("player"), url, true);
</script>
```

---

## Important Notes

- Playback URLs are stable for the lifetime of the stream — they do not change when you reset the stream key or restart the transcoder.
- The `hls` and `dash` fields are `null` when their protocol is not included in `output_protocols`; check before embedding.
- Audio-only streams (`mode=audio`) only provide an `hls` URL.
- For the lowest latency, set `packaging.hls.low_latency: true` at creation and enable `lowLatencyMode` in HLS.js.
- Autoplay is generally only allowed when the player is `muted`; provide an unmute control for viewers.
