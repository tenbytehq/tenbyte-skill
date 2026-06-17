# Vidinfra Player Themes

A player theme controls the look and behaviour of the video player for a library: appearance (colors, fonts, logo), controls (play/pause, captions, fullscreen, casting), playback speeds, dynamic watermark, and analytics integrations. One player can be marked as the library default.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/libraries/{libraryId}/players` | List player themes |
| POST | `/libraries/{libraryId}/players` | Create a player theme |
| GET | `/libraries/{libraryId}/players/{playerId}` | Get player theme details |
| PUT | `/libraries/{libraryId}/players/{playerId}` | Update a player theme |
| DELETE | `/libraries/{libraryId}/players/{playerId}` | Delete a player theme |
| PATCH | `/libraries/{libraryId}/players/{playerId}/mark-as-default` | Mark player as the library default |

---

## List Player Themes

```http
GET /libraries/{libraryId}/players
```

Returns all player themes configured in the library.

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/players \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "Players Fetched Successfully",
  "data": [
    {
      "id": "1aaff3a6-5d28-4be5-a503-eff1f33e7010",
      "name": "Default Player",
      "language": "en",
      "font_family": "Rubik",
      "playback_speeds": [0.5, 1, 1.5, 2],
      "appearance": {
        "primary_color": "#1D9BF0",
        "caption_font_color": "#FFFFFF",
        "caption_background_color": "#000000",
        "font_size": 16,
        "caption_font_size": 18
      },
      "controls": {
        "captions": true,
        "current_time": true,
        "duration": true,
        "fullscreen": true,
        "mute": true,
        "picture_in_picture": true,
        "play_pause": true,
        "progress": true,
        "settings": true
      },
      "is_default": false,
      "library_id": "b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9",
      "organization_id": "8babf060-e844-49e5-893c-35d0bf2edfc6",
      "created_at": "2025-10-19T20:00:43.475427+06:00",
      "updated_at": "2025-10-19T20:04:51.610702+06:00"
    }
  ]
}
```

---

## Create Player Theme

```http
POST /libraries/{libraryId}/players
```

Creates a player theme. Only `name` is required; all appearance, control, and behaviour options are optional and fall back to defaults.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Name used to identify the player configuration |
| `language` | string | ❌ | Default interface language code (e.g. `en`) |
| `font_family` | string | ❌ | Font family used for player UI text |
| `custom_html` | string | ❌ | Custom HTML / script snippets to embed in the player |
| `playback_speeds` | number[] | ❌ | Available playback speed options (e.g. `[0.5, 1, 1.5, 2]`) |
| `is_beta_enabled` | boolean | ❌ | Enable experimental / beta player features |
| `is_default` | boolean | ❌ | Mark this player as the default for all videos |
| `enable_resumable_position` | boolean | ❌ | Resume playback from the last watched position |
| `vast_tag_url` | boolean | ❌ | VAST ad tag integration flag |
| `dynamic_watermark` | object | ❌ | Dynamic watermark settings |
| `analytics` | object | ❌ | Analytics integration IDs |
| `appearance` | object | ❌ | Visual appearance (colors, fonts, logo) |
| `controls` | object | ❌ | Control visibility and functionality toggles |

### `appearance` Object
| Field | Type | Description |
|---|---|---|
| `primary_color` | string | Primary UI color (buttons, progress bar) |
| `caption_font_color` | string | Caption text color |
| `caption_background_color` | string | Caption background color |
| `font_size` | integer | Default UI font size |
| `caption_font_size` | integer | Caption font size |
| `logo` | string | URL of the logo shown in the player |
| `logo_destination_url` | string | URL opened when the logo is clicked |

