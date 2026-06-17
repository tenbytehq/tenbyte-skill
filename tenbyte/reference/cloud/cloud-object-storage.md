# Cloud Object Storage

Tenbyte Cloud Object Storage is an S3-compatible service. You manage buckets and access keys through the Tenbyte Cloud API, then use any S3-compatible client or SDK (AWS CLI, boto3, MinIO client, etc.) to read and write objects using the S3 endpoint and your S3 access/secret key pair.

The Cloud API is used for *management* (creating buckets, issuing keys). Actual object uploads/downloads go directly to the S3 endpoint returned by `GET /storage/api/s3` and are authenticated with S3 access keys, **not** the `apikey` header.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/storage/api/s3` | Get the S3 API endpoint URL |
| PUT | `/storage/bucket` | Create a bucket |
| PATCH | `/storage/bucket` | Modify a bucket's billing account |
| DELETE | `/storage/bucket` | Delete a bucket |
| GET | `/storage/bucket` | Get bucket information |
| GET | `/storage/bucket/list` | List buckets |
| GET | `/storage/user` | Get the S3 user (and credentials) |
| GET | `/storage/user/keys` | List S3 access keys |
| POST | `/storage/user/keys` | Generate a new S3 key pair |
| DELETE | `/storage/user/keys` | Delete an S3 key |

---

## S3-Compatible Access

Object data is accessed over the S3 protocol, not the Cloud REST API:

1. Call `GET /storage/api/s3` to obtain the S3 endpoint URL.
2. Call `GET /storage/user` (or `GET /storage/user/keys`) to obtain an access key / secret key pair. An S3 user and an initial key pair are generated automatically the first time you call `GET /storage/user`.
3. Configure your S3 client with the endpoint, access key, and secret key. Buckets created via `PUT /storage/bucket` are then visible to that client.

---

## Get S3 API Info

```http
GET /storage/api/s3
```

Returns the S3-compatible endpoint URL to point your S3 client at.

### Example
```bash
curl https://api.tenbytecloud.com/v1/storage/api/s3 \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{ "url": "https://s3.tenbytecloud.com:8080/" }
```

---

## Create Bucket

```http
PUT /storage/bucket
```

Creates an S3 object storage bucket. Bucket names must be globally unique across all users and conform to S3 bucket naming rules. The body is form-encoded.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Bucket name (S3 naming rules apply) |
| `billing_account_id` | integer | ❌ | Required if using a global API token |

### Example
```bash
curl -X PUT https://api.tenbytecloud.com/v1/storage/bucket \
  -H "apikey: <YOUR_API_KEY>" \
  -d "name=pang1"
```

### Response
```json
{ "name": "pang1", "size_bytes": 0, "billing_account_id": 129093, "num_objects": 0 }
```

---

## Modify Bucket

```http
PATCH /storage/bucket
```

Changes the billing account a bucket is assigned to. The body is form-encoded.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Defines which bucket to modify |
| `billing_account_id` | integer | ✅ | ID of the target billing account |

### Example
```bash
curl -X PATCH https://api.tenbytecloud.com/v1/storage/bucket \
  -H "apikey: <YOUR_API_KEY>" \
  -d "name=pang1" \
  -d "billing_account_id=129072"
```

### Response
```json
{ "name": "pang1", "billing_account_id": 129072 }
```

---

## Get Bucket

```http
GET /storage/bucket
```

Returns information about a single bucket.

### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Defines which bucket to retrieve |

### Example
```bash
curl "https://api.tenbytecloud.com/v1/storage/bucket?name=pang1" \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{ "name": "pang1", "num_objects": 5, "size_bytes": 3189211059 }
```

---

## List Buckets

```http
GET /storage/bucket/list
```

Lists the user's buckets, optionally filtered by billing account.

### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `billing_account_id` | integer | ❌ | If set, only buckets on this billing account are returned |

### Example
```bash
curl https://api.tenbytecloud.com/v1/storage/bucket/list \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
[
  { "name": "pang1", "num_objects": 5, "size_bytes": 3189211059 }
]
```

---

## Delete Bucket

```http
DELETE /storage/bucket
```

Deletes a bucket. Only **empty** buckets can be deleted via this API. Returns `204 No Content`.

### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Defines which bucket to delete |

### Example
```bash
curl -X DELETE "https://api.tenbytecloud.com/v1/storage/bucket?name=pang1" \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Get S3 User

```http
GET /storage/user
```

Returns the S3 user info, including access and secret keys. The user and an initial key pair are generated automatically if they do not exist yet.

### Example
```bash
curl https://api.tenbytecloud.com/v1/storage/user \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{
  "displayName": "user+test@example.com",
  "email": "",
  "maxBuckets": 1000,
  "s3Credentials": [
    { "accessKey": "ES1R...1N", "secretKey": "bwtl...LU", "userId": "user+test@example.com" }
  ]
}
```

---

## List S3 Keys

```http
GET /storage/user/keys
```

Returns all of the user's S3 key pairs.

### Example
```bash
curl https://api.tenbytecloud.com/v1/storage/user/keys \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
[
  { "accessKey": "ES1R...1N", "secretKey": "bwtl...LU", "userId": "user+test@example.com" }
]
```

---

## Generate S3 Key

```http
POST /storage/user/keys
```

Generates a new S3 access/secret key pair. Returns the full list of keys, including the newly created one. No request body is required.

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/storage/user/keys \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
[
  { "accessKey": "44PW...BC", "secretKey": "etxH...O1", "userId": "user+test@example.com" }
]
```

---

## Delete S3 Key

```http
DELETE /storage/user/keys
```

Deletes a specific S3 key by its access key. The body is form-encoded.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `access_key` | string | ✅ | Defines which key to delete |

### Example
```bash
curl -X DELETE https://api.tenbytecloud.com/v1/storage/user/keys \
  -H "apikey: <YOUR_API_KEY>" \
  -d "access_key=ES1R...1N"
```

---

## Important Notes

- Object reads/writes use the **S3 protocol** against the endpoint from `GET /storage/api/s3`, authenticated with an S3 access/secret key — not the `apikey` header used by the management API.
- Bucket names are **globally unique** across all users and must follow S3 bucket naming rules.
- Only **empty** buckets can be deleted through `DELETE /storage/bucket`.
- The first call to `GET /storage/user` provisions the S3 user and an initial key pair automatically.
- You can hold multiple S3 key pairs at once — use `POST /storage/user/keys` to rotate keys and `DELETE /storage/user/keys` to revoke an old one.
- `billing_account_id` is required when creating a bucket with a global (unrestricted) API token.
