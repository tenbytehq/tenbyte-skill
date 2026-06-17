# Create a VM with an SSH Key

This walkthrough adds an SSH public key to your account, picks a location, and provisions a virtual machine in that location — logging in with your key instead of a password.

## Prerequisites

- A Tenbyte Cloud API key (`apikey` header).
- An SSH key pair on your machine. Generate one with `ssh-keygen -t ed25519` if you don't have one.

---

## Step 1 — Add your SSH key

Register your public key so it can be injected into new VMs. This endpoint takes a **JSON** body.

```bash
curl -X POST https://api.tenbytecloud.com/v1/user-resource/ssh_keys \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "laptop-mbp",
    "public_key": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMockPublicKeyData user@host"
  }'
```

Response:

```json
{
  "uuid": "3f8f4c5a-2c6d-4f0a-9a3a-8c9f6e3f1a2b",
  "name": "laptop-mbp",
  "public_key": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMockPublicKeyData user@host",
  "user_id": 268,
  "created_at": "2025-01-12T09:21:33Z"
}
```

Keep the `public_key` line handy — you'll pass it directly when creating the VM.

---

## Step 2 — List available locations

Locations are referenced by their `slug`, which becomes a path segment for location-specific calls.

```bash
curl https://api.tenbytecloud.com/v1/config/locations \
  -H "apikey: <YOUR_API_KEY>"
```

Response:

```json
[
  { "display_name": "Cycletown", "is_default": true,  "is_preferred": false, "order_nr": 1, "slug": "cyc01", "country_code": "est" },
  { "display_name": "Busburg",   "is_default": false, "is_preferred": true,  "order_nr": 2, "slug": "bus02", "country_code": "est" }
]
```

We'll provision into `cyc01`.

---

## Step 3 — Provision the VM

Insert the location slug right after `/v1/`. The VM endpoint expects a **form-encoded** body (`application/x-www-form-urlencoded`). Pass your public key via `public_key`.

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm \
  -H "apikey: <YOUR_API_KEY>" \
  -d "name=web-01" \
  -d "os_name=ubuntu" \
  -d "os_version=22.04" \
  -d "vcpu=2" \
  -d "ram=4096" \
  -d "username=deploy" \
  -d "public_key=ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMockPublicKeyData user@host" \
  -d "reserve_public_ip=true"
```

Response:

```json
{
  "billing_account": 6,
  "name": "web-01",
  "os_name": "ubuntu",
  "os_version": "22.04",
  "status": "running",
  "uuid": "fc880f74-cf03-4a7a-93da-74c506157023",
  "vcpu": 2
}
```

Once `status` is `running` and a public IP is assigned, connect with:

```bash
ssh deploy@<public-ip>
```

---

## Notes

- `public_key` takes a single OpenSSH key line. To inject several keys at once, use `public_keys` instead.
- `ram` is in MiB (`4096` = 4 GiB); `vcpu` is a whole-number core count.
- If you omit `public_key`/`public_keys`, supply a `password` so the instance is reachable.
- Set `reserve_public_ip=true` to get a routable address; otherwise the VM is reachable only on its private network.

## Next steps

- Attach extra block storage — see `attach-block-storage-to-vm.md`.
- Lock the VM down with a firewall — see `configure-firewall-rules.md`.
