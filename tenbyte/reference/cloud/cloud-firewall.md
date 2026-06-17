# Cloud Firewall

A firewall is a named set of rules that controls inbound and outbound traffic for the virtual machines it is assigned to. Each firewall holds an array of FirewallRule objects and a list of assigned resources. You create a firewall with its rules, then assign it to one or more VMs.

All firewall endpoints are location-specific — prefix the path with a location slug (e.g. `/v1/cyc01/network/firewalls`) to target a specific data centre. If omitted, the default location is used.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/network/firewalls` | List firewalls |
| POST | `/network/firewalls` | Create a firewall |
| PUT | `/network/firewalls/{firewallUuid}` | Update a firewall |
| DELETE | `/network/firewalls/{firewallUuid}` | Delete a firewall |
| POST | `/network/firewalls/{firewallUuid}/vms` | Assign firewall to a VM |
| DELETE | `/network/firewalls/{firewallUuid}/vms` | Unassign firewall from a VM |

---

## FirewallRule Structure

Rules are passed as objects inside the `rules` array on create/update. Each rule has the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `direction` | string | ✅ | `inbound` or `outbound` |
| `endpoint_spec_type` | string | ✅ | `any` (all sources/destinations) or `ip_prefixes` (a list of CIDRs/IPs) |
| `endpoint_spec` | array | ⚠️ | List of IP prefixes/addresses (e.g. `["10.0.0.0/24", "10.12.34.5"]`). Required when `endpoint_spec_type` is `ip_prefixes` |
| `port_start` | integer | ✅ | Start of port range, `1`–`65535` |
| `port_end` | integer | ✅ | End of port range, `1`–`65535`; must satisfy `port_start <= port_end` |
| `protocol` | string | ✅ | Transport protocol, e.g. `tcp`, `udp` |
| `uuid` | string | ❌ | Rule UUID — returned on read; include it when updating an existing rule |

For a single port, set `port_start` and `port_end` to the same value (e.g. `80`/`80`). When `endpoint_spec_type` is `any`, the rule applies to all sources/destinations and `endpoint_spec` is omitted.

---

## List Firewalls

```http
GET /network/firewalls
```

Returns the firewalls owned by the current user, each with its rules and assigned resources.

### Example
```bash
curl https://api.tenbytecloud.com/v1/cyc01/network/firewalls \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
[
  {
    "uuid": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Web Server Firewall",
    "description": "Firewall for web server instances",
    "billing_account_id": 123,
    "rules": [
      {
        "uuid": "7b3ec3c8-9c7e-4bcb-a1b9-2c8ad37a82c9",
        "protocol": "tcp",
        "direction": "inbound",
        "port_start": 80,
        "port_end": 80,
        "endpoint_spec_type": "ip_prefixes",
        "endpoint_spec": ["10.22.33.0/24", "10.12.34.5"]
      }
    ],
    "resources_assigned": [],
    "created_at": "2025-05-15 10:30:45"
  }
]
```

---

## Create Firewall

```http
POST /network/firewalls
```

Creates a new firewall with a given set of rules. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `display_name` | string | ❌ | Firewall name |
| `billing_account_id` | integer | ❌ | Billing account the firewall is charged to |
| `rules` | array | ❌ | Array of FirewallRule objects (see above) |

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/firewalls \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "display_name": "Database Firewall",
    "billing_account_id": 123,
    "rules": [
      {
        "protocol": "tcp",
        "direction": "inbound",
        "port_start": 3306,
        "port_end": 3306,
        "endpoint_spec_type": "ip_prefixes",
        "endpoint_spec": ["10.0.0.0/24"]
      }
    ]
  }'
```

### Response
```json
{
  "uuid": "2a874f44-310f-4df8-9340-1dc274c2bd51",
  "display_name": "Database Firewall",
  "billing_account_id": 123,
  "rules": [
    {
      "uuid": "db9acadc-91e1-4225-b934-7f264f9f75a2",
      "direction": "inbound",
      "protocol": "tcp",
      "port_start": 3306,
      "port_end": 3306,
      "endpoint_spec_type": "ip_prefixes",
      "endpoint_spec": ["10.0.0.0/24"]
    }
  ],
  "resources_assigned": []
}
```

