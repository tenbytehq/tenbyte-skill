# Purge and Prefetch CDN Cache Paths

This walkthrough invalidates stale cached content and pre-warms the edge cache after a deploy, using the purge and prefetch endpoints.

---

## Prerequisites

- A Tenbyte API key with CDN access.
- An existing distribution ID (e.g. `c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8`).

---

## Step 1 — Purge specific files

After updating a few assets, invalidate their cached copies at every edge.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/purges \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "paths": [
      "/img/city.jpg"
    ]
  }'
```

---

## Step 2 — Purge a whole prefix

To invalidate everything under a directory after a larger deploy, use a wildcard.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/purges \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "paths": [
      "/img/*",
      "/static/*"
    ]
  }'
```

Wildcard purges invalidate every cached object under the prefix, so the next request for each re-fetches from the origin.

---

## Step 3 — Prefetch to pre-warm the cache

Immediately pull the new content back into the edge cache so users do not pay the first cache-miss latency.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/prefetches \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "paths": [
      "/img/city.jpg",
      "/static/*"
    ]
  }'
```

### Response
```json
{
  "success": true,
  "data": {
    "paths": [
      "/img/city.jpg",
      "/static/*"
    ],
    "id": "a4113eb9-8b17-455e-b984-a75b430c66e3"
  },
  "message": "Resource created successfully."
}
```

---

## Notes

- Purge and prefetch propagate to all edge locations and may take a short time to finish globally.
- Use exact paths (`/img/city.jpg`) for targeted invalidation and wildcards (`/img/*`) to clear a whole prefix — wildcards are powerful, so use them deliberately.
- Prefetch only warms paths that exist on the origin; missing paths are skipped.
- A common post-deploy pattern is purge-then-prefetch: invalidate changed paths, then prefetch the high-traffic ones.
