# Cloud Block Storage

Block storage disks are persistent volumes that can be created independently, attached to virtual machines, resized, and detached. Disks can be created empty, from an OS base image, from an existing disk, or from a snapshot. This page covers both standalone disk management (`/storage/disks`) and per-VM disk operations (`/user-resource/vm/storage`).

All block storage endpoints are location-specific — prefix the path with a location slug (e.g. `/v1/cyc01/storage/disks`) to target a specific data centre. If omitted, the default location is used.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/storage/disks` | Create a standalone disk |
| GET | `/storage/disks` | List disks |
| GET | `/storage/disks/{disk_uuid}` | Get a single disk |
| PATCH | `/storage/disks/{disk_uuid}` | Modify disk metadata |
| DELETE | `/storage/disks/{disk_uuid}` | Delete a disk and its snapshots |
| POST | `/user-resource/vm/storage` | Create and add a disk to a VM |
| PATCH | `/user-resource/vm/storage` | Resize a VM's disk |
| DELETE | `/user-resource/vm/storage` | Delete an attached disk |
| POST | `/user-resource/vm/storage/attach` | Attach an existing disk to a VM |
| POST | `/user-resource/vm/storage/detach` | Detach a disk from a VM |

---

## Create Disk

```http
POST /storage/disks
```

Creates a new standalone block storage disk. The body is form-encoded (`application/x-www-form-urlencoded`).

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `size_gb` | string | ✅ | Size of disk in GiB |
| `billing_account_id` | integer | ❌ | Required if using a global API token |
| `display_name` | string | ❌ | Descriptive name for the disk |
| `source_image_type` | string | ❌ | One of `OS_BASE`, `DISK`, `SNAPSHOT`, or `EMPTY` (default) |
| `source_image` | string | ❌ | Reference to an image to be copied |

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/storage/disks \
  -H "apikey: <YOUR_API_KEY>" \
  -d "size_gb=50" \
  -d "display_name=Web server data" \
  -d "source_image_type=EMPTY"
```

### Response
```json
{
  "uuid": "05a61876-86f3-4b05-b0ec-53ee6fa03ced",
  "status": "Active",
  "size_gb": 50,
  "source_image_type": "EMPTY",
  "created_at": "2022-09-01T12:03:14.355+0000"
}
```

---

## List Disks

```http
GET /storage/disks
```

Returns the user's disks.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `read_only_bootable` | boolean | If true, returns only disks marked as read-only bootable |

### Example
```bash
curl https://api.tenbytecloud.com/v1/cyc01/storage/disks \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
[
  { "uuid": "05a61876-86f3-4b05-b0ec-53ee6fa03ced", "status": "Active", "size_gb": 50 }
]
```

---

## Get Disk

```http
GET /storage/disks/{disk_uuid}
```

Returns details for a single disk.

### Example
```bash
curl https://api.tenbytecloud.com/v1/cyc01/storage/disks/cef3a629-89b0-40ec-986b-4b6e831f9b64 \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{
  "uuid": "cef3a629-89b0-40ec-986b-4b6e831f9b64",
  "status": "Active",
  "display_name": "Web server main",
  "size_gb": 30
}
```

---

## Modify Disk Info

```http
PATCH /storage/disks/{disk_uuid}
```

Modifies disk metadata. The body is form-encoded.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `billing_account_id` | integer | ❌ | Move the disk to another billing account |
| `display_name` | string | ❌ | New descriptive name |
| `read_only_bootable` | boolean | ❌ | Mark the disk as read-only bootable |

### Example
```bash
curl -X PATCH https://api.tenbytecloud.com/v1/cyc01/storage/disks/05a61876-86f3-4b05-b0ec-53ee6fa03ced \
  -H "apikey: <YOUR_API_KEY>" \
  -d "display_name=Web server backup"
```

### Response
```json
{ "uuid": "05a61876-86f3-4b05-b0ec-53ee6fa03ced", "display_name": "Web server backup" }
```

---

## Delete Disk

```http
DELETE /storage/disks/{disk_uuid}
```

