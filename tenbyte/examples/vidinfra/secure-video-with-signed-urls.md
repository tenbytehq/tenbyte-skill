# Secure Videos with Access Rules and Signed URLs

Restrict who can play your videos: allow only your own domains via a referrer whitelist, block specific countries, and make videos private so they can only be played through short-lived signed URLs. This walkthrough configures library security and then generates a signed playback URL.

## Prerequisites

- A Tenbyte API key with Vidinfra access.
- An existing library `id` (see [create-library-and-upload-video.md](create-library-and-upload-video.md)).

All requests use the base URL `https://api.tenbyte.io/v1/vidinfra` and the `X-API-Key` header.

---

## Step 1 — Review current security settings

Fetch the library's existing security configuration before changing it.

```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/security \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Step 2 — Apply referrer whitelist, country blacklist, and privacy

Security is set with a single `PUT`. The body requires three blocks:

- `referrers` — domain-level access by HTTP referrer (`action` is `allow` or `block`).
- `countries` — geo access by ISO 3166-1 alpha-2 country code (`action` is `allow` or `block`).
- `video_privacy` — default playback privacy: `public`, `private`, or `restricted`.

The example below whitelists two domains, blocks two countries, and makes videos `private` so they require a signed URL to play.

```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/security \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "referrers": {
      "action": "allow",
      "values": ["example.com", "*.example.com"],
      "enabled": true
    },
    "countries": {
      "action": "block",
      "values": ["CN", "RU"],
      "enabled": true
    },
    "video_privacy": "private"
  }'
```

`PUT` is a full replace — always send all three blocks. To disable a rule without removing its values, keep the block but set `enabled` to `false`.

---

## Step 3 — Understand the privacy modes

| `video_privacy` | Behaviour |
|---|---|
| `public` | Anyone with the playback URL can watch (still subject to referrer/country rules). |
| `restricted` | Playback allowed only from contexts permitted by the referrer and country rules. |
| `private` | Playback requires a signed URL; unsigned requests are rejected. |

With `private` set, the next step is required for every viewer.

---

## Step 4 — Generate a signed playback URL

A signed URL is the video's playback URL plus an expiring token and expiry timestamp. Build it from a shared signing secret (managed in your library/security settings) so it cannot be forged. The token is an HMAC-SHA256 of the path and expiry, hex-encoded.

```python
import hashlib
import hmac
import time

SIGNING_SECRET = "<YOUR_LIBRARY_SIGNING_SECRET>"
playback_path = "/1c299f17/playlist.m3u8"          # path portion of the HLS URL
base_url = "https://cdn.videosaas.io"

expires = int(time.time()) + 3600                   # valid for 1 hour
message = f"{playback_path}{expires}".encode()
token = hmac.new(SIGNING_SECRET.encode(), message, hashlib.sha256).hexdigest()

signed_url = f"{base_url}{playback_path}?token={token}&expires={expires}"
print(signed_url)
```

Hand the resulting `signed_url` to your player. When the `expires` timestamp passes, the token stops working and a fresh one must be generated.

---

## Notes

- `referrers`, `countries`, and `video_privacy` are all required on the security `PUT`; partial bodies are rejected.
- Country codes are ISO 3166-1 alpha-2 (e.g. `US`, `BD`, `IN`).
- Referrer whitelisting alone does not stop direct downloads — combine it with `private` video privacy and signed URLs for real protection.
- The exact signing-secret source and token parameter names depend on your library's signed-URL configuration; the HMAC-SHA256 scheme above is the general pattern. For DRM-grade protection, enable Widevine/FairPlay in a transcoding profile (see [transcode-with-custom-profile.md](transcode-with-custom-profile.md)).
