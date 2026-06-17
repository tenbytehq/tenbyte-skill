# Set Up a Private Network (VPC)

This walkthrough creates a private network, marks it as the account default, and provisions a VM inside it so your instances can talk to each other over private addresses.

## Prerequisites

- A Tenbyte Cloud API key.
- A location slug — this example uses `cyc01`.

---

## Step 1 — Create the network

The create-network endpoint takes the network name as a **query parameter** (`name`) rather than a body.

```bash
curl -X POST "https://api.tenbytecloud.com/v1/cyc01/network/network?name=app-vpc" \
  -H "apikey: <YOUR_API_KEY>"
```

Response:

```json
{
  "name": "app-vpc",
  "uuid": "2e8cd389-27fe-45ce-a63d-d536068659e5",
  "is_default": true
}
```

Note the network `uuid`.

---

## Step 2 — Make it the default network

New VMs that don't specify a network land on the account default. Promote your network with `PUT /network/network/{network_uuid}/default` — no body is required.

```bash
curl -X PUT https://api.tenbytecloud.com/v1/cyc01/network/network/2e8cd389-27fe-45ce-a63d-d536068659e5/default \
  -H "apikey: <YOUR_API_KEY>"
```

Response:

```json
{
  "name": "app-vpc",
  "uuid": "2e8cd389-27fe-45ce-a63d-d536068659e5",
  "is_default": true
}
```

---

## Step 3 — Provision a VM inside the network

Pass the network UUID via `network_uuid` when creating the VM. The VM endpoint uses a **form-encoded** body.

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm \
  -H "apikey: <YOUR_API_KEY>" \
  -d "name=db-01" \
  -d "os_name=ubuntu" \
  -d "os_version=22.04" \
  -d "vcpu=2" \
  -d "ram=4096" \
  -d "username=deploy" \
  -d "password=ChangeMe123!" \
  -d "network_uuid=2e8cd389-27fe-45ce-a63d-d536068659e5"
```

Response:

```json
{
  "billing_account": 6,
  "name": "db-01",
  "os_name": "ubuntu",
  "os_version": "22.04",
  "status": "running",
  "uuid": "fc880f74-cf03-4a7a-93da-74c506157023",
  "vcpu": 2
}
```

The VM now has a private address on `app-vpc` and can reach other VMs on the same network without a public IP.

---

## Notes

- When `network_uuid` is omitted, the VM is placed on the account default network — which is why Step 2 matters.
- Inspect a network's members with `GET /network/network/{network_uuid}`; list all networks with `GET /network/networks`.
- Keeping back-end services (databases, caches) off the public internet and reachable only over the VPC is a sound default.

## Next steps

- Front the network with a load balancer — see `setup-load-balancer.md`.
- Restrict traffic between VMs with a firewall — see `configure-firewall-rules.md`.