Deletes a disk and all of its snapshots. All data is lost irrecoverably. Returns `204 No Content`.

### Example
```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/storage/disks/cef3a629-89b0-40ec-986b-4b6e831f9b64 \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Add Disk to a VM

```http
POST /user-resource/vm/storage
```

Creates a new disk device of the specified capacity and attaches it to a virtual machine in one step. The body is form-encoded.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ✅ | UUID of the virtual machine |
| `size_gb` | integer | ✅ | Disk capacity in GiB |

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/storage \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=f80b1d62-ffe4-43ef-9210-60f05445456a" \
  -d "size_gb=50"
```

### Response
```json
{ "size": 50, "type": "block", "uuid": "3d91aa31-16ec-44ee-b8b3-22a0bda6559e" }
```

---

## Resize a VM's Disk

```http
PATCH /user-resource/vm/storage
```

Changes the capacity of a disk attached to a VM. The new size **cannot be smaller** than the current size — disks can only be increased. The body is form-encoded.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ✅ | VM UUID |
| `disk_uuid` | string | ✅ | Storage (disk) UUID |
| `size_gb` | integer | ✅ | New capacity in GiB (must be ≥ current size) |

### Example
```bash
curl -X PATCH https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/storage \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=f80b1d62-ffe4-43ef-9210-60f05445456a" \
  -d "disk_uuid=3d91aa31-16ec-44ee-b8b3-22a0bda6559e" \
  -d "size_gb=60"
```

### Response
```json
{ "size": 60, "type": "block", "uuid": "3d91aa31-16ec-44ee-b8b3-22a0bda6559e" }
```

---

## Delete an Attached Disk

```http
DELETE /user-resource/vm/storage
```

Disconnects and completely removes a disk device from a virtual machine. Data is irrecoverably lost. Primary/boot disks cannot be deleted. The body is form-encoded.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ✅ | VM UUID |
| `storage_uuid` | string | ✅ | Disk UUID to delete |

### Example
```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/storage \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=f80b1d62-ffe4-43ef-9210-60f05445456a" \
  -d "storage_uuid=3d91aa31-16ec-44ee-b8b3-22a0bda6559e"
```

### Response
```json
{ "success": true }
```

---

## Attach Disk

```http
POST /user-resource/vm/storage/attach
```

Attaches an existing standalone disk to a virtual machine. The body is form-encoded.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ✅ | VM UUID |
| `storage_uuid` | string | ✅ | Disk UUID |

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/storage/attach \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=f80b1d62-ffe4-43ef-9210-60f05445456a" \
  -d "storage_uuid=3d91aa31-16ec-44ee-b8b3-22a0bda6559e"
```

### Response
```json
{ "uuid": "3d91aa31-16ec-44ee-b8b3-22a0bda6559e", "size": 15 }
```

---

## Detach Disk

```http
POST /user-resource/vm/storage/detach
```

Detaches a disk from a virtual machine. The disk is not deleted — it remains available to attach elsewhere. The body is form-encoded.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `uuid` | string | ✅ | VM UUID |
| `storage_uuid` | string | ✅ | Disk UUID |

### Example
```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/storage/detach \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=f80b1d62-ffe4-43ef-9210-60f05445456a" \
  -d "storage_uuid=3d91aa31-16ec-44ee-b8b3-22a0bda6559e"
```

### Response
```json
{ "success": true }
```

---

## Important Notes

- All block storage endpoints are location-specific — include the location slug (e.g. `/v1/cyc01/...`) to target a data centre other than the default.
- Disk size can only be **increased**. `PATCH /user-resource/vm/storage` rejects a `size_gb` smaller than the current size.
- Primary/boot disks cannot be deleted while attached — only secondary data disks can be removed via `DELETE /user-resource/vm/storage`.
- `POST /user-resource/vm/storage` creates a brand-new disk for the VM; `POST /user-resource/vm/storage/attach` connects an existing standalone disk created via `POST /storage/disks`.
- `DELETE /storage/disks/{disk_uuid}` removes the disk together with all its snapshots — this is irreversible.
- `billing_account_id` is required on creation when using a global (unrestricted) API token.
