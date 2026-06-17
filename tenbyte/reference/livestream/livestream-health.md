# Livestream Health

The Livestream API exposes two lightweight endpoints for liveness and health monitoring. Use them in uptime checks, load-balancer probes, and status dashboards.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/ping` | Liveness check — returns a simple success envelope |
| GET | `/health` | Service health check — returns service status |

---

## Ping

```http
GET /ping
```

A minimal liveness probe. Returns the standard success envelope. Use it to confirm the API is reachable and responding.

### Example
```bash
curl https://api.tenbyte.io/v1/livestream/ping \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "pong",
  "data": {}
}
```

---

## Health Check

```http
GET /health
```

Reports the service health status. Use it for deeper monitoring than `/ping`.

### Example
```bash
curl https://api.tenbyte.io/v1/livestream/health \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "status": "healthy"
}
```

---

## Important Notes

- Both endpoints accept either an `X-API-Key` header or a Bearer JWT, like the rest of the API.
- `/ping` returns the standard success envelope (`success`, `message`, `data`); `/health` returns a flat `{ "status": "healthy" }` object.
- Use `/ping` for fast liveness probes and `/health` for status dashboards and readiness checks.
- A non-`200` response or a connection failure indicates the service is unavailable — back off and alert.
