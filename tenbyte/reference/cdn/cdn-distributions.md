# CDN Distributions

A distribution is the top-level resource in Tenbyte CDN. It maps a domain to an origin server and holds all configuration for caching, SSL, access control, and headers.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/distributions` | List all distributions |
| POST | `/distributions` | Create a distribution |
| GET | `/distributions/{distributionID}` | Get distribution details |
| PUT | `/distributions/{distributionID}` | Update a distribution (full replace) |
| PATCH | `/distributions/{distributionID}` | Patch distribution fields |
| DELETE | `/distributions/{distributionID}` | Delete a distribution |
| PATCH | `/distributions/{distributionID}/toggle-webp` | Toggle WebP image optimization |
| PATCH | `/distributions/{distributionID}/revoke-ssl` | Revoke SSL (custom domains only) |
| POST | `/distributions/{distributionID}/validate-cname` | Validate CNAME DNS record |
| POST | `/distributions/{distributionID}/validate-acme-challenge` | Validate ACME DNS challenge |

---

## List Distributions

```http
GET /distributions
```

Returns a paginated list of distributions. Supports filtering and sorting.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `page` | integer | Page number (default: 1) |
| `limit` | integer | Items per page (default: 15, max: 50) |
| `filter[field][operator]` | string | Filter by field and operator |
| `sort` | string | Sort field, prefix `-` for descending |

### Example
```bash
curl "https://api.tenbyte.io/v1/cdn/distributions?filter[status][eq]=active&sort=-created_at" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "id": "c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8",
      "name": "my-cdn",
      "domain": "tb-abc123.tenbytecdn.com",
      "cname": null,
      "domain_type": "system",
      "status": "active",
      "cache_strategy": "vod",
      "enable_ssl": true,
      "created_at": "2025-08-18T06:04:15Z",
      "updated_at": "2025-08-18T06:04:45Z"
    }
  ]
}
```

---

## Create Distribution

```http
POST /distributions
```

Creates a new CDN distribution.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Human-readable name for the distribution |
| `domain_type` | string | ✅ | `system` (Tenbyte subdomain) or `custom` (your domain) |
| `cname` | string | ✅ for custom | Your custom domain (e.g. `cdn.example.com`) |
| `cache_strategy` | string | ✅ | `vod`, `live`, `static`, or `dynamic` |
| `host_header` | string | ✅ | Host header sent to the origin server |
| `origin` | object | ✅ | Origin server configuration |
| `description` | string | ❌ | Human-readable description |
| `enable_ssl` | boolean | ❌ | Enable SSL/HTTPS (default: true for system domains) |
| `waf_mode` | string | ❌ | WAAP / Web Application Firewall mode: `disabled`, `monitoring`, or `protection` (default: `disabled`) |

### Origin Object Fields
| Field | Type | Description |
|---|---|---|
| `name` | string | Descriptive name for the origin |
| `type` | string | `custom` for HTTP/HTTPS origins, `s3` for S3-compatible storage |
| `endpoint` | string | Origin URL (for `custom` type) |
| `bucket` | string | S3 bucket name (for `s3` type) |
| `region` | string | S3 region (for `s3` type) |
| `access_key` | string | S3 access key (for `s3` type) |
| `secret_key` | string | S3 secret key (for `s3` type) |
| `endpoint` | string | Custom S3 endpoint (for `s3` type) |

### Example — System domain with HTTP origin
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-vod-cdn",
    "domain_type": "system",
    "cache_strategy": "vod",
    "host_header": "origin.example.com",
    "waf_mode": "disabled",
    "origin": {
      "name": "my-origin",
      "type": "custom",
      "endpoint": "https://origin.example.com"
    }
  }'
```

### Example — Custom domain with S3 origin
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-s3-cdn",
    "domain_type": "custom",
    "cname": "cdn.example.com",
    "cache_strategy": "static",
    "host_header": "cdn.example.com",
    "waf_mode": "protection",
    "origin": {
      "name": "my-s3-origin",
      "type": "s3",
      "bucket": "my-bucket",
      "region": "us-east-1",
      "access_key": "YOUR_ACCESS_KEY",
      "secret_key": "YOUR_SECRET_KEY",
      "endpoint": "https://s3.example.com"
    }
  }'
