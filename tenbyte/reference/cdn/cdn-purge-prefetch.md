# CDN Purge & Prefetch

Purge invalidates cached content at the edge so the next request re-fetches it from the origin. Prefetch pre-warms the edge cache by fetching content ahead of demand. Both operate on a list of paths within a distribution.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/distributions/{distributionID}/purges` | Invalidate cached paths |
| POST | `/distributions/{distributionID}/prefetches` | Pre-warm the edge cache for paths |

---

## Path Patterns

Both endpoints accept a `paths` array. Each entry can be:

| Pattern | Matches |
|---|---|
| `/img/city.jpg` | A single exact file |
| `/img/*` | Everything under the `/img/` prefix |
| `/static/*` | Everything under the `/static/` prefix |

---

## Create Purge

```http
POST /distributions/{distributionID}/purges
```

Invalidates the cached copies of the given paths at every edge location. The next request for a purged path is served from the origin and re-cached.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `paths` | array | ✅ | List of paths or wildcard prefixes to invalidate |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/purges \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "paths": [
      "/img/city.jpg",
      "/img/*",
      "/path/*",
      "/static/*"
    ]
  }'
```

---

## Create Prefetch

```http
POST /distributions/{distributionID}/prefetches
```

Fetches the given paths from the origin and stores them at the edge before clients request them. Useful for warming the cache after a deploy or before a traffic spike.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `paths` | array | ✅ | List of paths or wildcard prefixes to pre-warm |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/prefetches \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "paths": [
      "/img/city.jpg",
      "/img/*",
      "/path/*",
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
      "/img/*",
      "/path/*",
      "/static/*"
    ],
    "id": "a4113eb9-8b17-455e-b984-a75b430c66e3"
  },
  "message": "Resource created successfully."
}
```

---

## Important Notes

- Purge and prefetch propagate to all edge locations and may take a short time to complete globally.
- Wildcard purges (`/img/*`) invalidate every cached object under the prefix — use them deliberately to avoid mass cache misses.
- Prefetch only warms the cache for paths that exist on the origin; missing paths are skipped.
- Prefetch is most effective for large or high-traffic assets where the first cache miss latency matters (e.g. VOD segments).
