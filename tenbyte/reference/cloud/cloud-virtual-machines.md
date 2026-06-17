# Cloud Virtual Machines

A virtual machine (VM) is the core compute resource in Tenbyte Cloud. VMs are **location-specific** — every VM endpoint accepts an optional `/{slug}/` segment after `/v1/` to choose the data centre (e.g. `/v1/cyc01/user-resource/vm`). Most VM request bodies are form-encoded (`application/x-www-form-urlencoded`).

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/user-resource/vm` | Get VM details |
| POST | `/user-resource/vm` | Create a VM |
| PATCH | `/user-resource/vm` | Modify a VM (name, vcpu, ram) |
| DELETE | `/user-resource/vm` | Delete a VM |
| GET | `/user-resource/vm/list` | List all VMs |
| PATCH | `/user-resource/vm/user` | Change a VM user's password |
| POST | `/user-resource/vm/start` | Start a VM |
| POST | `/user-resource/vm/stop` | Stop a VM |
| POST | `/user-resource/vm/reinstall` | Reinstall OS from a base image |
| POST | `/user-resource/vm/rebuild` | Rebuild storage from a replica |
| POST | `/user-resource/vm/clone` | Clone a VM |
| POST | `/user-resource/vm/backup` | Toggle automatic backups |
| POST | `/user-resource/vm/boot_iso_media` | Boot rescue/installation media |
| POST | `/user-resource/vm/ip/public` | Reserve a public IP (deprecated) |
| DELETE | `/user-resource/vm/ip/public` | Release a public IP (deprecated) |
| GET | `/user-resource/vm/replica` | List storage replicas |
| POST | `/user-resource/vm/replica` | Create a replica |
| DELETE | `/user-resource/vm/replica` | Delete a replica |
| GET | `/user-resource/host_pool/list` | List resource (host) pools |

---

## List VMs

```http
GET /user-resource/vm/list
```

```bash
curl https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/list \
  -H "apikey: <YOUR_API_KEY>"
```

```json
[
  {
    "uuid": "fc880f74-cf03-4a7a-93da-74c506157023",
    "name": "Ubuntu-16-04",
    "os_name": "ubuntu",
    "os_version": "16.04",
    "status": "running",
    "vcpu": 2
  }
]
```

---

## Get VM Details

```http
GET /user-resource/vm
```

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `uuid` | string | UUID of the virtual machine |

```bash
curl "https://api.tenbytecloud.com/v1/cyc01/user-resource/vm?uuid=f80b1d62-ffe4-43ef-9210-60f05445456a" \
  -H "apikey: <YOUR_API_KEY>"
```

```json
{
  "id": 7,
  "uuid": "f80b1d62-ffe4-43ef-9210-60f05445456a",
  "name": "Windows-2016",
  "hostname": "hostname",
  "os_name": "windows",
  "os_version": "2016",
  "vcpu": 2,
  "memory": 4096,
  "status": "running",
  "backup": true,
  "billing_account": 6,
  "private_ipv4": "10.123.8.223",
  "public_ipv6": "2a05:1cc0:10:30::80:fffe"
}
```

---

## Create a VM

```http
POST /user-resource/vm
```

### Request Body (`application/x-www-form-urlencoded`)
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ❌ | VM name (see `name` regex in VM parameters) |
| `os_name` | string | ❌ | Base image OS name (e.g. `ubuntu`, `windows`) |
| `os_version` | string | ❌ | Base image OS version |
| `vcpu` | integer | ❌ | Number of vCPUs |
| `ram` | integer | ❌ | Amount of RAM in MB |
| `disks` | string | ❌ | Main storage size in GB |
| `username` | string | ❌ | Login username |
| `password` | string | ❌ | Login password (see `password` regex in VM parameters) |
| `public_key` | string | ❌ | Single OpenSSH public key line |
| `public_keys` | string | ❌ | Multiple SSH public keys |
| `cloud_init` | string | ❌ | JSON or YAML cloud-init user-data |
| `backup` | boolean | ❌ | Enable automatic backups (default: false) |
| `billing_account_id` | integer | ❌ | Billing account; optional with a restricted token |
| `designated_pool_uuid` | string | ❌ | Resource pool to allocate the VM into |
| `reserve_public_ip` | boolean | ❌ | Reserve a public IP (default: true) |
| `network_uuid` | string | ❌ | Private network to attach |
| `disk_uuid` | string | ❌ | Existing block storage disk to attach |
| `source_uuid` | string | ❌ | Source VM UUID to provision from |
| `source_replica` | string | ❌ | Source replica to provision from |
| `description` | string | ❌ | Human-readable description |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm \
  -H "apikey: <YOUR_API_KEY>" \
  -d "name=web-server&os_name=ubuntu&os_version=22.04-lts&vcpu=2&ram=4096&disks=40&username=admin&password=Sup3rSecret"
```

