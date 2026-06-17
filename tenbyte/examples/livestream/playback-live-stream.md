# Embed Live Stream Playback in a Web Page

This walkthrough fetches a stream's HLS playback URL and embeds it in a web page with adaptive-bitrate playback that works across browsers. It covers both HLS.js and Video.js.

## Prerequisites

- A stream that is `live` (see `examples/livestream/create-and-start-stream.md`).
- The stream's HLS playback URL.
- A Tenbyte API key to fetch the playback URL server-side (the playback URL itself is public).

---

## Step 1 — Get the playback URL

Fetch the stream and read `data.playback.hls`. Do this from your server (never expose the API key in the browser):

```bash
curl https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434 \
  -H "X-API-Key: <YOUR_API_KEY>" | jq '.data.playback'
```

```json
{
  "hls": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8",
  "dash": "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/manifest.mpd"
}
```

Pass the `hls` URL to your front end (e.g. inject it into the page or expose it from your own API).

---

## Step 2 — Embed with HLS.js

HLS.js plays HLS in browsers that lack native support (Chrome, Firefox, Edge). Safari and iOS play HLS natively, so fall back to setting `video.src` directly.

```html
<!doctype html>
<html>
  <body>
    <video id="player" controls autoplay muted playsinline width="960"></video>

    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
    <script>
      const video = document.getElementById("player");
      const src = "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8";

      if (video.canPlayType("application/vnd.apple.mpegurl")) {
        // Native HLS — Safari / iOS
        video.src = src;
      } else if (Hls.isSupported()) {
        const hls = new Hls({ lowLatencyMode: true });
        hls.loadSource(src);
        hls.attachMedia(video);
        hls.on(Hls.Events.ERROR, (_evt, data) => {
          if (data.fatal) console.error("HLS fatal error:", data.type, data.details);
        });
      } else {
        document.body.innerHTML = "HLS is not supported in this browser.";
      }
    </script>
  </body>
</html>
```

---

## Step 3 — Or embed with Video.js

Video.js gives you a polished, skinnable UI and handles HLS via its built-in `http-streaming` engine.

```html
<!doctype html>
<html>
  <head>
    <link href="https://vjs.zencdn.net/8/video-js.css" rel="stylesheet" />
  </head>
  <body>
    <video-js
      id="player"
      class="vjs-default-skin"
      controls
      autoplay
      muted
      playsinline
      width="960"
      height="540"
    ></video-js>

    <script src="https://vjs.zencdn.net/8/video.min.js"></script>
    <script>
      const player = videojs("player", { liveui: true });
      player.src({
        src: "https://cdn.vidinfra.com/0000cf2e-ae90-46bc-b119-f5f626258434/master.m3u8",
        type: "application/x-mpegURL"
      });
    </script>
  </body>
</html>
```

The `liveui: true` option enables Video.js's live edge / DVR seek bar, which works with the DVR window configured via `packaging.hls.preserved_segments`.

---

## Step 4 — Handle the "not yet live" case

If the stream is `idle`, the playlist has no segments and the player buffers. Check status before loading, and retry:

```javascript
async function waitForLive(streamId) {
  // Call YOUR server, which proxies to Tenbyte with the API key.
  const res = await fetch(`/api/streams/${streamId}`);
  const { data } = await res.json();
  return data.status === "live";
}
```

Render the player once the stream reports `live`, or show a "Starting soon" placeholder otherwise.

---

## Notes

- The playback URL is public — viewers do not need an API key. Keep the API key on your server.
- Autoplay generally requires `muted`; add an unmute button for viewers.
- For lowest latency, create the stream with `packaging.hls.low_latency: true` and enable `lowLatencyMode` in HLS.js.
- Audio-only streams expose only `playback.hls`; use an `<audio>` element or the same HLS.js setup.

## Next steps

- Use webhook events to flip the UI to live automatically: `examples/livestream/handle-stream-webhooks.md`
- Review HLS/DASH playback options: `reference/livestream/livestream-playback.md`
