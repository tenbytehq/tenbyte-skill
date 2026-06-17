# CDN HTTP Headers

Custom HTTP headers let you add, override, or remove request and response headers for content served through a distribution. Common uses include setting CORS headers, security headers, or rewriting the origin `Host` header.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/distributions/{distributionID}/headers` | List custom headers for a distribution |
| POST | `/distributions/{distributionID}/headers` | Create one or more custom headers |

---

## Header Types

| Type | Description |
|---|---|
| `request` | Header applied to requests sent to the origin. |
| `response` | Header applied to responses returned to clients. |

### Actions

| Action | Effect |
|---|---|
| `add` | Add or override the header with the given value (default behaviour). |
| `remove` | Strip the header from the request or response. |

---

## List Headers

```http
GET /distributions/{distributionID}/headers
```

Returns all custom headers configured for the distribution.

### Example
```bash
curl https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/headers \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "data": [
    {
      "id": "7d8e9f01-2a3b-4c5d-6e7f-8a9b0c1d2e3f",
      "key": "Host11",
      "value": "www.cdn.com",
      "type": "request"
    },
    {
      "id": "8e9f0a12-3b4c-5d6e-7f8a-9b0c1d2e3f40",
      "key": "Host12",
      "value": "www.cdn.com",
      "type": "response",
      "action": "remove"
    }
  ],
  "message": "Request processed successfully."
}
```

---

## Create Headers

```http
POST /distributions/{distributionID}/headers
```

Creates one or more custom headers. The request body is an **array** of header objects.

### Header Object Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `key` | string | ✅ | Header name (e.g. `Cache-Control`) |
| `value` | string | ✅ for `add` | Header value |
| `type` | string | ✅ | `request` or `response` |
| `action` | string | ❌ | `add` (default) or `remove` |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/headers \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "key": "Host11",
      "value": "www.cdn.com",
      "type": "request"
    },
    {
      "key": "Host12",
      "value": "www.cdn.com",
      "type": "response",
      "action": "remove"
    }
  ]'
```

---

## Important Notes

- The create request body is an **array**, so multiple headers can be added in one call.
- `type` distinguishes headers applied to origin **requests** from those applied to client **responses**.
- Use `action: remove` to strip a header; the `value` field is ignored for removals.
- Header `key` matching is case-insensitive, following HTTP semantics.
- Overriding hop-by-hop headers (e.g. `Connection`, `Transfer-Encoding`) is not recommended and may be ignored by the edge.