```

### Response
```json
{
  "success": true,
  "data": {
    "id": "c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8",
    "name": "my-vod-cdn",
    "domain": "tb-abc123.tenbytecdn.com",
    "domain_type": "system",
    "status": "provisioning",
    "cache_strategy": "vod",
    "created_at": "2025-08-18T06:04:15Z"
  }
}
```

---

## Get Distribution Details

```http
GET /distributions/{distributionID}
```

Returns full details for a single distribution including all configuration.

### Example
```bash
curl https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Update Distribution (Full Replace)

```http
PUT /distributions/{distributionID}
```

Replaces all distribution configuration. All required fields must be included.

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8 \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Tenbyte CDN",
    "domain_type": "custom",
    "cname": "cdn.tenbyte.com.my",
    "cache_strategy": "vod",
    "host_header": "cdn.tenbyte.com.my",
    "waf_mode": "monitoring",
    "origin": {
      "name": "tenbyte-origin",
      "type": "custom",
      "endpoint": "https://tenbyte.com.my"
    }
  }'
```

---

## Patch Distribution Fields

```http
PATCH /distributions/{distributionID}
```

Updates specific fields on a distribution without replacing all fields. Commonly used to enable/disable a distribution.

### Example — Disable a distribution
```bash
curl -X PATCH https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8 \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "status": "disabled" }'
```

### Example — Re-enable a distribution
```bash
curl -X PATCH https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8 \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "status": "active" }'
```

---

## Delete Distribution

```http
DELETE /distributions/{distributionID}
```

Permanently deletes a distribution and all its sub-resources (cache rules, access rules, headers).

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Toggle WebP

```http
PATCH /distributions/{distributionID}/toggle-webp
```

Enables or disables automatic WebP conversion for images served through this distribution. When enabled, Tenbyte converts JPEG and PNG images to WebP for browsers that support it.

### Request Body
```json
{ "enable_webp": true }
```

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/toggle-webp \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "enable_webp": true }'
```

---

## Revoke SSL

```http
PATCH /distributions/{distributionID}/revoke-ssl
```

Revokes the SSL certificate assigned to a distribution. Only works for **custom domains** — system domains (`*.tenbytecdn.com`) use shared SSL that cannot be revoked.

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/revoke-ssl \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Validate CNAME

```http
POST /distributions/{distributionID}/validate-cname
```

Checks whether the CNAME DNS record for a custom domain is correctly pointing to the Tenbyte distribution domain. Run this after updating your DNS and before requesting SSL.

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/validate-cname \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Validate ACME DNS Challenge

```http
POST /distributions/{distributionID}/validate-acme-challenge
```

Validates the ACME DNS challenge record required for Let's Encrypt SSL issuance. Run after adding the `_acme-challenge` TXT record to your DNS.

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/validate-acme-challenge \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Important Notes

- After creation, distributions enter `provisioning` state — wait until `active` before testing.
- `PUT` is a full replace — always include all required fields to avoid unintentionally resetting configuration.
- Use `PATCH` with `{ "status": "disabled" }` to temporarily disable a distribution without deleting it.
- Deleting a distribution is irreversible and removes all associated cache rules, access rules, and headers.
- WebP toggle only affects image responses — video and other file types are unaffected.
- `revoke-ssl` returns a `400` error if the distribution uses a system domain or Tenbyte Shared SSL.
- `waf_mode` enables Tenbyte WAAP (Web Application & API Protection): `disabled` (off), `monitoring` (log/detect only, traffic still served), or `protection` (block malicious requests). Defaults to `disabled` when omitted.
- HTTP/HTTPS origins use `type: "custom"` with an `endpoint` URL; S3-compatible origins use `type: "s3"` with `bucket`, `region`, credentials, and `endpoint`.