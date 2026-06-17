# Vidinfra Security Settings

Security settings control who can play the videos in a library. They are configured per library and cover three areas: the default video privacy level, a referrer (domain) access list, and a country (geo) access list. Each access list can be set to either allow or block the listed values and can be toggled on or off independently.

## Base URL

```
https://api.tenbyte.io/v1/vidinfra
```

All Vidinfra API endpoints are relative to this base URL. Every request must include the `X-API-Key` header.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/libraries/{libraryId}/security` | Get the security settings for a library |
| PUT | `/libraries/{libraryId}/security` | Update the security settings for a library |

---

## Access Control Concepts

### Referrer access (`referrers`)
Domain-level access control based on the HTTP `Referer` header. Use it to restrict playback to a whitelist of your own sites (or to block specific domains from embedding your videos).

### Country access (`countries`)
Geo-based access control based on the viewer's country. Values are ISO 3166-1 alpha-2 country codes (e.g. `US`, `BD`, `IN`).

### Access list object
Both `referrers` and `countries` share the same shape:

| Field | Type | Required | Description |
|---|---|---|---|
| `action` | string | ✅ | Whether the listed values are an `allow` list or a `block` list |
| `values` | array | ✅ | Domains (referrers) or ISO country codes (countries) to allow or block |
| `enabled` | boolean | ✅ | Whether this restriction is active |

### Video privacy (`video_privacy`)
Sets the default privacy level for videos in the library. Possible values: `public`, `private`, or `restricted`.

---

## Get Security Settings

```http
GET /libraries/{libraryId}/security
```

Returns the current security configuration for a library.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/security \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "data": {
    "video_privacy": "restricted",
    "whitelist_referrers": {
      "action": "allow",
      "values": ["example.com", "*.trustedsite.com"],
      "enabled": true
    },
    "blocked_countries": {
      "action": "block",
      "values": ["RU", "KP"],
      "enabled": true
    }
  },
  "message": "Security settings retrieved successfully",
  "success": true
}
```

---

## Update Security Settings

```http
PUT /libraries/{libraryId}/security
```

Replaces the library's security configuration. All three blocks must be supplied.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `referrers` | object | ✅ | Domain-level access control based on HTTP referrers (see access list object) |
| `countries` | object | ✅ | Geo-based access control based on viewer country (see access list object) |
| `video_privacy` | string | ✅ | Default privacy level: `public`, `private`, or `restricted` |

### Example — Whitelist referrers and block countries
```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/security \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "referrers": {
      "action": "allow",
      "values": ["example.com", "*.trustedsite.com"],
      "enabled": true
    },
    "countries": {
      "action": "block",
      "values": ["RU", "KP"],
      "enabled": true
    },
    "video_privacy": "restricted"
  }'
```

### Response
```json
{
  "data": {
    "whitelist_referrers": {
      "action": "allow",
      "values": ["example.com", "*.trustedsite.com"],
      "enabled": true
    },
    "blocked_countries": {
      "action": "block",
      "values": ["RU", "KP"],
      "enabled": true
    },
    "video_privacy": "restricted"
  },
  "message": "Security settings updated successfully",
  "success": true
}
```

---

## Important Notes

- The request body uses the keys `referrers` and `countries`; the response returns them as `whitelist_referrers` and `blocked_countries`.
- `PUT` replaces the full security configuration — include all three blocks (`referrers`, `countries`, `video_privacy`) on every update.
- Set `enabled: false` on a list to keep its `values` stored but inactive, without deleting them.
- Referrer values support wildcard patterns (e.g. `*.trustedsite.com`); country values must be ISO 3166-1 alpha-2 codes.
- These settings apply at the library level and govern every video in the library.
