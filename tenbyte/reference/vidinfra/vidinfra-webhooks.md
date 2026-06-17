# Vidinfra Webhooks

Webhooks let Vidinfra notify your systems when events occur in a library — for example when a video is created or when transcoding completes. You register webhook endpoints (destination URLs) per library, subscribe each to a set of event types, and Vidinfra delivers signed event payloads to them. Each attempt to deliver an event is recorded as a delivery, which you can inspect or retry. Vidinfra also exposes an inbound endpoint that the transcoding pipeline calls back to.

## Base URL

```
https://api.tenbyte.io/v1/vidinfra
```

All Vidinfra API endpoints are relative to this base URL. Every request must include the `X-API-Key` header.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/libraries/{libraryId}/webhooks/endpoints` | Create a webhook endpoint |
| GET | `/libraries/{libraryId}/webhooks/endpoints` | List webhook endpoints |
| GET | `/libraries/{libraryId}/webhooks/endpoints/{endpointId}` | Get a webhook endpoint |
| PUT | `/libraries/{libraryId}/webhooks/endpoints/{endpointId}` | Update a webhook endpoint |
| DELETE | `/libraries/{libraryId}/webhooks/endpoints/{endpointId}` | Delete a webhook endpoint |
| GET | `/libraries/{libraryId}/webhooks/{endpointId}/events` | List deliveries for an endpoint |
| GET | `/libraries/{libraryId}/webhooks/{endpointId}/events/{deliveryId}` | Get a single delivery |
| POST | `/libraries/{libraryId}/webhooks/{endpointId}/events/{deliveryId}` | Retry a delivery |
| POST | `/webhooks/transcoding/vidinfra` | Inbound transcoding callback |

---

## Create Webhook Endpoint

```http
POST /libraries/{libraryId}/webhooks/endpoints
```

Registers a new destination URL to receive webhook events for a library.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✅ | The destination URL where webhook events will be sent |
| `name` | string | ✅ | A descriptive name for the endpoint, used for identification |
| `events` | array | ✅ | Event types that trigger this webhook (e.g. `video.created`, `transcoding.completed`) |
| `secret` | string | ❌ | Optional secret key used to sign webhook payloads for verification |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/endpoints \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/hooks/vidinfra",
    "name": "Production hook",
    "events": ["video.created", "transcoding.completed"],
    "secret": "whsec_8f2c9a1b4d6e"
  }'
```

### Response
```json
{
  "data": {
    "id": "7e6d5c4b-3a2f-4b1c-9d8e-0a1b2c3d4e5f",
    "library_id": "4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f",
    "organization_id": "0b1c2d3e-4f5a-4b6c-8d9e-1a2b3c4d5e6f",
    "name": "Production hook",
    "url": "https://example.com/hooks/vidinfra",
    "events": ["video.created", "transcoding.completed"],
    "headers": "",
    "is_active": true,
    "created_by": "user-123",
    "updated_by": "user-123",
    "created_at": "2026-06-14T08:00:00Z",
    "updated_at": "2026-06-14T08:00:00Z"
  },
  "message": "Webhook endpoint created successfully",
  "success": true
}
```

---

## List Webhook Endpoints

```http
GET /libraries/{libraryId}/webhooks/endpoints
```

Returns a paginated list of webhook endpoints registered for a library.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `page` | string | Page number |
| `limit` | string | Items per page |
| `sort` | string | Sort field, prefix `-` for descending |

### Example
```bash
curl "https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/endpoints?page=1&limit=15" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "data": [
    {
      "id": "7e6d5c4b-3a2f-4b1c-9d8e-0a1b2c3d4e5f",
      "library_id": "4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f",
      "name": "Production hook",
      "url": "https://example.com/hooks/vidinfra",
      "events": ["video.created", "transcoding.completed"],
      "is_active": true,
      "created_at": "2026-06-14T08:00:00Z",
      "updated_at": "2026-06-14T08:00:00Z"
    }
  ],
  "meta": {
    "links": {
      "self": "/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/endpoints?page=1",
      "first": "/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/endpoints?page=1",
      "last": "/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/endpoints?page=1"
    },
    "pagination": { "page": 1, "page_size": 15, "total": 1, "total_pages": 1 }
  },
  "message": "Webhook endpoints retrieved successfully",
  "success": true
}
```

---

## Get Webhook Endpoint

```http
GET /libraries/{libraryId}/webhooks/endpoints/{endpointId}
```

Returns a single webhook endpoint by ID.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `endpointId` | string | ✅ | Unique identifier of the targeted endpoint resource |

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/endpoints/7e6d5c4b-3a2f-4b1c-9d8e-0a1b2c3d4e5f \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Update Webhook Endpoint

```http
PUT /libraries/{libraryId}/webhooks/endpoints/{endpointId}
```

