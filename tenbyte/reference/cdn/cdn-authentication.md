# CDN Authentication

All Tenbyte CDN API requests must include a valid API key in the request header. Requests without a valid key return `401 Unauthorized`.

---

## Authentication Header

```http
X-API-Key: <YOUR_API_KEY>
```

Include this header on every CDN API request.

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
# List distributions
curl https://api.tenbyte.io/v1/cdn/distributions \
  -H "X-API-Key: <YOUR_API_KEY>"

# Create a distribution
curl -X POST https://api.tenbyte.io/v1/cdn/distributions \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "my-cdn", "domain_type": "system", "cache_strategy": "vod" }'

# Delete a distribution
curl -X DELETE https://api.tenbyte.io/v1/cdn/distributions/<distributionID> \
  -H "X-API-Key: <YOUR_API_KEY>"
```

```javascript
const BASE_URL = "https://api.tenbyte.io/v1/cdn";
const API_KEY = process.env.TENBYTE_API_KEY;

const response = await fetch(`${BASE_URL}/distributions`, {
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

BASE_URL = "https://api.tenbyte.io/v1/cdn"
headers = {
    "X-API-Key": os.environ["TENBYTE_API_KEY"],
    "Content-Type": "application/json"
}

response = requests.get(f"{BASE_URL}/distributions", headers=headers)
data = response.json()
```

---

## Error Responses

| Status | Meaning |
|---|---|
| `401 Unauthorized` | Missing or invalid API key |
| `403 Forbidden` | Key is valid but lacks permission for this resource |
| `429 Too Many Requests` | Rate limit exceeded — back off and retry |

---

## Security Best Practices

- **Never expose API keys in client-side code** (browsers, mobile apps). All CDN API calls must originate from a server environment.
- Store keys in environment variables: `TENBYTE_API_KEY=tkb.v1...`
- Create separate keys per environment (development, staging, production) so you can revoke one without affecting others.
- Rotate keys immediately if compromised. Delete the old key from the console after rotating.