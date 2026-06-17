# Block All Countries Except a Few

This walkthrough restricts a distribution so only visitors from specific countries can access it, by creating a `country_access` rule with `action: allow`.

---

## Prerequisites

- A Tenbyte API key with CDN access.
- An existing distribution ID (e.g. `6e71ca9e-fe08-450a-abaf-ea2380700988`).
- The ISO 3166-1 alpha-2 codes of the countries you want to allow (e.g. `CN`, `JP`).

---

## Step 1 — Create an allow-list country rule

With `action: allow`, only the listed countries are permitted and every other country is denied. The `match_pattern` `/` applies the rule across the whole distribution.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "allow CN JP only",
    "match_type": "prefix",
    "match_pattern": "/",
    "config": {
      "country_access": {
        "enabled": true,
        "values": ["CN", "JP"],
        "action": "allow"
      },
      "ip_access": { "enabled": false, "values": [], "action": "deny" },
      "referrer_access": { "enabled": false, "values": [], "action": "allow" },
      "token_access": { "enabled": false, "values": [] }
    }
  }'
```

The response returns the new rule `id` — save it for later updates.

---

## Step 2 — Verify the rule

List access rules to confirm the country rule is active.

```bash
curl https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Step 3 — Add another allowed country

To also allow Singapore, update the rule with `PUT`, including the full `config`.

```bash
curl -X PUT https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/access-rules/b8d2f1a4-9c3e-4f7a-8b21-0d5e6f7a8b9c \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "allow CN JP SG only",
    "match_type": "prefix",
    "match_pattern": "/",
    "config": {
      "country_access": {
        "enabled": true,
        "values": ["CN", "JP", "SG"],
        "action": "allow"
      },
      "ip_access": { "enabled": false, "values": [], "action": "deny" },
      "referrer_access": { "enabled": false, "values": [], "action": "allow" },
      "token_access": { "enabled": false, "values": [] }
    }
  }'
```

---

## Notes

- `action: allow` means only the listed countries pass; everything else is blocked. Use `action: deny` instead to block a specific set while allowing all others.
- `match_pattern` must start with `/`, cannot start with `*`, and contains no spaces; `/*` (or `/`) covers all paths.
- A control with `enabled: false` is ignored, so the disabled `ip_access`, `referrer_access`, and `token_access` blocks above have no effect.
- To remove the restriction entirely, delete the rule with `DELETE /distributions/{id}/access-rules/{accessRuleID}`.
