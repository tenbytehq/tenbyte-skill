# CDN SSL Certificates

Tenbyte CDN supports automatic Let's Encrypt SSL and custom (bring-your-own) certificates for custom domains. Certificates can be assigned to or revoked from a distribution. System `*.tenbytecdn.com` domains use shared SSL and require no certificate management.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/certificates` | List SSL certificates |
| POST | `/certificates` | Upload a custom SSL certificate |
| GET | `/certificates/stats` | Get certificate counts by status |
| DELETE | `/certificates/{certificateID}` | Delete a custom certificate |
| POST | `/distributions/{distributionID}/request-ssl` | Request a Let's Encrypt certificate |
| PUT | `/distributions/{distributionID}/certificates/{certificateID}` | Assign a certificate to a distribution |
| PATCH | `/distributions/{distributionID}/revoke-ssl` | Revoke SSL from a distribution |

---

## Certificate Types

| Type | Description |
|---|---|
| `lets_encrypt` | Automatically issued and renewed via Let's Encrypt (ACME). |
| `custom` | A certificate you upload, including private key and chain. |

### Certificate Status

| Status | Meaning |
|---|---|
| `active` | Certificate is valid and in use |
| `provisioning` | Certificate is being issued |
| `suspended` | Certificate is suspended |

---

## List Certificates

```http
GET /certificates
```

Returns a paginated list of certificates. Supports filtering by name, common name, validity, status, and creation date.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `page` | integer | Page number (default: 1) |
| `limit` | integer | Items per page |
| `filter[name][eq]` | string | Filter by certificate name |
| `filter[common_name]` | string | Filter by common name (e.g. `*.gpcdn.net`) |
| `filter[valid_to]` | string | Filter by expiry date |
| `filter[status]` | string | Filter by status (e.g. `active`) |
| `filter[created_at][eq]` | string | Filter by creation date |

### Example
```bash
curl "https://api.tenbyte.io/v1/cdn/certificates?filter[status]=active&limit=10" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Upload Custom Certificate

```http
POST /certificates
```

Uploads a custom SSL certificate, including its private key and the full chain.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Human-readable name for the certificate |
| `certificate` | string | ✅ | PEM-encoded leaf certificate |
| `private_key` | string | ✅ | PEM-encoded private key |
| `chain` | string | ✅ | PEM-encoded intermediate certificate chain |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/certificates \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test",
    "certificate": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----",
    "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----",
    "chain": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
  }'
```

---

## Certificate Stats

```http
GET /certificates/stats
```

Returns the number of certificates in each status.

### Example
```bash
curl https://api.tenbyte.io/v1/cdn/certificates/stats \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "data": {
    "active": 1,
    "provisioning": 1,
    "suspended": 1
  },
  "message": "Certificate stats fetched successfully."
}
```

---

## Delete Certificate

```http
DELETE /certificates/{certificateID}
```

Permanently deletes a custom certificate. The certificate must not be assigned to any active distribution.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/cdn/certificates/12324552-d11e-4bfd-8818-f178b8d241a6 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Request Let's Encrypt SSL

```http
POST /distributions/{distributionID}/request-ssl
```

Requests a Let's Encrypt certificate for a distribution's custom domain. The CNAME and ACME DNS challenge must be validated first (see CDN Distributions). Only works for custom domains.

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/request-ssl \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Assign Certificate to Distribution

```http
PUT /distributions/{distributionID}/certificates/{certificateID}
```

Assigns an existing certificate (custom or issued) to a distribution.

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/certificates/12324552-d11e-4bfd-8818-f178b8d241a6 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Revoke SSL

```http
PATCH /distributions/{distributionID}/revoke-ssl
```

Revokes the SSL certificate assigned to a distribution. Only works for custom domains — system domains use shared SSL that cannot be revoked.

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/revoke-ssl \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Important Notes

- SSL operations only apply to **custom domains**. System `*.tenbytecdn.com` domains use shared SSL automatically — no certificate management is needed.
- Before requesting Let's Encrypt SSL, validate the CNAME (`POST /distributions/{id}/validate-cname`) and the ACME DNS challenge (`POST /distributions/{id}/validate-acme-challenge`).
- Custom certificate uploads must include the leaf certificate, private key, and full intermediate chain in PEM format.
- A certificate assigned to a distribution cannot be deleted until it is revoked or reassigned.
- `revoke-ssl` returns a `400` error if the distribution uses a system domain or shared SSL.
