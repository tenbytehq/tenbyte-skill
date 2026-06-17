# Allow or Block IP Ranges with CIDR

This walkthrough controls access by IP address using an `ip_access` rule. IP entries must use CIDR notation: `/32` for a single address and a smaller prefix (e.g. `/24`) for a range.

---

## Prerequisites

- A Tenbyte API key with CDN access.
- An existing distribution ID (e.g. `6e71ca9e-fe08-450a-abaf-ea2380700988`).
- The IP addresses or ranges to allow or block.

---

## Step 1 — Block an IP range

Deny a `/20` block on login and offer paths. With `action: deny`, the listed CIDRs are blocked and everyone else is allowed.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "block ip range",
    "match_type": "regex",
    "match_pattern": "/(login|offer)",
    "config": {
      "country_access": { "enabled": false, "values": [], "action": "deny" },
      "ip_access": {
        "enabled": true,
        "values": ["113.11.48.0/20"],
        "action": "deny"
      },
      "referrer_access": { "enabled": false, "values": [], "action": "allow" },
      "token_access": { "enabled": false, "values": [] }
    }
  }'
```

---

## Step 2 — Allow only a single office IP

To restrict an admin path to one IP, use `action: allow` with a `/32` CIDR. Only that exact address passes; all others are denied.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "allow office only",
    "match_type": "prefix",
    "match_pattern": "/admin",
    "config": {
      "country_access": { "enabled": false, "values": [], "action": "deny" },
      "ip_access": {
        "enabled": true,
        "values": ["203.0.113.10/32"],
        "action": "allow"
      },
      "referrer_access": { "enabled": false, "values": [], "action": "allow" },
      "token_access": { "enabled": false, "values": [] }
    }
  }'
```

---

## Step 3 — Allow a subnet range

To allow a whole `/24` subnet (256 addresses), list it as a single CIDR value.

```bash
curl -X PUT https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules/b8d2f1a4-9c3e-4f7a-8b21-0d5e6f7a8b9c \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "allow office subnet",
    "match_type": "prefix",
    "match_pattern": "/admin",
    "config": {
      "country_access": { "enabled": false, "values": [], "action": "deny" },
      "ip_access": {
        "enabled": true,
        "values": ["203.0.113.0/24"],
        "action": "allow"
      },
      "referrer_access": { "enabled": false, "values": [], "action": "allow" },
      "token_access": { "enabled": false, "values": [] }
    }
  }'
```

---

## Notes

- Every IP value must include a CIDR subnet: `/32` for a single address, `/24` for a 256-address range, and smaller prefixes for larger blocks.
- `action: allow` permits only the listed CIDRs and denies everything else; `action: deny` blocks the listed CIDRs and allows everything else.
- `match_pattern` must start with `/`, cannot start with `*`, and contains no spaces.
- Combine `ip_access` with `country_access` in the same rule's `config` to layer restrictions.
