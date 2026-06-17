# CDN Analytics

The analytics endpoint returns time-series traffic and performance metrics for your distributions. Query a date range, choose metrics, set a granularity, and optionally scope to a single distribution.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/analytics` | Retrieve time-series CDN metrics |

---

## Get Analytics

```http
GET /analytics
```

Returns the requested metrics aggregated over the given time range and granularity.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `from` | string | Start of the range, ISO 8601 (e.g. `2025-07-01T00:00:00.000Z`) |
| `to` | string | End of the range, ISO 8601 (e.g. `2025-07-31T23:59:59.999Z`) |
| `metrics` | array | One or more metric names (see Metrics below) |
| `granularity` | string | Bucket size for time-series data (e.g. `1d`, `1h`) |
| `distribution` | string | Scope results to a single distribution (e.g. `storage.apex4u.com`) |

### Metrics
| Metric | Description |
|---|---|
| `requests` | Total number of requests |
| `traffic` | Total bytes served |
| `cache_hit_traffic_ratio` | Share of traffic served from cache |
| `upstream_origin_time_ms` | Average origin response time in milliseconds |
| `responses_2xx` | Count of 2xx responses |
| `responses_3xx` | Count of 3xx responses |
| `responses_4xx` | Count of 4xx responses |
| `responses_5xx` | Count of 5xx responses |

### Example
```bash
curl "https://api.tenbyte.io/v1/cdn/analytics?from=2025-07-01T00:00:00.000Z&to=2025-07-31T23:59:59.999Z&granularity=1d&distribution=storage.apex4u.com&metrics=requests&metrics=traffic&metrics=cache_hit_traffic_ratio" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "From": "2025-07-01T00:00:00.000Z",
  "To": "2025-07-31T23:59:59.999Z",
  "Metrics": [
    "requests",
    "traffic",
    "cache_hit_traffic_ratio"
  ],
  "Granularity": "1d",
  "Distribution": "storage.apex4u.com"
}
```

---

## Important Notes

- The `metrics` parameter is repeatable — pass it once per metric (e.g. `&metrics=requests&metrics=traffic`).
- `from` and `to` use ISO 8601 timestamps with millisecond precision and a `Z` (UTC) suffix.
- Omit `distribution` to aggregate metrics across all distributions in the organization.
- Choose a `granularity` that matches the range: use `1h` for short ranges and `1d` for monthly views to keep result sizes manageable.
- `cache_hit_traffic_ratio` is the key metric for tuning cache rules — a low ratio indicates cacheable content is being missed.
