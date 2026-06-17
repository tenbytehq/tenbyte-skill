# Customize the Player Theme

Brand the hosted Vidinfra player to match your site: set colors, fonts, a logo, control visibility, and a dynamic watermark — then make your theme the library default so every embed uses it.

## Prerequisites

- A Tenbyte API key with Vidinfra access.
- An existing library `id` (see [create-library-and-upload-video.md](create-library-and-upload-video.md)).

All requests use the base URL `https://api.tenbyte.io/v1/vidinfra` and the `X-API-Key` header.

---

## Step 1 — Create a player theme

Only `name` is required; everything else customizes appearance and behavior. The `appearance`, `controls`, and `dynamic_watermark` blocks let you tune colors, which buttons show, and an anti-piracy overlay.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/players \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Brand Theme - Dark",
    "language": "en",
    "font_family": "Inter",
    "playback_speeds": [0.5, 1, 1.5, 2],
    "enable_resumable_position": true,
    "appearance": {
      "primary_color": "#FF5A1F",
      "caption_font_color": "#FFFFFF",
      "caption_background_color": "#000000",
      "font_size": 14,
      "caption_font_size": 16,
      "logo": "https://cdn.example.com/branding/logo.png",
      "logo_destination_url": "https://example.com"
    },
    "controls": {
      "play_pause": true,
      "progress": true,
      "volume": true,
      "settings": true,
      "fullscreen": true,
      "captions": true,
      "picture_in_picture": true,
      "forward": true,
      "backward": true,
      "hide_branding": true,
      "enable_download_button": false
    },
    "dynamic_watermark": {
      "enabled": true,
      "font_size": 14,
      "font_color": "#FFFFFF",
      "background_color": "#00000080",
      "interval": 8
    }
  }'
```

The response returns the player `id`. Save it for the next step.

```json
{
  "success": true,
  "message": "Player Created Successfully",
  "data": {
    "id": "5e9b1a72-0c4d-4e8f-9a1b-2c3d4e5f6071",
    "name": "Brand Theme - Dark",
    "is_default": false
  }
}
```

---

## Step 2 — Mark the theme as the library default

Make your new theme the default so every video in the library renders with it. No request body is needed — the player in the path becomes the default.

```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/players/5e9b1a72-0c4d-4e8f-9a1b-2c3d4e5f6071/mark-as-default \
  -H "X-API-Key: <YOUR_API_KEY>"
```

The previously default player is demoted automatically.

---

## Step 3 — List your player themes

Confirm which theme is default by listing all players in the library.

```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/players \
  -H "X-API-Key: <YOUR_API_KEY>"
```

Look for the theme with `is_default` set to `true`.

---

## Notes

- `name` is the only required field; an empty-ish body still produces a working player with default styling.
- `controls.hide_branding` removes Vidinfra branding; `dynamic_watermark` overlays moving viewer text for piracy deterrence.
- Setting a default only changes which theme new embeds pick up — existing embed snippets that pin a specific player keep using it.
- The hosted player is served at the `embed_url` returned in a video's `data.assets.playback` — see [create-library-and-upload-video.md](create-library-and-upload-video.md).
