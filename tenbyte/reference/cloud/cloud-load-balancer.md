# Cloud Load Balancer

A network load balancer distributes incoming traffic across a set of target resources (virtual machines) according to port forwarding rules. Each load balancer lives on a private network, has a private address (and optionally a reserved public IP), a list of forwarding rules (`source_port` → `target_port`), and a list of targets.

All load balancer endpoints are location-specific — prefix the path with a location slug (e.g. `/v1/cyc01/network/load_balancers`) to target a specific data centre. If omitted, the default location is used.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/network/load_balancers` | List load balancers |
| POST | `/network/load_balancers` | Create a load balancer |
| GET | `/network/load_balancers/{load_balancer_uuid}` | Get a load balancer |
| PATCH | `/network/load_balancers/{load_balancer_uuid}` | Rename a load balancer |
| DELETE | `/network/load_balancers/{load_balancer_uuid}` | Delete a load balancer |
| POST | `/network/load_balancers/{load_balancer_uuid}/targets` | Add a target |
| DELETE | `/network/load_balancers/{LB_UUID}/targets/{TARGET_UUID}` | Remove a target |
| POST | `/network/load_balancers/{load_balancer_uuid}/forwarding_rules` | Add a forwarding rule |
| DELETE | `/network/load_balancers/{LB_UUID}/forwarding_rules/{RULE_UUID}` | Remove a forwarding rule |
| PUT | `/network/load_balancers/{load_balancer_uuid}/billing_account` | Change billing account |

---

## List Load Balancers

```http
GET /network/load_balancers
```

Returns the load balancers owned by the user, each with its forwarding rules and targets.

### Example
```bash
curl https://api.tenbytecloud.com/v1/cyc01/network/load_balancers \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
[
  {
    "uuid": "438ac62f-e97b-4ef0-8940-507b9e94af43",
    "network_uuid": "438ac62f-e97b-4ef0-8940-507b9e94af43",
    "billing_account_id": 130157,
    "private_address": "10.112.231.192",
    "forwarding_rules": [
      { "uuid": "b3f28feb-c91e-4601-a6b6-267fa98dc121", "protocol": "TCP", "source_port": 8080, "target_port": 8080 }
    ],
    "targets": [
      { "target_uuid": "145cc106-e067-419a-85fd-333ded30f169", "target_type": "vm", "target_ip_address": "10.61.10.2" }
    ]
  }
]
```

---

## Create Load Balancer

```http
POST /network/load_balancers
```

Creates a new load balancer, optionally with initial forwarding rules and targets. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `display_name` | string | ❌ | Load balancer name |
| `billing_account_id` | integer | ❌ | Billing account the load balancer is charged to |
| `network_uuid` | string | ❌ | Private network the load balancer is placed on |
| `reserve_public_ip` | boolean | ❌ | Reserve a public IP for the load balancer |
| `rules` | array | ❌ | Forwarding rules, each `{ "source_port", "target_port" }` |
| `targets` | array | ❌ | Targets, each `{ "target_uuid", "target_type" }` |

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/load_balancers \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "display_name": "my LB",
    "billing_account_id": 130157,
    "network_uuid": "438ac62f-e97b-4ef0-8940-507b9e94af43",
    "reserve_public_ip": true,
    "rules": [ { "source_port": 8080, "target_port": 80 } ],
    "targets": [
      { "target_uuid": "145cc106-e067-419a-85fd-333ded30f169", "target_type": "vm" },
      { "target_uuid": "e9717243-59df-4847-bd50-dca5b090432b", "target_type": "vm" }
    ]
  }'
```

### Response
```json
{
  "uuid": "438ac62f-e97b-4ef0-8940-507b9e94af43",
  "display_name": "my LB",
  "billing_account_id": 130157,
  "private_address": "10.112.231.192"
}
```

---

## Get Load Balancer

```http
GET /network/load_balancers/{load_balancer_uuid}
```

Returns details for a single load balancer.