---

## Update Firewall

```http
PUT /network/firewalls/{firewallUuid}
```

Updates an existing firewall's configuration. This endpoint accepts a **JSON** body. Include the `uuid` on each rule you want to update in place.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ❌ | New firewall name |
| `description` | string | ❌ | New description |
| `rules` | array | ❌ | Array of FirewallRule objects with updated fields |

### Example
```bash
curl -X PUT https://api.tenbytecloud.com/v1/cyc01/network/firewalls/2a874f44-310f-4df8-9340-1dc274c2bd51 \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Database Firewall",
    "description": "Updated firewall for database servers",
    "rules": [
      {
        "uuid": "db9acadc-91e1-4225-b934-7f264f9f75a2",
        "direction": "inbound",
        "protocol": "tcp",
        "port_start": 3306,
        "port_end": 3306,
        "endpoint_spec_type": "ip_prefixes",
        "endpoint_spec": ["10.0.0.0/24", "192.168.5.0/24"]
      }
    ]
  }'
```

### Response
```json
{
  "uuid": "2a874f44-310f-4df8-9340-1dc274c2bd51",
  "display_name": "Database Firewall",
  "rules": [
    {
      "uuid": "db9acadc-91e1-4225-b934-7f264f9f75a2",
      "direction": "inbound",
      "protocol": "tcp",
      "port_start": 3306,
      "port_end": 3306,
      "endpoint_spec_type": "ip_prefixes",
      "endpoint_spec": ["10.0.0.0/24", "192.168.5.0/24"]
    }
  ],
  "resources_assigned": []
}
```

---

## Delete Firewall

```http
DELETE /network/firewalls/{firewallUuid}
```

Deletes a firewall. Returns `204 No Content`.

### Example
```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/network/firewalls/2a874f44-310f-4df8-9340-1dc274c2bd51 \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Assign Firewall to VM

```http
POST /network/firewalls/{firewallUuid}/vms
```

Associates a firewall with a specific virtual machine. The VM is identified by the `vm_uuid` query parameter.

### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `vm_uuid` | string | ❌ | UUID of the virtual machine |

### Example
```bash
curl -X POST "https://api.tenbytecloud.com/v1/cyc01/network/firewalls/2a874f44-310f-4df8-9340-1dc274c2bd51/vms?vm_uuid=ff4b3c1b-998a-48a5-9bf4-5777ee2ae9db" \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
[
  { "resource_type": "vm", "resource_uuid": "ff4b3c1b-998a-48a5-9bf4-5777ee2ae9db" }
]
```

---

## Unassign Firewall from VM

```http
DELETE /network/firewalls/{firewallUuid}/vms
```

Removes the association between a firewall and a virtual machine.

### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `vm_uuid` | string | ❌ | UUID of the virtual machine |

### Example
```bash
curl -X DELETE "https://api.tenbytecloud.com/v1/cyc01/network/firewalls/2a874f44-310f-4df8-9340-1dc274c2bd51/vms?vm_uuid=ff4b3c1b-998a-48a5-9bf4-5777ee2ae9db" \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Important Notes

- All firewall endpoints are location-specific — include the location slug (e.g. `/v1/cyc01/...`) to target a data centre other than the default.
- Each FirewallRule must specify `direction` (`inbound`/`outbound`), `protocol`, a port range (`port_start`/`port_end`, each `1`–`65535` with `port_start <= port_end`), and an endpoint spec.
- Set `port_start` and `port_end` to the same value to allow a single port.
- Use `endpoint_spec_type: "any"` to match all sources/destinations, or `ip_prefixes` together with an `endpoint_spec` list of CIDRs/IPs to restrict the rule.
- `PUT` replaces the firewall configuration — include each rule's `uuid` to update existing rules in place rather than recreating them.
- Assign/unassign use the `vm_uuid` **query parameter**, not a request body.
