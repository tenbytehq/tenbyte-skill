# Configure Firewall Rules

This walkthrough creates a firewall with inbound rules, then assigns it to a VM — controlling exactly which ports and source ranges can reach your instance.

## Prerequisites

- A Tenbyte Cloud API key.
- A VM UUID to protect (see `create-vm-with-ssh-key.md`).

---

## Step 1 — Create a firewall with inbound rules

The firewall endpoint takes a **JSON** body. Each entry in `rules` is a FirewallRule object:

| Field | Type | Description |
|---|---|---|
| `direction` | string | `inbound` or `outbound` |
| `protocol` | string | `tcp`, `udp`, etc. |
| `port_start` | integer | First port in the range |
| `port_end` | integer | Last port in the range (equal to `port_start` for a single port) |
| `endpoint_spec_type` | string | How `endpoint_spec` is interpreted, e.g. `ip_prefixes` |
| `endpoint_spec` | array | Source/destination values matching the spec type (CIDRs for `ip_prefixes`) |

This example allows inbound HTTP/HTTPS from anywhere and SSH only from an internal range:

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/firewalls \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "display_name": "web-firewall",
    "rules": [
      { "direction": "inbound", "protocol": "tcp", "port_start": 80,  "port_end": 80,  "endpoint_spec_type": "ip_prefixes", "endpoint_spec": ["0.0.0.0/0"] },
      { "direction": "inbound", "protocol": "tcp", "port_start": 443, "port_end": 443, "endpoint_spec_type": "ip_prefixes", "endpoint_spec": ["0.0.0.0/0"] },
      { "direction": "inbound", "protocol": "tcp", "port_start": 22,  "port_end": 22,  "endpoint_spec_type": "ip_prefixes", "endpoint_spec": ["10.0.0.0/24"] }
    ]
  }'
```

Response:

```json
{
  "uuid": "2a874f44-310f-4df8-9340-1dc274c2bd51",
  "display_name": "web-firewall",
  "billing_account_id": 123,
  "rules": [
    { "uuid": "db9acadc-91e1-4225-b934-7f264f9f75a2", "direction": "inbound", "protocol": "tcp", "port_start": 80, "port_end": 80, "endpoint_spec_type": "ip_prefixes", "endpoint_spec": ["0.0.0.0/0"] }
  ],
  "resources_assigned": []
}
```

Note the firewall `uuid`.

---

## Step 2 — Assign the firewall to a VM

Attach the firewall using `POST /network/firewalls/{firewallUuid}/vms`. The VM is passed as the **query parameter** `vm_uuid` — no body required.

```bash
curl -X POST "https://api.tenbytecloud.com/v1/cyc01/network/firewalls/2a874f44-310f-4df8-9340-1dc274c2bd51/vms?vm_uuid=ff4b3c1b-998a-48a5-9bf4-5777ee2ae9db" \
  -H "apikey: <YOUR_API_KEY>"
```

Response:

```json
[
  { "resource_type": "vm", "resource_uuid": "ff4b3c1b-998a-48a5-9bf4-5777ee2ae9db" }
]
```

The firewall now governs traffic to that VM. Rules not explicitly allowed are blocked.

---

## Notes

- For a single port, set `port_start` and `port_end` to the same value (e.g. `3306`/`3306` for MySQL).
- `endpoint_spec_type: "ip_prefixes"` expects CIDR strings in `endpoint_spec`; use `0.0.0.0/0` to match any source.
- A firewall can be assigned to multiple VMs — call Step 2 once per VM. `resources_assigned` on the firewall lists every attached resource.
- Remove an assignment with `DELETE /network/firewalls/{firewallUuid}/vms`.

## Next steps

- Update or replace rules with `PUT /network/firewalls/{firewallUuid}`.
- Distribute traffic across protected VMs — see `setup-load-balancer.md`.