### `controls` Object (selected toggles)
| Field | Type | Description |
|---|---|---|
| `play_pause` | boolean | Play/pause button |
| `progress` | boolean | Progress bar |
| `volume` | boolean | Volume slider |
| `mute` | boolean | Mute/unmute button |
| `fullscreen` | boolean | Fullscreen toggle |
| `captions` | boolean | Captions toggle |
| `settings` | boolean | Settings menu (resolution, captions, speed) |
| `picture_in_picture` | boolean | Picture-in-Picture mode |
| `forward` / `backward` | boolean | Seek buttons |
| `airplay` / `chromecast` / `cast` | boolean | Casting options |
| `enable_download_button` | boolean | Show a download button |
| `hide_branding` | boolean | Hide player branding |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/players \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Default Player",
    "language": "en",
    "font_family": "Rubik",
    "playback_speeds": [0.5, 1, 1.5, 2],
    "is_beta_enabled": true,
    "appearance": {
      "primary_color": "#1D9BF0",
      "caption_font_color": "#FFFFFF",
      "caption_background_color": "#000000",
      "font_size": 16,
      "caption_font_size": 18
    },
    "controls": {
      "play_pause": true,
      "progress": true,
      "fullscreen": true,
      "captions": true,
      "settings": true,
      "picture_in_picture": true
    }
  }'
```

### Response
```json
{
  "success": true,
  "message": "Player Created Successfully",
  "data": {
    "id": "1aaff3a6-5d28-4be5-a503-eff1f33e7010",
    "name": "Default Player",
    "language": "en",
    "font_family": "Rubik",
    "playback_speeds": [0.5, 1, 1.5, 2],
    "appearance": {
      "primary_color": "#1D9BF0",
      "caption_font_color": "#FFFFFF",
      "caption_background_color": "#000000",
      "font_size": 16,
      "caption_font_size": 18
    },
    "controls": {
      "play_pause": true,
      "progress": true,
      "fullscreen": true,
      "captions": true,
      "settings": true,
      "picture_in_picture": true,
      "mute": true,
      "current_time": true,
      "duration": true
    },
    "is_beta_enabled": true,
    "is_default": false,
    "library_id": "b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9",
    "organization_id": "8babf060-e844-49e5-893c-35d0bf2edfc6",
    "created_by": "ce877d84-c433-46fc-803d-ede73a8375bc",
    "updated_by": "ce877d84-c433-46fc-803d-ede73a8375bc",
    "created_at": "2025-10-19T20:00:43.475427+06:00",
    "updated_at": "2025-10-19T20:00:43.475427+06:00"
  }
}
```

---

## Get Player Theme Details

```http
GET /libraries/{libraryId}/players/{playerId}
```

Returns full configuration for a single player theme.

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/players/1aaff3a6-5d28-4be5-a503-eff1f33e7010 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Update Player Theme

```http
PUT /libraries/{libraryId}/players/{playerId}
```

Updates a player theme. Send the appearance, control, and behaviour fields you want to apply.

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/players/1aaff3a6-5d28-4be5-a503-eff1f33e7010 \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Default Player Changes",
    "appearance": { "primary_color": "#0A84FF" },
    "controls": { "forward": false, "backward": false }
  }'
```

---

## Delete Player Theme

```http
DELETE /libraries/{libraryId}/players/{playerId}
```

Deletes a player theme.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/players/1aaff3a6-5d28-4be5-a503-eff1f33e7010 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Mark Player as Default

```http
PATCH /libraries/{libraryId}/players/{playerId}/mark-as-default
```

Marks the player theme as the library default. The default player is used for videos that do not specify a player.

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/b17ccdc7-eb3d-4d03-b0af-781d3c38c7e9/players/1aaff3a6-5d28-4be5-a503-eff1f33e7010/mark-as-default \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Important Notes

- `name` is the only required field when creating a player theme; everything else falls back to sensible defaults.
- Only one player can be the library default at a time — marking a new one as default clears the previous default. You can also set `is_default` at create time.
- `playback_speeds` accepts numbers and integers (e.g. `0.5`, `1`, `2`).
- The `controls` object exposes many individual toggles (forward/backward, casting, download, branding) — only the toggles you send are changed.
