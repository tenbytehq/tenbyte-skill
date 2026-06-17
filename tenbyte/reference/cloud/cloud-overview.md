# Cloud Overview

Tenbyte Cloud is an Infrastructure-as-a-Service (IaaS) platform for provisioning virtual machines, block and object storage, private networks, floating IPs, firewalls, and load balancers across multiple data centres. Resources are created and managed through a single REST API, with most compute and storage resources scoped to a specific location.

## Base URL

```
https://api.tenbytecloud.com/v1
```

All Cloud API endpoints are relative to this base URL.

For location-specific resources, a location **slug** segment can be inserted immediately after `/v1/` to target a particular data centre:

```
https://api.tenbytecloud.com/v1/{slug}/user-resource/vm
```

For example, `https://api.tenbytecloud.com/v1/cyc01/user-resource/vm` targets the `cyc01` data centre. When no slug is supplied, the default location is used.

---

## Core Concepts

### Location
A location is a data centre where compute and storage resources physically run. Each location has a unique `slug` (e.g. `cyc01`, `bus02`) used for slug-based routing. List available locations with `GET /config/locations`. One location is marked `is_default` and is used when no slug is present in the request path.

### Location-Specific Endpoints
Resources that physically live in a data centre — virtual machines, block storage disks, replicas, resource pools — are location-specific. Their endpoints accept an optional `/{slug}/` path segment to choose where the resource lives or is read from. Account-wide endpoints (tokens, SSH keys, user profile, image catalogues) are **not** location-specific and never take a slug.

### Billing Account
A billing account groups resources for invoicing. Many create operations accept a `billing_account_id` to assign the new resource to a specific billing account. When an API token is restricted to a single billing account, `billing_account_id` can be omitted and is inferred from the token.

### Resource Model
| Resource | Endpoint root | Location-specific |
|---|---|---|
| Virtual machines | `/user-resource/vm` | Yes |
| Resource (host) pools | `/user-resource/host_pool` | Yes |
| SSH keys | `/user-resource/ssh_keys` | No |
| API tokens | `/user-resource/token` | No |
| User / profile | `/user-resource/user` | No |
| Block storage disks | `/storage/disks` | Yes |
| Object storage (S3) | `/storage/bucket`, `/storage/api/s3` | No |
| Private networks | `/network/network`, `/network/networks` | Yes |
| Floating / public IPs | `/network/ip_addresses` | Yes |
| Firewalls | `/network/firewalls` | Yes |
| Load balancers | `/network/load_balancers` | Yes |
| Locations | `/config/locations` | No |
| Image catalogues | `/config/vm_images`, `/config/boot_images` | No |
| VM constraints | `/api/parameters/vm` | No |

---

## Resource Pools

Compute resources run inside a **resource pool** (host pool), which represents a class of physical hosts (e.g. a general-purpose pool or a high-performance pool). List the pools available in a location with `GET /user-resource/host_pool/list`. One pool is marked `is_default_designated` and is used when no `designated_pool_uuid` is specified on VM creation.

---

## Request and Response Formats

- **Authentication** uses the `apikey` request header on every request — see Cloud Authentication.
- Most **request bodies are form-encoded** (`application/x-www-form-urlencoded`), submitted with curl `-d "key=val&key2=val2"`. A few newer endpoints (such as SSH keys) accept JSON. Always check the per-endpoint content type.
- **Responses are JSON.** Many action endpoints return a `{ "success": true }` object on success and a `{ "errors": { "Error": "..." } }` object on failure.

---

## Important Notes

- The location slug, when used, goes **between** `/v1/` and the resource path: `/v1/cyc01/user-resource/vm`, not at the end.
- Account-level resources (tokens, SSH keys, user info, image catalogues) are global and must not be given a location slug.
- VM `vcpu` and `ram` can only be changed while the machine is stopped — see Cloud Virtual Machines.
- Use `GET /api/parameters/vm` to discover the current min/max constraints for `disks`, `ram`, `vcpu`, and the regex rules for `name`, `username`, and `password` before creating a VM.
- The legacy `POST`/`DELETE /user-resource/vm/ip/public` endpoints are deprecated in favour of the Floating IP API (`/network/ip_addresses`).
