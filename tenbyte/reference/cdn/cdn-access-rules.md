# CDN Access Rules

Access rules restrict who can access content served by a distribution. A rule matches request paths by `prefix` or `regex` and can combine country, IP, referrer, and token-based access controls.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/distributions/{distributionID}/access-rules` | List access rules for a distribution |
| POST | `/distributions/{distributionID}/access-rules` | Create an access rule |
| PUT | `/distributions/{distributionID}/access-rules/{accessRuleID}` | Update an access rule |
| DELETE | `/distributions/{distributionID}/access-rules/{accessRuleID}` | Delete an access rule |

---

## Access Control Types

Each access rule's `config` may contain up to four independent controls. Each control has an `enabled` flag, a `values` array, and (except `token_access`) an `action` of `allow` or `deny`.

| Control | Purpose | `values` format |
|---|---|---|
| `country_access` | Allow or deny by visitor country | ISO 3166-1 alpha-2 codes (e.g. `CN`, `JP`) |
| `ip_access` | Allow or deny by IP / subnet | CIDR notation (e.g. `113.11.48.0/20`) |
| `referrer_access` | Allow or deny by HTTP `Referer` | Hostnames or referrer patterns |
| `token_access` | Require signed access tokens | Token secret values (no `action`) |

### Actions

| Action | Effect |
|---|---|
| `allow` | Only the listed values are permitted; everything else is denied |
| `deny` | The listed values are blocked; everything else is permitted |

---

## Match Pattern Rules

The `match_pattern` field determines which request paths the rule applies to:

- Must start with `/`.
- Cannot start with `*`.
- `/*` matches all paths on the distribution.
- No spaces are allowed in the pattern.

### IP Value Rules

IP entries in `ip_access.values` must include a CIDR subnet:

- `/32` targets a single IP address (e.g. `203.0.113.10/32`).
- A smaller prefix targets a range (e.g. `/24` covers 256 addresses, `113.11.48.0/20` covers a larger block).

---

## List Access Rules

```http
GET /distributions/{distributionID}/access-rules
```

Returns all access rules configured for the distribution.

### Example
```bash
curl https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "data": [
    {
      "id": "b8d2f1a4-9c3e-4f7a-8b21-0d5e6f7a8b9c",
      "name": "block country",
      "match_type": "regex",
      "match_pattern": "/(login|offer)",
      "config": {
        "ip_access": {
          "enabled": true,
          "values": ["113.11.48.0/20"],
          "action": "deny"
        }
      }
    }
  ],
  "message": "Request processed successfully."
}
```

---

## Create Access Rule

```http
POST /distributions/{distributionID}/access-rules
```

Creates a new access rule for the distribution.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Human-readable name for the rule |
| `match_type` | string | ✅ | `prefix` or `regex` |
| `match_pattern` | string | ✅ | Path pattern the rule applies to (see Match Pattern Rules) |
| `config` | object | ✅ | One or more access controls |

### Config Object Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `country_access` | object | ✅ | Country allow/deny control |
| `ip_access` | object | ✅ | IP/CIDR allow/deny control |
| `referrer_access` | object | ✅ | Referrer allow/deny control |
| `token_access` | object | ✅ | Signed-token access control |

### Control Object Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | ✅ | Whether this control is active |
| `values` | array | ✅ | List of countries, CIDRs, referrers, or tokens |
| `action` | string | ✅ (except `token_access`) | `allow` or `deny` |

### Example — Deny an IP range on login paths
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "block ip range",
    "match_type": "regex",
    "match_pattern": "/(login|offer)",
    "config": {
      "country_access": { "enabled": false, "values": [], "action": "deny" },
      "ip_access": {
        "enabled": true,
        "values": ["113.11.48.0/20"],
        "action": "deny"
      },
      "referrer_access": { "enabled": false, "values": [], "action": "allow" },
      "token_access": { "enabled": false, "values": [] }
    }
  }'
```

---

## Update Access Rule

```http
PUT /distributions/{distributionID}/access-rules/{accessRuleID}
```

Replaces the configuration of an existing access rule. Include all fields.

### Example — Allow only CN and JP
```bash
curl -X PUT https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules/b8d2f1a4-9c3e-4f7a-8b21-0d5e6f7a8b9c \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "allow CN JP",
    "match_type": "regex",
    "match_pattern": "/",
    "config": {
      "country_access": {
        "enabled": true,
        "values": ["CN", "JP"],
        "action": "allow"
      },
      "ip_access": { "enabled": false, "values": [], "action": "deny" },
      "referrer_access": { "enabled": false, "values": [], "action": "allow" },
      "token_access": { "enabled": false, "values": [] }
    }
  }'
```

---

## Delete Access Rule

```http
DELETE /distributions/{distributionID}/access-rules/{accessRuleID}
```

Permanently removes an access rule. Access is no longer restricted by this rule.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules/b8d2f1a4-9c3e-4f7a-8b21-0d5e6f7a8b9c \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Important Notes

- `match_pattern` must start with `/`, cannot start with `*`, contains no spaces, and `/*` matches all paths.
- IP values require a CIDR subnet: `/32` for a single address, a smaller prefix (e.g. `/24`) for a range.
- With `action: allow`, only the listed values are permitted and all others are denied; with `action: deny`, only the listed values are blocked.
- A control with `enabled: false` is ignored regardless of its `values`.
- `token_access` has no `action` — enabling it requires every request to carry a valid signed token.
- `PUT` is a full replace — include all four controls in `config` to avoid unintentionally clearing them.