### Example
```bash
curl https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43 \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{
  "uuid": "438ac62f-e97b-4ef0-8940-507b9e94af43",
  "display_name": "my LB",
  "billing_account_id": 130157,
  "private_address": "10.112.231.192",
  "forwarding_rules": [
    { "uuid": "b3f28feb-c91e-4601-a6b6-267fa98dc121", "protocol": "TCP", "source_port": 8080, "target_port": 8080 }
  ],
  "targets": [
    { "target_uuid": "145cc106-e067-419a-85fd-333ded30f169", "target_type": "vm", "target_ip_address": "10.61.10.2" }
  ]
}
```

---

## Rename Load Balancer

```http
PATCH /network/load_balancers/{load_balancer_uuid}
```

Renames a load balancer. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `display_name` | string | ✅ | New load balancer name |

### Example
```bash
curl -X PATCH https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43 \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "display_name": "my new LB Name" }'
```

### Response
```json
{ "uuid": "438ac62f-e97b-4ef0-8940-507b9e94af43", "display_name": "my new LB Name" }
```

---

## Delete Load Balancer

```http
DELETE /network/load_balancers/{load_balancer_uuid}
```

Deletes a load balancer. Returns an empty `200` response.

### Example
```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43 \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Add Target

```http
POST /network/load_balancers/{load_balancer_uuid}/targets
```

Adds a new target to a load balancer. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `target_uuid` | string | ✅ | UUID of the target resource |
| `target_type` | string | ✅ | Target type, e.g. `vm` |

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43/targets \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "target_uuid": "145cc106-e067-419a-85fd-333ded30f169", "target_type": "vm" }'
```

### Response
```json
{
  "created_at": "2022-07-12 14:21:06",
  "target_uuid": "145cc106-e067-419a-85fd-333ded30f169",
  "target_type": "vm",
  "target_ip_address": "10.61.10.2"
}
```

---

## Remove Target

```http
DELETE /network/load_balancers/{LB_UUID}/targets/{TARGET_UUID}
```

Unlinks a target from a load balancer. Returns an empty `200` response.

### Example
```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43/targets/145cc106-e067-419a-85fd-333ded30f169 \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Add Forwarding Rule

```http
POST /network/load_balancers/{load_balancer_uuid}/forwarding_rules
```

Adds a new port forwarding rule to a load balancer. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `source_port` | string | ✅ | Port the load balancer listens on |
| `target_port` | string | ✅ | Port traffic is forwarded to on the targets |

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43/forwarding_rules \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "source_port": 8080, "target_port": 80 }'
```

### Response
```json
{ "source_port": 8080, "target_port": 80 }
```

---

## Remove Forwarding Rule

```http
DELETE /network/load_balancers/{LB_UUID}/forwarding_rules/{RULE_UUID}
```

Drops a port forwarding rule from a load balancer. Returns an empty `200` response.

### Example
```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43/forwarding_rules/b3f28feb-c91e-4601-a6b6-267fa98dc121 \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Change Billing Account

```http
PUT /network/load_balancers/{load_balancer_uuid}/billing_account
```

Reassigns the load balancer to a different billing account. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `set_id` | integer | ✅ | ID of the target billing account |

### Example
```bash
curl -X PUT https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43/billing_account \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "set_id": 123456 }'
```

### Response
```json
{ "uuid": "438ac62f-e97b-4ef0-8940-507b9e94af43", "display_name": "my new LB Name", "billing_account_id": 123456 }
```

---

## Important Notes

- All load balancer endpoints are location-specific — include the location slug (e.g. `/v1/cyc01/...`) to target a data centre other than the default.
- Set `reserve_public_ip: true` on creation to give the load balancer a public IP; otherwise it is reachable on its `private_address` only.
- Forwarding rules map a `source_port` the load balancer listens on to a `target_port` on the backend targets.
- Targets and forwarding rules can be supplied inline at creation (`rules`, `targets`) or managed afterwards via the dedicated `/targets` and `/forwarding_rules` sub-resources.
- The billing-account change endpoint uses `set_id` (not `billing_account_id`) for the target account ID.
- The rename endpoint requires `display_name`.
