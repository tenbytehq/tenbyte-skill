# Livestream Webhooks

The transcoder service reports stream status changes to a callback endpoint. When a transition is received, Tenbyte updates the stream status, records an audit event, and dispatches a signed webhook to the customer's configured `webhook_url` (if one is set on the stream).

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/webhooks/transcoder` | Transcoder status callback (internal, secret-authenticated) |

---

## Transcoder Status Callback

```http
POST /webhooks/transcoder
```

Internal endpoint called by the transcoder service when a stream's status changes. It is authenticated via a shared secret in the `X-Webhook-Secret` header — **not** a JWT or API key.

### Authentication
```http
X-Webhook-Secret: <SHARED_SECRET>
```

Requests without a valid secret return `401 Unauthorized`.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `event` | string | ✅ | Event type, e.g. `stream.status.live` |
| `stream_id` | string (uuid) | ✅ | The affected stream |
| `status` | string | ✅ | New status: `idle`, `starting`, `live`, `reconnecting`, `stopping`, `errored` |
| `previous_status` | string | ❌ | Status before the transition |
| `session_id` | string (uuid) | ❌ | Live session identifier (nullable) |
| `timestamp` | string (date-time) | ✅ | When the transition occurred |
| `details` | object | ❌ | Freeform context (nullable) |

### `details` Object
| Field | Type | Description |
|---|---|---|
| `reason` | string | Why the transition happened, e.g. `first_keyframe_received`, `encoder_timeout` |
| `node_id` | string | Transcoder worker node |
| `error` | string | Error message (nullable) |

### Example — Stream went live
```bash
curl -X POST https://api.tenbyte.io/v1/livestream/webhooks/transcoder \
  -H "X-Webhook-Secret: <SHARED_SECRET>" \
  -H "Content-Type: application/json" \
  -d '{
    "event": "stream.status.live",
    "stream_id": "0000cf2e-ae90-46bc-b119-f5f626258434",
    "status": "live",
    "previous_status": "starting",
    "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "timestamp": "2026-04-16T12:00:00Z",
    "details": {
      "reason": "first_keyframe_received",
      "node_id": "worker-01"
    }
  }'
```

### Example — Encoder errored
```json
{
  "event": "stream.status.errored",
  "stream_id": "0000cf2e-ae90-46bc-b119-f5f626258434",
  "status": "errored",
  "previous_status": "live",
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "timestamp": "2026-04-16T12:30:00Z",
  "details": {
    "reason": "encoder_timeout",
    "node_id": "worker-01",
    "error": "connection reset by peer"
  }
}
```

### Response (`200 OK`)
```json
{ "received": true }
```

---

## Customer Webhooks

When a stream has a `webhook_url` set, Tenbyte forwards a signed event to that URL after processing each transcoder callback. Your endpoint should:

1. Verify the request signature / shared secret on the `X-Webhook-Secret` header.
2. Respond quickly with `2xx` — do heavy work asynchronously.
3. Treat delivery as at-least-once and deduplicate on `stream_id` + `timestamp` + `event`.

See the example walkthrough `examples/livestream/handle-stream-webhooks.md` for a Node.js/Express receiver.

---

## Error Responses

| Status | Code | Meaning |
|---|---|---|
| `400 Bad Request` | `BAD_REQUEST` | Malformed JSON payload |
| `401 Unauthorized` | `UNAUTHORIZED` | Missing or invalid `X-Webhook-Secret` |
| `404 Not Found` | `NOT_FOUND` | Referenced `stream_id` does not exist |
| `422 Unprocessable Entity` | `VALIDATION_ERROR` | Payload failed validation |

---

## Important Notes

- The transcoder callback authenticates with `X-Webhook-Secret`, distinct from the `X-API-Key`/Bearer JWT used on all other endpoints.
- `previous_status`, `session_id`, and `details` are optional and may be null — handle their absence.
- A `404` is returned if `stream_id` no longer exists (e.g. the stream was deleted between transitions).
- Always return `200 { "received": true }` promptly; long-running handlers risk timeouts and retries.