Replaces a webhook endpoint's configuration. All required fields must be included.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✅ | The destination URL where webhook events will be sent |
| `name` | string | ✅ | A descriptive name for the endpoint |
| `events` | array | ✅ | Event types that trigger this webhook |
| `secret` | string | ❌ | Optional secret key used to sign webhook payloads |

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/endpoints/7e6d5c4b-3a2f-4b1c-9d8e-0a1b2c3d4e5f \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/hooks/vidinfra-v2",
    "name": "Production hook",
    "events": ["transcoding.completed"]
  }'
```

---

## Delete Webhook Endpoint

```http
DELETE /libraries/{libraryId}/webhooks/endpoints/{endpointId}
```

Removes a webhook endpoint. No further events will be delivered to its URL.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/endpoints/7e6d5c4b-3a2f-4b1c-9d8e-0a1b2c3d4e5f \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "message": "Webhook endpoint deleted successfully",
  "success": true
}
```

---

## List Deliveries

```http
GET /libraries/{libraryId}/webhooks/{endpointId}/events
```

Returns the delivery records (event delivery attempts) for a given endpoint. Note the path segment is `webhooks/{endpointId}/events`, not `webhooks/endpoints/{endpointId}`.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `page` | string | Page number |
| `limit` | string | Items per page |
| `endpoint_url` | string | Filter deliveries by destination URL |

### Example
```bash
curl "https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/7e6d5c4b-3a2f-4b1c-9d8e-0a1b2c3d4e5f/events" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "data": [
    {
      "id": "d1e2f3a4-b5c6-4d7e-8f9a-0b1c2d3e4f5a",
      "webhook_endpoint_id": "7e6d5c4b-3a2f-4b1c-9d8e-0a1b2c3d4e5f",
      "video_id": "9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
      "library_id": "4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f",
      "created_at": "2026-06-14T08:20:00Z",
      "next_retry_at": null,
      "payload": {
        "event": "transcoding.completed",
        "payload": {
          "status": "completed",
          "duration": 612,
          "video_id": "9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
          "manifest_url": "https://cdn.tenbyte.io/9c8b7a6d/master.m3u8",
          "thumbnail_url": "https://cdn.tenbyte.io/9c8b7a6d/thumbnail.jpg",
          "direct_play_url": "https://cdn.tenbyte.io/9c8b7a6d/play",
          "thumbnail_count": 10,
          "formatted_duration": "00:10:12"
        }
      }
    }
  ]
}
```

---

## Get a Single Delivery

```http
GET /libraries/{libraryId}/webhooks/{endpointId}/events/{deliveryId}
```

Returns a single delivery record, including its payload and delivery state.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |
| `endpointId` | string | ✅ | Unique identifier of the endpoint |
| `deliveryId` | string | ✅ | Unique identifier of the targeted webhook delivery resource |

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/7e6d5c4b-3a2f-4b1c-9d8e-0a1b2c3d4e5f/events/d1e2f3a4-b5c6-4d7e-8f9a-0b1c2d3e4f5a \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Retry a Delivery

```http
POST /libraries/{libraryId}/webhooks/{endpointId}/events/{deliveryId}
```

Re-attempts delivery of a previously failed (or any) webhook event to its endpoint. Useful when your receiver was temporarily unavailable.

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/webhooks/7e6d5c4b-3a2f-4b1c-9d8e-0a1b2c3d4e5f/events/d1e2f3a4-b5c6-4d7e-8f9a-0b1c2d3e4f5a \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Inbound Transcoding Callback

```http
POST /webhooks/transcoding/vidinfra
```

This endpoint is called **by the Vidinfra transcoding pipeline** to report a video's transcoding status. It is not scoped to a library and is documented here for reference — you typically do not call it yourself.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `video_id` | string | ❌ | Unique identifier of the video being transcoded |
| `id` | string | ❌ | Unique identifier of the transcoding job or process |
| `status` | string | ❌ | Current status (e.g. `queued`, `processing`, `completed`, `failed`) |
| `duration` | integer | ❌ | Total duration of the transcoded video in seconds |
| `size` | integer | ❌ | Size of the final transcoded video file in bytes |
| `raw_size` | integer | ❌ | Size of the original source file in bytes before transcoding |

### Example payload
```json
{
  "video_id": "9c8b7a6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
  "id": "job-5f6a7b8c",
  "status": "completed",
  "duration": 612,
  "size": 184320000,
  "raw_size": 524288000
}
```

### Response
```json
{
  "message": "Accepted"
}
```

---

## Important Notes

- Endpoint management uses `/webhooks/endpoints/...`, while delivery (event) operations use `/webhooks/{endpointId}/events/...` — the path shapes differ.
- Set a `secret` when creating an endpoint so you can verify the signature of incoming payloads.
- `PUT` on an endpoint is a full replace — include `url`, `name`, and `events` every time.
- Retrying a delivery re-sends the same payload; make your receiver idempotent to handle duplicates safely.
- The inbound `/webhooks/transcoding/vidinfra` endpoint is invoked by the transcoding service and returns `202 Accepted`.
