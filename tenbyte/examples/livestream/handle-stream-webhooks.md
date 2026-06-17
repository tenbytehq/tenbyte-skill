# Handle Stream Status Webhooks in Node.js

This walkthrough builds a Node.js/Express endpoint that receives transcoder status callbacks, verifies the `X-Webhook-Secret` header, and reacts to stream transitions (live, errored, etc.). Use it to drive dashboards, alerting, or to flip your player UI to "live" automatically.

## Prerequisites

- Node.js 18+ and `express` installed (`npm i express`).
- The shared webhook secret, stored as an environment variable `WEBHOOK_SECRET`.
- A publicly reachable HTTPS URL (use a tunnel like ngrok for local testing).

> The transcoder callback (`POST /webhooks/transcoder`) authenticates with `X-Webhook-Secret`, not an API key or JWT. Your receiver must validate this header.

---

## Step 1 — Understand the payload

Each callback has this shape (see `reference/livestream/livestream-webhooks.md`):

```json
{
  "event": "stream.status.live",
  "stream_id": "0000cf2e-ae90-46bc-b119-f5f626258434",
  "status": "live",
  "previous_status": "starting",
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "timestamp": "2026-04-16T12:00:00Z",
  "details": { "reason": "first_keyframe_received", "node_id": "worker-01" }
}
```

`status` is one of `idle`, `starting`, `live`, `reconnecting`, `stopping`, `errored`. `previous_status`, `session_id`, and `details` may be absent or null.

---

## Step 2 — Build the Express receiver

```javascript
import express from "express";
import crypto from "node:crypto";

const app = express();
app.use(express.json());

const WEBHOOK_SECRET = process.env.WEBHOOK_SECRET;

// Constant-time comparison to avoid timing attacks.
function validSecret(provided) {
  if (!provided) return false;
  const a = Buffer.from(provided);
  const b = Buffer.from(WEBHOOK_SECRET);
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}

app.post("/webhooks/transcoder", (req, res) => {
  // 1. Authenticate via the shared secret header.
  if (!validSecret(req.get("X-Webhook-Secret"))) {
    return res.status(401).json({ success: false, code: "UNAUTHORIZED" });
  }

  const { event, stream_id, status, previous_status, timestamp, details } = req.body;

  // 2. Basic validation of required fields.
  if (!event || !stream_id || !status || !timestamp) {
    return res.status(422).json({ success: false, code: "VALIDATION_ERROR" });
  }

  // 3. Respond fast; do heavy work asynchronously.
  res.status(200).json({ received: true });

  // 4. React to the transition.
  handleEvent({ event, stream_id, status, previous_status, timestamp, details })
    .catch((err) => console.error("webhook handler failed:", err));
});

async function handleEvent({ stream_id, status, previous_status, details }) {
  switch (status) {
    case "live":
      console.log(`Stream ${stream_id} is LIVE (was ${previous_status})`);
      // e.g. mark the channel live in your DB, notify viewers
      break;
    case "errored":
      console.error(`Stream ${stream_id} ERRORED:`, details?.error ?? details?.reason);
      // e.g. page on-call, attempt a restart
      break;
    case "reconnecting":
      console.warn(`Stream ${stream_id} reconnecting…`);
      break;
    case "idle":
    case "stopping":
      console.log(`Stream ${stream_id} ended (${status})`);
      break;
    default:
      console.log(`Stream ${stream_id} → ${status}`);
  }
}

app.listen(3000, () => console.log("Webhook receiver on :3000"));
```

---

## Step 3 — Deduplicate deliveries

Webhook delivery is at-least-once, so the same transition may arrive more than once. Deduplicate on a stable key:

```javascript
const seen = new Set(); // use Redis/DB in production

function dedupeKey({ stream_id, event, timestamp }) {
  return `${stream_id}:${event}:${timestamp}`;
}

// inside handleEvent:
const key = dedupeKey(payload);
if (seen.has(key)) return;       // already processed
seen.add(key);
```

---

## Step 4 — Test it

Send a sample payload locally:

```bash
curl -X POST http://localhost:3000/webhooks/transcoder \
  -H "X-Webhook-Secret: $WEBHOOK_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "event": "stream.status.live",
    "stream_id": "0000cf2e-ae90-46bc-b119-f5f626258434",
    "status": "live",
    "previous_status": "starting",
    "timestamp": "2026-04-16T12:00:00Z",
    "details": { "reason": "first_keyframe_received", "node_id": "worker-01" }
  }'
```

Expected response:

```json
{ "received": true }
```

A request with a missing or wrong `X-Webhook-Secret` returns `401`.

---

## Notes

- Always verify `X-Webhook-Secret` with a constant-time comparison before trusting the payload.
- Return `2xx` quickly — long handlers risk timeouts and redelivery. Offload work to a queue.
- Handle absent/null `previous_status`, `session_id`, and `details`.
- Set the stream's `webhook_url` at creation so Tenbyte forwards signed events to this endpoint.
- An unknown `stream_id` (e.g. a deleted stream) yields a `404` from the Tenbyte side; your own handler should ignore events for streams you no longer track.

## Next steps

- Webhook field reference: `reference/livestream/livestream-webhooks.md`
- Auto-update the player on `live`: `examples/livestream/playback-live-stream.md`
