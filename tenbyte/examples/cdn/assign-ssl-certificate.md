# Request and Assign a Let's Encrypt SSL Certificate

This walkthrough enables HTTPS on a custom-domain distribution by validating DNS, requesting a Let's Encrypt certificate, and assigning it.

---

## Prerequisites

- A Tenbyte API key with CDN access.
- A **custom domain** distribution (e.g. `6e71ca9e-fe08-450a-abaf-ea2380700988`). SSL operations do not apply to system `*.tenbytecdn.com` domains, which use shared SSL automatically.
- Access to your DNS provider.

---

## Step 1 — Validate the CNAME

Confirm your custom domain's CNAME points to the Tenbyte distribution domain.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/validate-cname \
  -H "X-API-Key: <YOUR_API_KEY>"
```

A successful response sets `is_cname_valid` to `true`.

---

## Step 2 — Validate the ACME DNS challenge

Add the `_acme-challenge` TXT record provided by Tenbyte to your DNS, then validate it.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/validate-acme-challenge \
  -H "X-API-Key: <YOUR_API_KEY>"
```

This sets `is_acme_challenge_valid` to `true`.

---

## Step 3 — Request the Let's Encrypt certificate

With both validations passing, request issuance.

```bash
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/request-ssl \
  -H "X-API-Key: <YOUR_API_KEY>"
```

Issuance moves the certificate through `provisioning` to `active`.

---

## Step 4 — Confirm the certificate

Check certificate counts, then locate your certificate in the list.

```bash
curl https://api.tenbyte.io/v1/cdn/certificates/stats \
  -H "X-API-Key: <YOUR_API_KEY>"

curl "https://api.tenbyte.io/v1/cdn/certificates?filter[status]=active" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Step 5 — Assign the certificate (custom certificates)

A Let's Encrypt certificate is assigned automatically. To assign a **custom** certificate you uploaded via `POST /certificates`, use the assignment endpoint.

```bash
curl -X PUT https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/certificates/12324552-d11e-4bfd-8818-f178b8d241a6 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Step 6 — Revoke SSL (optional)

To remove SSL from the distribution later:

```bash
curl -X PATCH https://api.tenbyte.io/v1/cdn/distributions/6e71ca9e-fe08-450a-abaf-ea2380700988/revoke-ssl \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Notes

- SSL operations only apply to custom domains. System domains use shared SSL with no setup needed.
- Both the CNAME and the ACME DNS challenge must validate before `request-ssl` will succeed.
- Upload custom certificates (leaf, private key, and chain in PEM) via `POST /certificates`, then assign with `PUT /distributions/{id}/certificates/{certificateID}`.
- `revoke-ssl` returns a `400` error on system domains or shared SSL.
