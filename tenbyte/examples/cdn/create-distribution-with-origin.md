# Create a Distribution with an Origin and Validate CNAME

This walkthrough sets up a custom-domain CDN distribution end to end: create the distribution with an origin, point your DNS at Tenbyte, and validate the CNAME.

---

## Prerequisites

- A Tenbyte API key with CDN access.
- A custom domain you control (e.g. `cdn.example.com`).
- An origin server reachable over HTTPS, or an S3-compatible bucket.

---

## Step 1 — Create the distribution

Create a `custom` domain distribution and define its origin in the same request.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-site-cdn",
    "domain_type": "custom",
    "cname": "cdn.example.com",
    "cache_strategy": "static",
    "host_header": "cdn.example.com",
    "waf_mode": "disabled",
    "origin": {
      "name": "my-origin",
      "type": "custom",
      "endpoint": "https://origin.example.com"
    }
  }'
```

The response includes the distribution `id` and the Tenbyte `domain` (e.g. `tb-abc123.tenbytecdn.com`) that your CNAME must point to. The distribution starts in `provisioning` status.

The `waf_mode` field controls Tenbyte WAAP (Web Application & API Protection): `disabled` turns it off, `monitoring` detects and logs threats without blocking, and `protection` actively blocks malicious requests. Omit it to default to `disabled`.

---

## Step 2 — Point your DNS at Tenbyte

At your DNS provider, create a CNAME record:

```
cdn.example.com.  CNAME  tb-abc123.tenbytecdn.com.
```

Use the exact `domain` value returned in Step 1. DNS changes may take a few minutes to propagate.

---

## Step 3 — Add more origins (optional)

If you need additional origins, post an array to the origins endpoint.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/origins \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "name": "backup-s3",
      "type": "s3",
      "bucket": "my-bucket",
      "region": "ap-southeast-1",
      "access_key": "YOUR_ACCESS_KEY",
      "secret_key": "YOUR_SECRET_KEY",
      "endpoint": "https://s3.ap-southeast-1.wasabisys.com"
    }
  ]'
```

---

## Step 4 — Validate the CNAME

Once DNS has propagated, ask Tenbyte to verify the record.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8/validate-cname \
  -H "X-API-Key: <YOUR_API_KEY>"
```

A successful validation sets `is_cname_valid` to `true` on the distribution.

---

## Step 5 — Confirm the distribution is active

Poll the distribution until its status reaches `active`.

```bash
curl https://api.tenbyte.io/v1/cdn/distributions/c2fc27dd-d60b-4af3-99b8-f4cc4410a3a8 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Next steps

- Request SSL for your custom domain — see `assign-ssl-certificate.md`.
- Add cache rules to tune caching — see `setup-cache-rules.md`.
- Restrict access by country or IP — see `configure-access-rules-by-country.md` and `configure-ip-access-rules.md`.
