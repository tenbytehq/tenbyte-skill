# Set Up a Load Balancer

This walkthrough creates a load balancer, registers VM targets behind it, and adds forwarding rules so external traffic is spread across your instances.

## Prerequisites

- A Tenbyte Cloud API key.
- One or more VM UUIDs to use as targets (see `create-vm-with-ssh-key.md`).
- Optionally, a private network UUID (see `setup-private-network.md`).

---

## Step 1 — Create the load balancer

The create endpoint takes a **JSON** body. You can seed `targets` and `rules` here, but this walkthrough adds them in later steps for clarity.

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/load_balancers \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "display_name": "web-lb",
    "network_uuid": "2e8cd389-27fe-45ce-a63d-d536068659e5",
    "reserve_public_ip": true
  }'
```

Response:

```json
{
  "uuid": "438ac62f-e97b-4ef0-8940-507b9e94af43",
  "display_name": "web-lb",
  "billing_account_id": 130157,
  "private_address": "10.112.231.192"
}
```

Note the load balancer `uuid`.

---

## Step 2 — Add a target

Register a backend with `POST /network/load_balancers/{load_balancer_uuid}/targets`. **JSON** body; both `target_uuid` and `target_type` are required.

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43/targets \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "target_uuid": "145cc106-e067-419a-85fd-333ded30f169",
    "target_type": "vm"
  }'
```

Response:

```json
{
  "created_at": "2022-07-12 14:21:06",
  "target_uuid": "145cc106-e067-419a-85fd-333ded30f169",
  "target_type": "vm",
  "target_ip_address": "10.61.10.2"
}
```

Repeat this call for each VM you want behind the load balancer.

---

## Step 3 — Add a forwarding rule

Map an inbound port to a backend port with `POST /network/load_balancers/{load_balancer_uuid}/forwarding_rules`. **JSON** body; both `source_port` and `target_port` are required.

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/network/load_balancers/438ac62f-e97b-4ef0-8940-507b9e94af43/forwarding_rules \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "source_port": "80",
    "target_port": "8080"
  }'
```

Response:

```json
{
  "source_port": 8080,
  "target_port": 80
}
```

Traffic hitting the load balancer's `source_port` is now distributed across the registered targets on their `target_port`.

---

## Notes

- `reserve_public_ip: true` gives the load balancer a routable address; without it the LB is reachable only on its `private_address`.
- Add one forwarding rule per port mapping (e.g. one for `80`, another for `443`).
- Remove backends and rules with `DELETE .../targets/{TARGET_UUID}` and `DELETE .../forwarding_rules/{RULE_UUID}`.

## Next steps

- Place the load balancer and its targets on the same VPC — see `setup-private-network.md`.
- Restrict which sources can reach the targets — see `configure-firewall-rules.md`.