```json
{
  "uuid": "fc880f74-cf03-4a7a-93da-74c506157023",
  "name": "Ubuntu-16-04",
  "os_name": "ubuntu",
  "os_version": "16.04",
  "status": "running",
  "vcpu": 2,
  "billing_account": 6
}
```

> Validate `vcpu`, `ram`, `disks`, `name`, `username`, and `password` against `GET /api/parameters/vm` before creating — see Cloud Parameters.

---

## Modify a VM

```http
PATCH /user-resource/vm
```

Only `name`, `vcpu`, and `ram` can be changed. **`vcpu` and `ram` can only be changed when the VM is in the `stopped` state.**

### Request Body (`application/x-www-form-urlencoded`)
| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |
| `name` | string | ❌ | New name |
| `vcpu` | integer | ❌ | New vCPU count (VM must be stopped) |
| `ram` | integer | ❌ | New RAM in MB (VM must be stopped) |

```bash
curl -X PATCH https://api.tenbytecloud.com/v1/cyc01/user-resource/vm \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=49c039db-7bcd-4f20-9358-88c4618c547a&vcpu=4&ram=2048"
```

```json
{
  "uuid": "49c039db-7bcd-4f20-9358-88c4618c547a",
  "name": "web-server",
  "vcpu": 4,
  "memory": 2048,
  "status": "stopped"
}
```

---

## Delete a VM

```http
DELETE /user-resource/vm
```

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM to delete |

```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/user-resource/vm \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=fc880f74-cf03-4a7a-93da-74c506157023"
```

---

## Start a VM

```http
POST /user-resource/vm/start
```

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/start \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=fc880f74-cf03-4a7a-93da-74c506157023"
```

---

## Stop a VM

```http
POST /user-resource/vm/stop
```

By default a graceful ACPI shutdown is attempted. Set `force=true` to immediately cut power.

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |
| `force` | boolean | ❌ | Force power-off instead of graceful shutdown (default: false) |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/stop \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=5052bf02-044a-4d35-a803-d6b156f84beb&force=true"
```

```json
{ "uuid": "5052bf02-044a-4d35-a803-d6b156f84beb", "status": "stopped" }
```

---

## Change VM User Password

```http
PATCH /user-resource/vm/user
```

Sets a new password for an existing user on the VM. The VM must be **running**.

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |
| `username` | string | ❌ | Existing user on the VM |
| `password` | string | ❌ | New password |

```bash
curl -X PATCH https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/user \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=fc880f74-cf03-4a7a-93da-74c506157023&username=admin&password=N3wPassw0rd"
```

```json
{ "success": true }
```

---

## Reinstall a VM

```http
POST /user-resource/vm/reinstall
```

Discards the VM's current storage state and overwrites it with an OS base image. **Destructive — all data is lost.**

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |
| `os_name` | string | ❌ | OS name of the base image |
| `os_version` | string | ❌ | OS version of the base image |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/reinstall \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=5aea1842-895f-4bd3-8bd6-e37b2282fb46&os_name=ubuntu&os_version=22.04-lts"
```

---

## Rebuild from a Replica

```http
POST /user-resource/vm/rebuild
```

Discards the VM's current storage state and restores it from a specified replica.

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |
| `replica_uuid` | string | ❌ | Replica to restore from |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/rebuild \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=5aea1842-895f-4bd3-8bd6-e37b2282fb46&replica_uuid=f80b1d62-ffe4-43ef-9210-60f05445456a"
```

---

## Clone a VM

```http
POST /user-resource/vm/clone
```

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the source VM |
| `name` | string | ❌ | Name for the clone |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/clone \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=fc880f74-cf03-4a7a-93da-74c506157023&name=web-server-clone"
```

```json
{ "uuid": "d582f16a-013b-4a23-8463-c66bbbc96c43", "name": "Name of the Clone", "status": "running" }
```

---

## Toggle Auto Backup

```http
POST /user-resource/vm/backup
```

Toggles automatic backups on or off for a VM.

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/backup \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=f80b1d62-ffe4-43ef-9210-60f05445456a"
```

