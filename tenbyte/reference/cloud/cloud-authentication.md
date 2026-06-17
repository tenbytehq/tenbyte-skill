# Cloud Authentication

All Tenbyte Cloud API requests must include a valid API token in the `apikey` request header. Requests without a valid token return `401 Unauthorized`.

---

## Authentication Header

```http
apikey: <YOUR_API_KEY>
```

Include this header on every Cloud API request. The header name is lowercase `apikey`.

---

## Managing API Tokens

API tokens are created and managed through the API itself. Tokens are account-wide (not location-specific) and never take a location slug.

### Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/user-resource/token/list` | List your API tokens |
| POST | `/user-resource/token` | Create a new token |
| PATCH | `/user-resource/token` | Update a token |
| DELETE | `/user-resource/token` | Delete a token |

#### Create a token

```http
POST /user-resource/token
```

Request body (`application/x-www-form-urlencoded`):

| Field | Type | Required | Description |
|---|---|---|---|
| `description` | string | ❌ | Human-readable description |
| `restricted` | boolean | ❌ | Restrict token to a single billing account |
| `billing_account_id` | integer | ❌ | Billing account to bind the token to (default: 0) |

```bash
curl -X POST https://api.tenbytecloud.com/v1/user-resource/token \
  -H "apikey: <YOUR_API_KEY>" \
  -d "description=Token Description&restricted=true&billing_account_id=6"
```

Response:

```json
[
  {
    "id": 7,
    "user_id": 8,
    "billing_account_id": 6,
    "consumer_id": "9b68f9e5-34a5-41bb-8938-944c17e38723",
    "description": "Token Description",
    "restricted": true,
    "token": "PS2vfOCKuU52be83QZhMMndqOusfFkHr",
    "created_at": "2018-02-22 14:24:02"
  }
]
```

The `token` value is the API key you supply in the `apikey` header.

#### List tokens

```bash
curl https://api.tenbytecloud.com/v1/user-resource/token/list \
  -H "apikey: <YOUR_API_KEY>"
```

#### Update a token

```http
PATCH /user-resource/token
```

| Field | Type | Required | Description |
|---|---|---|---|
| `token_id` | integer | ❌ | ID of the token to update |
| `description` | string | ❌ | New description |
| `restricted` | boolean | ❌ | Restrict to a single billing account |
| `billing_account_id` | integer | ❌ | Billing account ID (default: 0) |

```bash
curl -X PATCH https://api.tenbytecloud.com/v1/user-resource/token \
  -H "apikey: <YOUR_API_KEY>" \
  -d "token_id=7&description=Renamed token&restricted=false"
```

#### Delete a token

```http
DELETE /user-resource/token
```

| Field | Type | Required | Description |
|---|---|---|---|
| `token_id` | integer | ❌ | ID of the token to delete |

```bash
curl -X DELETE https://api.tenbytecloud.com/v1/user-resource/token \
  -H "apikey: <YOUR_API_KEY>" \
  -d "token_id=7"
```

---

## SSH Keys

SSH public keys can be registered to your account and injected into new VMs at creation time (via the VM `public_key` / `public_keys` fields). The SSH key endpoints accept **JSON** request bodies.

### Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/user-resource/ssh_keys` | List all SSH keys |
| POST | `/user-resource/ssh_keys` | Create an SSH key |
| PATCH | `/user-resource/ssh_keys/{uuid}` | Rename an SSH key |
| DELETE | `/user-resource/ssh_keys/{uuid}` | Delete an SSH key |

#### Create an SSH key

```http
POST /user-resource/ssh_keys
```

Request body (`application/json`):

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Human-friendly name, unique per user |
| `public_key` | string | ✅ | Full OpenSSH public key line. Immutable once created. |

```bash
curl -X POST https://api.tenbytecloud.com/v1/user-resource/ssh_keys \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "laptop-mbp",
    "public_key": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMockPublicKeyData user@host"
  }'
```

Response (`201 Created`):

