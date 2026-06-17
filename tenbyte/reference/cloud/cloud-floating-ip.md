# Cloud Floating IP

A floating IP is a public IPv4 address that you reserve independently of any resource and can assign to (and reassign between) virtual machines, services, and load balancers. This decouples a stable public address from the lifecycle of the resource behind it.

All floating IP endpoints are location-specific — prefix the path with a location slug (e.g. `/v1/cyc01/network/ip_addresses`) to target a specific data centre. If omitted, the default location is used.

> Note: the older `POST/DELETE /user-resource/vm/ip/public` endpoints are deprecated. Use the Floating IP API documented here.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/network/ip_addresses` | Create (reserve) a floating IP |
| GET | `/network/ip_addresses` | List floating IPs |
| GET | `/network/ip_addresses/{public_ipv4_address}` | Get a floating IP |
| PATCH | `/network/ip_addresses/{public_ipv4_address}` | Update a floating IP |
| DELETE | `/network/ip_addresses/{public_ipv4_address}` | Delete (release) a floating IP |
| POST | `/network/ip_addresses/{public_ipv4_address}/assign` | Assign to a resource |
| POST | `/network/ip_addresses/{public_ipv4_address}/unassign` | Un-assign from a resource |

---

## Create Floating IP

```http
POST /network/ip_addresses
```

Reserves a new floating IP. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `billing_account_id` | integer | ✅ | Billing account the IP is charged to |
| `name` | string | ❌ | Descriptive name |

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/ip_addresses \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "billing_account_id": 2, "name": "my_ip" }'
```

### Response
```json
{ "id": 1, "address": "1.1.1.1", "name": "my_ip", "enabled": true, "assigned_to": null }
```

---

## List Floating IPs

```http
GET /network/ip_addresses
```

Lists floating IPs, optionally filtered by billing account or by the VM they are assigned to.

### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `billing_account_id` | integer | ❌ | Filter by billing account |
| `vm_uuid` | string | ❌ | Filter by the VM the IP is assigned to |

### Example
```bash
curl https://api.tenbytecloud.com/v1/cyc01/network/ip_addresses \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
[
  { "id": 1, "address": "1.1.1.1", "name": "My First Ip", "enabled": true, "assigned_to": "88e5a11b-9c89-4986-99c7-90d43499317c" }
]
```

---

## Get Floating IP

```http
GET /network/ip_addresses/{public_ipv4_address}
```

Returns details for a single floating IP. The path segment is the IPv4 address itself.

### Example
```bash
curl https://api.tenbytecloud.com/v1/cyc01/network/ip_addresses/1.1.1.1 \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{ "id": 1, "address": "1.1.1.1", "name": "My First Ip", "enabled": true }
```

---

## Update Floating IP

```http
PATCH /network/ip_addresses/{public_ipv4_address}
```

Updates a floating IP's name or billing account. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `billing_account_id` | integer | ❌ | Move the IP to another billing account |
| `name` | string | ❌ | New descriptive name |

### Example
```bash
curl -X PATCH https://api.tenbytecloud.com/v1/cyc01/network/ip_addresses/1.1.1.1 \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "my_ip", "billing_account_id": 2 }'
```

### Response
```json
{ "id": 1, "address": "1.1.1.1", "name": "my_ip", "billing_account_id": 2 }
```

---

## Assign Floating IP

```http
POST /network/ip_addresses/{public_ipv4_address}/assign
```

Assigns a floating IP to a resource. The `assigned_to_resource_type` selects the kind of resource. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `assigned_to` | string | ✅ | UUID of the resource to assign the IP to |
| `assigned_to_resource_type` | string | ✅ | One of `virtual_machine`, `service`, `load_balancer` |

### Example — assign to a VM
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/ip_addresses/1.1.1.1/assign \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "assigned_to": "88e5a11b-9c89-4986-99c7-90d43499317c", "assigned_to_resource_type": "virtual_machine" }'
```

### Example — assign to a load balancer
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/ip_addresses/1.1.1.1/assign \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "assigned_to": "438ac62f-e97b-4ef0-8940-507b9e94af43", "assigned_to_resource_type": "load_balancer" }'
```

### Response
```json
{ "id": 1, "address": "1.1.1.1", "assigned_to": "88e5a11b-9c89-4986-99c7-90d43499317c", "assigned_to_resource_type": "virtual_machine" }
```

---

## Un-assign Floating IP

```http
POST /network/ip_addresses/{public_ipv4_address}/unassign
```

Removes a floating IP from whatever resource it is currently attached to. The IP remains reserved and can be reassigned. No request body is required.

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/ip_addresses/1.1.1.1/unassign \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{
  "id": 1,
  "address": "1.1.1.1",
  "unassigned_at": "2021-12-06 13:03:33",
  "uuid": "e44f151c-3916-4bd8-ab6e-592ca982dc63",
  "assigned_to": null
}
```

---

## Delete Floating IP

```http
DELETE /network/ip_addresses/{public_ipv4_address}
```

Releases (deletes) the floating IP. Returns an empty `200` response.

### Example
```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/network/ip_addresses/1.1.1.1 \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Important Notes

- All floating IP endpoints are location-specific — include the location slug (e.g. `/v1/cyc01/...`) to target a data centre other than the default.
- The `{public_ipv4_address}` path segment is the literal IPv4 address (e.g. `1.1.1.1`), not a UUID.
- A floating IP can be assigned to a **VM** (`virtual_machine`), a **service** (`service`), or a **load balancer** (`load_balancer`) via the `assigned_to_resource_type` field.
- Create, update, and assign use **JSON** request bodies. Un-assign and delete take no body.
- Un-assigning keeps the IP reserved so it can be reassigned; deleting releases it permanently.
- The legacy `/user-resource/vm/ip/public` endpoints are deprecated in favour of this Floating IP API.
