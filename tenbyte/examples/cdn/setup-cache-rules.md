# Set Up Cache Rules with Custom TTLs

This walkthrough creates a prefix cache rule for static assets and a regex catch-all rule, each with its own TTL, and verifies the ordering.

---

## Prerequisites

- A Tenbyte API key with CDN access.
- An existing distribution ID (e.g. `da4caf0f-bdea-4e9e-bfee-54763e674e6d`).

---

## Step 1 — Create a prefix rule for images

Cache everything under `/img/` for one day. Because the first matching rule wins, create this specific rule before the catch-all.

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

## Step 2 — Create a regex catch-all rule

Add a regex rule that matches everything else with a shorter, one-hour TTL. Create this rule **last** so it does not shadow the more specific image rule.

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

---

## Step 3 — Verify rule ordering

List the rules to confirm the prefix rule is evaluated before the catch-all.

```bash
curl https://api.tenbyte.io/v1/cdn/distributions/da4caf0f-bdea-4e9e-bfee-54763e674e6d/cache-rules \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Step 4 — Adjust a TTL

To extend the image TTL to one week, update the rule with `PUT` (include all fields).

```bash
curl -X PUT https://api.tenbyte.io/v1/cdn/distributions/da4caf0f-bdea-4e9e-bfee-54763e674e6d/cache-rules/3e094410-5df3-40d6-971d-324c43db67ff \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Cache images",
    "pattern": "/img/",
    "ttl_seconds": 604800,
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

## Notes

- The first rule that matches a path wins — always create specific rules before broad catch-all rules.
- The catch-all `regex` pattern `./*` should be the last rule created.
- Set `never_cache: true` for paths that must never be cached; it overrides `ttl_seconds`.
- After changing rules, purge affected paths so stale cached copies are refreshed — see `purge-cdn-cache.md`.