```json
{
  "uuid": "3f8f4c5a-2c6d-4f0a-9a3a-8c9f6e3f1a2b",
  "name": "laptop-mbp",
  "public_key": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMockPublicKeyData user@host",
  "user_id": 268,
  "created_at": "2025-01-12T09:21:33Z"
}
```

A `409 Conflict` is returned if a key with the same name already exists.

#### Rename an SSH key

```http
PATCH /user-resource/ssh_keys/{uuid}
```

Only the `name` can be changed; the `public_key` is immutable.

```bash
curl -X PATCH https://api.tenbytecloud.com/v1/user-resource/ssh_keys/3f8f4c5a-2c6d-4f0a-9a3a-8c9f6e3f1a2b \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "personal-laptop" }'
```

#### Delete an SSH key

```bash
curl -X DELETE https://api.tenbytecloud.com/v1/user-resource/ssh_keys/3f8f4c5a-2c6d-4f0a-9a3a-8c9f6e3f1a2b \
  -H "apikey: <YOUR_API_KEY>"
```

Returns `204 No Content` on success.

---

## User Info

| Method | Path | Description |
|---|---|---|
| GET | `/user-resource/user` | Get the authenticated user's data model |
| PATCH | `/user-resource/user/profile` | Update the authenticated user's profile |

#### Get user info

```bash
curl https://api.tenbytecloud.com/v1/user-resource/user \
  -H "apikey: <YOUR_API_KEY>"
```

```json
{
  "id": 8,
  "name": "user@example.com",
  "last_activity": "2018-02-22 14:18:47",
  "profile_data": {
    "id": 22,
    "user_id": 8,
    "first_name": "Cloudia",
    "last_name": "Iaas",
    "email": "user@example.com",
    "phone_number": "+111111111",
    "personal_id_number": "123456",
    "avatar": "https://s.gravatar.com/avatar/bbb"
  }
}
```

#### Update profile

```http
PATCH /user-resource/user/profile
```

Request body (`application/x-www-form-urlencoded`):

| Field | Type | Required | Description |
|---|---|---|---|
| `first_name` | string | ❌ | First name |
| `last_name` | string | ❌ | Last name |
| `phone_number` | string | ❌ | Phone number in any format |
| `personal_id_number` | string | ❌ | Personal identity number issued by the state |

```bash
curl -X PATCH https://api.tenbytecloud.com/v1/user-resource/user/profile \
  -H "apikey: <YOUR_API_KEY>" \
  -d "first_name=Cloudia&last_name=Iaas&phone_number=+98765"
```

---

## Example Requests

```javascript
const BASE_URL = "https://api.tenbytecloud.com/v1";
const API_KEY = process.env.TENBYTE_API_KEY;

const response = await fetch(`${BASE_URL}/user-resource/vm/list`, {
  headers: { "apikey": API_KEY }
});
const data = await response.json();
```

```python
import requests
import os

BASE_URL = "https://api.tenbytecloud.com/v1"
headers = { "apikey": os.environ["TENBYTE_API_KEY"] }

response = requests.get(f"{BASE_URL}/user-resource/vm/list", headers=headers)
data = response.json()
```

---

## Error Responses

| Status | Meaning |
|---|---|
| `401 Unauthorized` | Missing or invalid API token |
| `403 Forbidden` | Token is valid but lacks permission (e.g. restricted to another billing account) |
| `409 Conflict` | Resource already exists (e.g. duplicate SSH key name) |
| `429 Too Many Requests` | Rate limit exceeded — back off and retry |

---

## Security Best Practices

- **Never expose API tokens in client-side code** (browsers, mobile apps). All Cloud API calls must originate from a server environment.
- Store tokens in environment variables: `TENBYTE_API_KEY=...`
- Use **restricted tokens** bound to a single billing account to limit blast radius. With a restricted token, `billing_account_id` can be omitted on create operations.
- Create separate tokens per environment (development, staging, production) so you can revoke one without affecting others.
- Rotate tokens immediately if compromised, then delete the old token with `DELETE /user-resource/token`.
