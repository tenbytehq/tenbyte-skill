# CDN Origins

Origins are the source servers Tenbyte CDN pulls content from when an edge cache misses. A distribution can have one or more origins, of type `custom` (an HTTP/HTTPS server) or `s3` (S3-compatible object storage).

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/distributions/{distributionID}/origins` | List origins for a distribution |
| POST | `/distributions/{distributionID}/origins` | Create one or more origins |

---

## Origin Types

| Type | Description |
|---|---|
| `custom` | An HTTP/HTTPS origin server identified by an `endpoint` URL. |
| `s3` | An S3-compatible bucket identified by `bucket`, `region`, credentials, and an `endpoint`. |

---

## List Origins

```http
GET /distributions/{distributionID}/origins
```

Returns all origins configured for the distribution.

### Example
```bash
curl https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/origins \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "data": [
    {
      "id": "f0a1b2c3-d4e5-6789-abcd-ef0123456789",
      "name": "tenbyte-origin-416-1",
      "type": "custom",
      "endpoint": "https://origin.example.com"
    }
  ],
  "message": "Request processed successfully."
}
```

---

## Create Origins

```http
POST /distributions/{distributionID}/origins
```

Creates one or more origins. The request body is an **array** of origin objects.

### Custom (HTTP/HTTPS) Origin Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Descriptive name for the origin |
| `type` | string | ✅ | `custom` |
| `endpoint` | string | ✅ | Origin URL (e.g. `https://origin.example.com`) |

### S3 Origin Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Descriptive name for the origin |
| `type` | string | ✅ | `s3` |
| `bucket` | string | ✅ | S3 bucket name |
| `region` | string | ✅ | S3 region |
| `access_key` | string | ✅ | S3 access key |
| `secret_key` | string | ✅ | S3 secret key |
| `endpoint` | string | ✅ | S3-compatible endpoint URL |

### Example — Custom (HTTP/HTTPS) origin
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/origins \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "name": "tenbyte-origin-416-1",
      "type": "custom",
      "endpoint": "https://origin.example.com"
    }
  ]'
```

### Example — S3 origin
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/origins \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "name": "tenbyte-vod-files",
      "type": "s3",
      "bucket": "tenbyte-vod-files",
      "region": "ap-southeast-1",
      "access_key": "YOUR_ACCESS_KEY",
      "secret_key": "YOUR_SECRET_KEY",
      "endpoint": "https://s3.ap-southeast-1.wasabisys.com"
    }
  ]'
```

---

## Important Notes

- The create request body is an **array**, so multiple origins can be added in a single call.
- For `custom` origins, only `name`, `type`, and `endpoint` are required.
- For `s3` origins, supply `bucket`, `region`, `access_key`, `secret_key`, and `endpoint` in addition to `name` and `type`.
- Keep S3 `secret_key` values out of client-side code — origin credentials must only be set from a server environment.
- The `host_header` set on the distribution is forwarded to the origin on each pull request.
