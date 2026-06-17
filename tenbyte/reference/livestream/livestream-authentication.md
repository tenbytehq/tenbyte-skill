# Livestream Authentication

All Tenbyte Livestream API requests must be authenticated. The primary method is an API key sent in the `X-API-Key` header. A Bearer JWT is also accepted as an alternative. Requests without valid credentials return `401 Unauthorized`.

---

## Authentication Header

```http
X-API-Key: <YOUR_API_KEY>
```

Include this header on every Livestream API request.

### Alternative: Bearer JWT

An RSA-signed JWT can be used instead of an API key via the standard `Authorization` header:

```http
Authorization: Bearer <YOUR_JWT>
```

Use whichever fits your integration — server-to-server automation typically uses `X-API-Key`, while user-facing sessions may carry a JWT. Provide only one; you do not need both.

> The transcoder webhook callback (`POST /webhooks/transcoder`) is the exception — it is authenticated with a shared secret in the `X-Webhook-Secret` header, not an API key or JWT. See the webhooks reference.

---

## Creating an API Key

1. Open [console.tenbyte.io](https://console.tenbyte.io)
2. Navigate to **Organization → API Keys**
3. Click **Create API Key**
4. Copy and store the key immediately — it is only shown once

API keys are HMAC-signed and carry the prefix `tkb` (format `tkb.v1.<payload>.<signature>`).

---

## Example Requests

```bash
# List streams
curl https://api.tenbyte.io/v1/livestream/streams \
  -H "X-API-Key: <YOUR_API_KEY>"

# Get a single stream
curl https://api.tenbyte.io/v1/livestream/streams/0000cf2e-ae90-46bc-b119-f5f626258434 \
  -H "X-API-Key: <YOUR_API_KEY>"

# Same request with a Bearer JWT instead
curl https://api.tenbyte.io/v1/livestream/streams \
  -H "Authorization: Bearer <YOUR_JWT>"
```

```javascript
const BASE_URL = "https://api.tenbyte.io/v1/livestream";
const API_KEY = process.env.TENBYTE_API_KEY;

const response = await fetch(`${BASE_URL}/streams`, {
  headers: {
    "X-API-Key": API_KEY,
    "Content-Type": "application/json"
  }
});
const data = await response.json();
```

```python
import requests
import os

BASE_URL = "https://api.tenbyte.io/v1/livestream"
headers = {
    "X-API-Key": os.environ["TENBYTE_API_KEY"],
    "Content-Type": "application/json"
}

response = requests.get(f"{BASE_URL}/streams", headers=headers)
data = response.json()
```

---

## Error Responses

| Status | Code | Meaning |
|---|---|---|
| `401 Unauthorized` | `UNAUTHORIZED` | Missing or invalid credentials. Provide an `Authorization` header or `X-API-Key` header. |
| `403 Forbidden` | — | Key is valid but lacks permission for this resource |
| `429 Too Many Requests` | — | Rate limit exceeded — back off and retry |

Example `401` body:

```json
{
  "success": false,
  "code": "UNAUTHORIZED",
  "message": "Missing authorization. Provide Authorization header or X-API-Key header."
}
```

---

## Security Best Practices

- **Never expose API keys in client-side code** (browsers, mobile apps). All Livestream API calls must originate from a server environment.
- Store keys in environment variables: `TENBYTE_API_KEY=tkb.v1...`
- Create separate keys per environment (development, staging, production) so you can revoke one without affecting others.
- Rotate keys immediately if compromised. Delete the old key from the console after rotating.
- Keep the `stream_key` and ingest URLs secret — anyone with them can publish to your stream. Rotate with `POST /streams/{streamId}/reset-key` if leaked.
