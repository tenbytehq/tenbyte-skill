# Vidinfra Authentication

All Tenbyte Vidinfra API requests must be authenticated. The primary method is an API key sent in the request header, matching the CDN `X-API-Key` pattern. A Bearer JWT is also accepted as an alternative. Requests without valid credentials return `401 Unauthorized`.

---

## Authentication Header

```http
X-API-Key: <YOUR_API_KEY>
```

Include this header on every Vidinfra API request.

### Bearer JWT (Alternative)

If you authenticate using a session or service token, you may send it as a Bearer token instead of an API key:

```http
Authorization: Bearer <token>
```

Use **one** of the two methods per request. The API determines the authentication type from whichever header is present; if neither is supplied it responds with `401` and the message `Could not determine authentication type from request.`

---

## Creating an API Key

1. Open [console.tenbyte.io](https://console.tenbyte.io)
2. Navigate to **Organization → API Keys**
3. Click **Create API Key**
4. Copy and store the key immediately — it is only shown once

API keys follow the format `tkb.v1.<payload>.<signature>`.

---

## Example Requests

```bash
# List libraries
curl https://api.tenbyte.io/v1/vidinfra/libraries \
  -H "X-API-Key: <YOUR_API_KEY>"

# Create a library
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Product Launch Videos", "region": "us-east-1", "usage_type": "marketing" }'

# Using a Bearer JWT instead of an API key
curl https://api.tenbyte.io/v1/vidinfra/libraries \
  -H "Authorization: Bearer <token>"
```

```javascript
const BASE_URL = "https://api.tenbyte.io/v1/vidinfra";
const API_KEY = process.env.TENBYTE_API_KEY;

const response = await fetch(`${BASE_URL}/libraries`, {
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

BASE_URL = "https://api.tenbyte.io/v1/vidinfra"
headers = {
    "X-API-Key": os.environ["TENBYTE_API_KEY"],
    "Content-Type": "application/json"
}

response = requests.get(f"{BASE_URL}/libraries", headers=headers)
data = response.json()
```

---

## Error Responses

| Status | Meaning |
|---|---|
| `401 Unauthorized` | Missing or invalid API key / token, or authentication type could not be determined |
| `403 Forbidden` | Credentials are valid but lack permission for this resource |
| `429 Too Many Requests` | Rate limit exceeded — back off and retry |

A `401` body looks like:

```json
{
  "success": false,
  "code": "auth_type_not_found",
  "message": "Could not determine authentication type from request. Please provide a valid Authorization header or X-API-Key header."
}
```

---

## Security Best Practices

- **Never expose API keys in client-side code** (browsers, mobile apps). All Vidinfra API calls must originate from a server environment.
- Store keys in environment variables: `TENBYTE_API_KEY=tkb.v1...`
- Create separate keys per environment (development, staging, production) so you can revoke one without affecting others.
- Rotate keys immediately if compromised. Delete the old key from the console after rotating.
- Prefer short-lived Bearer JWTs for interactive sessions and long-lived API keys for server-to-server integrations.
