# Vidinfra Libraries

A library is the top-level resource in Vidinfra. It is a container for videos, folders, transcoding profiles, player themes, and security settings, and is provisioned with its own CDN distribution for delivery.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/libraries` | List all libraries |
| POST | `/libraries` | Create a library |
| GET | `/libraries/{libraryId}` | Get library details |
| PUT | `/libraries/{libraryId}` | Update a library |
| DELETE | `/libraries/{libraryId}` | Delete a library |
| GET | `/libraries/{libraryId}/metrics` | Get library usage metrics |

---

## List Libraries

```http
GET /libraries
```

Returns a paginated list of libraries. Supports filtering and sorting.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `page` | integer | Page number (default: 1) |
| `limit` | integer | Items per page |
| `filter[name][eq]` | string | Filter by exact library name |
| `filter[distribution_id][eq]` | string | Filter by CDN distribution ID |
| `filter[status]` | string | Filter by status (e.g. `provisioning`, `active`) |
| `sort` | string | Sort field, prefix `-` for descending |

### Example
```bash
curl "https://api.tenbyte.io/v1/vidinfra/libraries?filter[status]=active&sort=-created_at" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "Libraries Fetched Successfully",
  "data": [
    {
      "id": "5f6d1de8-6499-4bb0-8d9c-13cecf79752a",
      "name": "Product Launch Videos",
      "usage_type": "marketing",
      "description": "Videos for product launches and announcements.",
      "default_privacy": "unlisted",
      "status": "provisioning",
      "region": "us-east-1",
      "distribution_id": "00000000-0000-0000-0000-000000000000",
      "organization_id": "677826f5-1aea-4cba-8973-043cdbc60f35",
      "created_at": "2025-10-09T10:56:43.735141Z",
      "updated_at": "2025-10-09T10:56:43.735141Z"
    }
  ],
  "meta": {
    "links": {
      "self": "/libraries/?limit=20&page=1",
      "first": "/libraries/?limit=20&page=1",
      "last": "/libraries/?limit=20&page=1"
    },
    "pagination": { "page": 1, "page_size": 20, "total": 2, "total_pages": 1 }
  }
}
```

---

## Create Library

```http
POST /libraries
```

Creates a new library. The fields `name`, `region`, and `usage_type` are required.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Display name of the library |
| `region` | string | ✅ | Deployment region / storage zone (e.g. `us-east-1`) |
| `usage_type` | string | ✅ | Defines how the library will be used (e.g. `marketing`) |
| `description` | string | ❌ | Short summary of what this library is used for |
| `default_privacy` | string | ❌ | Default privacy mode for uploaded assets (e.g. `unlisted`) |
| `tags` | string[] | ❌ | Labels to categorize and filter libraries |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Product Launch Videos",
    "region": "us-east-1",
    "usage_type": "marketing",
    "description": "Videos for product launches and announcements.",
    "default_privacy": "unlisted",
    "tags": ["product", "launch", "marketing"]
  }'
```

### Response
```json
{
  "success": true,
  "message": "Library Created Successfully",
  "data": {
    "id": "ab0507fa-3020-4cfa-8f6a-a5864e65f06c",
    "name": "Product Launch Videos",
    "region": "us-east-1",
    "usage_type": "marketing",
    "description": "Videos for product launches and announcements.",
    "default_privacy": "unlisted",
    "tags": ["product", "launch", "marketing"],
    "status": "provisioning",
    "distribution_id": "00000000-0000-0000-0000-000000000000",
    "organization_id": "677826f5-1aea-4cba-8973-043cdbc60f35",
    "security": {
      "whitelist_referrer_policy": null,
      "black_country_policy": null
    },
    "created_by": "2fa3fe27-ffcd-470b-becf-83f6f22a93ab",
    "updated_by": null,
    "created_at": "2025-10-16T10:28:09.121621765+06:00",
    "updated_at": "2025-10-16T10:28:09.121621765+06:00"
  }
}
```

---

## Get Library Details

```http
GET /libraries/{libraryId}
```

Returns full details for a single library.

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/7eb23480-76fc-4103-93db-52c0f0763839 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "Library Fetched Successfully",
  "data": {
    "id": "7eb23480-76fc-4103-93db-52c0f0763839",
    "name": "Product Launch Videos",
    "usage_type": "marketing",
    "description": "Videos for product launches and announcements.",
    "default_privacy": "unlisted",
    "status": "provisioning",
    "region": "us-east-1",
    "distribution_id": "efe055d2-f4f5-41cf-8068-a6454016c0ea",
    "organization_id": "677826f5-1aea-4cba-8973-043cdbc60f35",
    "created_by": "2fa3fe27-ffcd-470b-becf-83f6f22a93ab",
    "updated_by": null,
    "created_at": "2025-10-09T10:58:08.346044Z",
    "updated_at": "2025-10-09T10:58:09.093656Z"
  }
}
```

---

## Update Library

```http
PUT /libraries/{libraryId}
```

Updates an existing library. The `description` field is required in the request body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `description` | string | ✅ | Short summary of what this library is used for |
| `name` | string | ❌ | Display name of the library |
| `region` | string | ❌ | Deployment region / storage zone |
| `usage_type` | string | ❌ | Defines how the library will be used |
| `default_privacy` | string | ❌ | Default privacy mode for uploaded assets |
| `tags` | string[] | ❌ | Labels to categorize and filter libraries |

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/7eb23480-76fc-4103-93db-52c0f0763839 \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Product Launch Videos 2026",
    "description": "Updated launch and announcement videos.",
    "default_privacy": "unlisted",
    "tags": ["product", "launch"]
  }'
```

---

## Delete Library

```http
DELETE /libraries/{libraryId}
```

Permanently deletes a library and all of its videos, folders, transcoding profiles, and player themes. This action is irreversible.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/7eb23480-76fc-4103-93db-52c0f0763839 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Get Library Metrics

```http
GET /libraries/{libraryId}/metrics
```

Returns usage and delivery metrics for the library (storage, bandwidth, encoding, and view counts).

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/7eb23480-76fc-4103-93db-52c0f0763839/metrics \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Important Notes

- `name`, `region`, and `usage_type` are required when creating a library; `description` is required when updating.
- A new library starts in `provisioning` status and receives a CDN `distribution_id` (initially the zero UUID until provisioning completes).
- `region` determines where content is stored and served from and should be treated as fixed for the life of the library.
- Deleting a library cascades to every resource inside it and cannot be undone.