```json
{ "uuid": "f80b1d62-ffe4-43ef-9210-60f05445456a", "name": "Ubuntu-16-04", "backup": false, "status": "running" }
```

---

## Boot Rescue / Installation Media

```http
POST /user-resource/vm/boot_iso_media
```

Launches the VM with a live OS image attached as a CD-ROM device for booting. The boot-media mode is enabled for a **single launch only**. List available boot images with `GET /config/boot_images` (see Cloud Parameters).

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |
| `boot_image_uuid` | string | ❌ | Boot media image UUID |
| `boot_image_repository` | string | ❌ | `private` or `platform` (default: `platform`) |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/boot_iso_media \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=f80b1d62-ffe4-43ef-9210-60f05445456a&boot_image_uuid=e3a5f2d6-7d15-11f0-85ba-047bcbc1cb26&boot_image_repository=platform"
```

---

## Public IP (Deprecated)

> **Deprecated** — use the Floating IP API (`/network/ip_addresses`) instead.

### Reserve a public IP

```http
POST /user-resource/vm/ip/public
```

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/ip/public \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=fc880f74-cf03-4a7a-93da-74c506157023"
```

### Release a public IP

```http
DELETE /user-resource/vm/ip/public
```

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |

```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/ip/public \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=fc880f74-cf03-4a7a-93da-74c506157023"
```

---

## Replicas

A replica is a point-in-time copy of a VM's block storage, used for rebuilds.

### List replicas

```http
GET /user-resource/vm/replica
```

| Parameter | Type | Description |
|---|---|---|
| `uuid` | string | UUID of the VM (query) |
| `r_type` | string | Replica type filter (query) |

```bash
curl "https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/replica?uuid=f80b1d62-ffe4-43ef-9210-60f05445456a" \
  -H "apikey: <YOUR_API_KEY>"
```

### Create a replica

```http
POST /user-resource/vm/replica
```

| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ❌ | UUID of the VM |

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/replica \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=f80b1d62-ffe4-43ef-9210-60f05445456a"
```

```json
{ "uuid": "f80b1d62-ffe4-43ef-9210-60f05445456a", "type": "block" }
```

### Delete a replica

```http
DELETE /user-resource/vm/replica
```

| Field | Type | Required | Description |
|---|---|---|---|
| `replica_uuid` | string | ❌ | UUID of the replica |

```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/replica \
  -H "apikey: <YOUR_API_KEY>" \
  -d "replica_uuid=f80b1d62-ffe4-43ef-9210-60f05445456a"
```

```json
{ "success": true }
```

---

## List Resource Pools

```http
GET /user-resource/host_pool/list
```

Returns the pools available for running compute resources in a location. Use a pool's `uuid` as `designated_pool_uuid` when creating a VM.

```bash
curl https://api.tenbytecloud.com/v1/cyc01/user-resource/host_pool/list \
  -H "apikey: <YOUR_API_KEY>"
```

```json
[
  {
    "uuid": "4820b11f-82c9-4313-a1ef-14d6039981db",
    "name": "General",
    "description": "A server class for a wide range of purposes",
    "is_default_designated": true,
    "created_at": "2022-12-28 13:50:52"
  }
]
```

---

## Important Notes

- **All VM endpoints are location-specific.** Route requests to the slug of the data centre where the VM lives (e.g. `/v1/cyc01/...`). Without a slug, the default location is used.
- **`vcpu` and `ram` can only be changed while the VM is stopped.** Stop the VM with `POST /user-resource/vm/stop` before patching these fields, then start it again.
- **Windows VMs require a minimum of 2 vCPU and 1024 MB RAM.** Smaller allocations are rejected.
- `reinstall` and `rebuild` are destructive — they discard the VM's current storage state. Create a replica first if you need a recovery point.
- Boot media mode (`boot_iso_media`) applies to a single launch only; the next boot returns to normal disk boot.
- `POST`/`DELETE /user-resource/vm/ip/public` are deprecated — use the Floating IP API (`/network/ip_addresses`) for new integrations.
- Validate creation parameters against `GET /api/parameters/vm` before calling `POST /user-resource/vm`.
