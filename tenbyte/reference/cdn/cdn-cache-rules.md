# CDN Cache Rules

Cache rules control how Tenbyte CDN caches content for specific paths within a distribution. Each rule matches a request path by `prefix` or `regex` and applies a TTL plus caching behaviour overrides.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/distributions/{distributionID}/cache-rules` | List cache rules for a distribution |
| POST | `/distributions/{distributionID}/cache-rules` | Create a cache rule |
| GET | `/distributions/{distributionID}/cache-rules/{cacheRuleID}` | Get a single cache rule |
| PUT | `/distributions/{distributionID}/cache-rules/{cacheRuleID}` | Update a cache rule |
| DELETE | `/distributions/{distributionID}/cache-rules/{cacheRuleID}` | Delete a cache rule |

---

## Rule Types

| Type | Description |
|---|---|
| `prefix` | Matches any request path that starts with the given pattern (e.g. `/static/`). |
| `regex` | Matches request paths against a regular expression (e.g. `.*\.(jpg\|png)$`). |

### TTL

`ttl_seconds` defines how long a matched response is cached at the edge before it is revalidated against the origin. Common values: `3600` (1 hour), `86400` (1 day), `604800` (1 week). Set `never_cache: true` in `config` to bypass caching entirely regardless of TTL.

### Rule Ordering

Cache rules are evaluated in the order they are created. The first rule that matches a request path wins, so create more specific rules before broad catch-all rules. A catch-all `regex` rule with pattern `./*` should be added last.

---

## List Cache Rules

```http
GET /distributions/{distributionID}/cache-rules
```

Returns all cache rules configured for the distribution, in evaluation order.

### Example
```bash
curl https://api.tenbyte.io/v1/cdn/distributions/da4caf0f-bdea-4e9e-bfee-54763e674e6d/cache-rules \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "data": [
    {
      "id": "3e094410-5df3-40d6-971d-324c43db67ff",
      "name": "Cache images",
      "pattern": "/img/",
      "type": "prefix",
      "ttl_seconds": 86400,
      "config": {
        "ignore_origin_no_cache": false,
        "ignore_client_no_cache": true,
        "never_cache": false,
        "ignore_query_string_in_cache_key": true,
        "gzip_compression": true
      }
    }
  ],
  "message": "Request processed successfully."
}
```

---

## Create Cache Rule

```http
POST /distributions/{distributionID}/cache-rules
```

Creates a new cache rule for the distribution.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Human-readable name for the rule |
| `pattern` | string | ✅ | Path prefix or regular expression to match |
| `type` | string | ✅ | `prefix` or `regex` |
| `ttl_seconds` | integer | ✅ | Cache lifetime in seconds |
| `config` | object | ✅ | Caching behaviour overrides |

### Config Object Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `ignore_origin_no_cache` | boolean | ✅ | Cache even if the origin sends `Cache-Control: no-cache` |
| `ignore_client_no_cache` | boolean | ✅ | Serve from cache even if the client sends `Cache-Control: no-cache` |
| `never_cache` | boolean | ✅ | Never cache matched responses (bypass cache) |
| `ignore_query_string_in_cache_key` | boolean | ✅ | Drop the query string when computing the cache key |
| `gzip_compression` | boolean | ✅ | Apply gzip compression to matched responses |

### Example — Regex rule
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/da4caf0f-bdea-4e9e-bfee-54763e674e6d/cache-rules \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Cache, No Cache",
    "pattern": "./*",
    "ttl_seconds": 3600,
    "type": "regex",
    "config": {
      "ignore_origin_no_cache": false,
      "ignore_client_no_cache": true,
      "never_cache": false,
      "ignore_query_string_in_cache_key": true,
      "gzip_compression": true
    }
  }'
```

### Example — Prefix rule
```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/da4caf0f-bdea-4e9e-bfee-54763e674e6d/cache-rules \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Cache images",
    "pattern": "/img/",
    "ttl_seconds": 86400,
    "type": "prefix",
    "config": {
      "ignore_origin_no_cache": false,
      "ignore_client_no_cache": true,
      "never_cache": false,
      "ignore_query_string_in_cache_key": true,
      "gzip_compression": true
    }
  }'
```

---

## Get Cache Rule Details

```http
GET /distributions/{distributionID}/cache-rules/{cacheRuleID}
```

Returns a single cache rule by ID.

### Example
```bash
curl https://api.tenbyte.io/v1/cdn/distributions/da4caf0f-bdea-4e9e-bfee-54763e674e6d/cache-rules/3e094410-5df3-40d6-971d-324c43db67ff \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Update Cache Rule

```http
PUT /distributions/{distributionID}/cache-rules/{cacheRuleID}
```

Replaces the configuration of an existing cache rule. Include all fields.

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/cdn/distributions/da4caf0f-bdea-4e9e-bfee-54763e674e6d/cache-rules/3e094410-5df3-40d6-971d-324c43db67ff \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Cache, No Cache",
    "pattern": "./*",
    "ttl_seconds": 7200,
    "type": "regex",
    "config": {
      "ignore_origin_no_cache": false,
      "ignore_client_no_cache": true,
      "never_cache": false,
      "ignore_query_string_in_cache_key": true,
      "gzip_compression": true
    }
  }'
```

---

## Delete Cache Rule

```http
DELETE /distributions/{distributionID}/cache-rules/{cacheRuleID}
```

Permanently removes a cache rule. Requests that previously matched this rule fall through to the next matching rule.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/cdn/distributions/da4caf0f-bdea-4e9e-bfee-54763e674e6d/cache-rules/3e094410-5df3-40d6-971d-324c43db67ff \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Important Notes

- Rules are evaluated top-to-bottom in creation order — the first match wins. Add specific rules before broad catch-all rules.
- A catch-all `regex` rule (pattern `./*`) should always be created last.
- `never_cache: true` overrides `ttl_seconds` and disables caching for matched paths.
- Use `ignore_query_string_in_cache_key: true` for assets where query parameters do not change the response (e.g. cache-busting versions) to improve cache hit ratio.
- `PUT` is a full replace — include every field and the complete `config` object to avoid resetting behaviour.
