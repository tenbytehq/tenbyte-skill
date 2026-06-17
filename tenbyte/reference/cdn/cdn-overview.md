# CDN Overview

Tenbyte CDN is a global content delivery network that caches and serves content from edge locations close to your users. It supports static files, VOD content, live stream segments, and dynamic content with configurable caching, access control, SSL, WAAP (Web Application & API Protection), and HTTP header management.

## Base URL

```
https://api.tenbyte.io/v1/cdn
```

All CDN API endpoints are relative to this base URL.

---

## Core Concepts

### Distribution
A distribution is the top-level resource in Tenbyte CDN. It maps a domain to one or more origin servers and holds all configuration for caching, access control, SSL, and headers. Every CDN resource (cache rules, access rules, headers) belongs to a distribution.

### Domain Types
| Type | Description |
|---|---|
| `system` | Tenbyte-managed subdomain (e.g. `abc123.tenbytecdn.com`). No DNS setup needed. |
| `custom` | Your own domain (e.g. `cdn.example.com`). Requires CNAME pointing to Tenbyte. |

### Cache Strategies
| Strategy | Best for |
|---|---|
| `vod` | Video-on-demand — long TTLs, large file optimization |
| `live` | Live stream segments — short TTLs, bypass caching for manifests |
| `static` | Static assets — images, JS, CSS with standard TTLs |
| `dynamic` | Dynamic content — selective caching with custom rules |

### Distribution Status
| Status | Meaning |
|---|---|
| `active` | Distribution is live and serving traffic |
| `provisioning` | Distribution is being set up — allow a few minutes |
| `disabled` | Distribution is manually disabled |
| `suspended` | Distribution has been suspended |

---

## Distribution Lifecycle

```
Create Distribution
       ↓
  provisioning
       ↓
    active  ←→  disabled (via PATCH status)
       ↓
    Delete
```

When you create a distribution, it enters `provisioning` state while Tenbyte sets up edge nodes and DNS. Once `active`, it begins serving traffic. You can disable/re-enable using `PATCH /distributions/{id}` with `{ "status": "disabled" }` or `"active"`.

---

## Filtering and Sorting

The `GET /distributions` endpoint supports rich filtering and sorting via query parameters.

### Filterable Fields
`id`, `name`, `cname`, `domain`, `status`, `type`, `domain_type`, `cache_strategy`, `waf_mode`, `organization_id`, `certificate_id`, `enable_ssl`, `is_redirect_http_to_https`, `is_http2`, `is_http3`, `is_cname_valid`, `is_acme_challenge_valid`, `le_issue`, `created_at`, `updated_at`

> `type` distinguishes the kind of distribution — Vidinfra-backed distributions have `type=library`. The console excludes them from the CDN list with `filter[type][ne]=library`.

### Filter Operators
| Operator | Description |
|---|---|
| `eq` | Equals |
| `ne` | Not equals |
| `like` | Contains (case insensitive) |
| `not-like` | Does not contain |
| `starts-with` | Starts with |
| `ends-with` | Ends with |
| `gt` / `gte` | Greater than / Greater than or equal |
| `lt` / `lte` | Less than / Less than or equal |
| `in` | In list (comma-separated) |
| `not-in` | Not in list |
| `null` / `not-null` | Is null / Is not null |
| `between` | Between two values (comma-separated) |
| `not-between` | Not between two values |

### Filter Examples
```
GET /distributions?filter[name][starts-with]=cdn-&sort=-created_at
GET /distributions?filter[status][in]=active,disabled&filter[domain_type][eq]=system&sort=name
GET /distributions?filter[created_at][between]=2025-01-01,2025-08-01&sort=-created_at
GET /distributions?filter[enable_ssl][eq]=true
GET /distributions?filter[type][ne]=library&filter[waf_mode][eq]=protection
```

### Sorting
Prefix field with `-` for descending order. Sortable fields: `created_at`, `updated_at`, `name`, `status`, `domain_type`, `cache_strategy`, `domain`, `cname`.

```
sort=-created_at
sort=name
sort=-created_at,name
```

### Pagination
| Parameter | Default | Range |
|---|---|---|
| `page` | 1 | — |
| `limit` | 15 | 1–50 |

---

## Resources Within a Distribution

Each distribution can have the following sub-resources:

| Resource | Path | Description |
|---|---|---|
| Origins | `/distributions/{id}/origins` | Origin servers to pull content from |
| Cache Rules | `/distributions/{id}/cache-rules` | Per-path caching behaviour |
| Access Rules | `/distributions/{id}/access-rules` | Country, IP, referrer, token access control |
| HTTP Headers | `/distributions/{id}/headers` | Custom request/response headers |
| SSL Certificate | `/distributions/{id}/certificates/{certId}` | Assigned SSL certificate |
| Purge | `/distributions/{id}/purges` | Invalidate cached content |
| Prefetch | `/distributions/{id}/prefetches` | Pre-warm edge cache |

---

## Important Notes

- System domains (`*.tenbytecdn.com`) get shared SSL automatically — no certificate management needed.
- Custom domains require a CNAME record pointing to your Tenbyte domain, validated via `POST /distributions/{id}/validate-cname`.
- Let's Encrypt SSL (`POST /distributions/{id}/request-ssl`) only works on custom domains, not system domains.
- WebP optimization can be toggled per distribution via `PATCH /distributions/{id}/toggle-webp`.