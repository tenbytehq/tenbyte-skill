# Attach Block Storage to a VM

This walkthrough creates a standalone block-storage disk, attaches it to an existing VM, and updates the disk's metadata.

## Prerequisites

- A Tenbyte Cloud API key.
- An existing VM UUID (see `create-vm-with-ssh-key.md`).

---

## Step 1 — Create a disk

Create an empty block-storage volume. This endpoint uses a **form-encoded** body. `size_gb` is in GiB.

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/storage/disks \
  -H "apikey: <YOUR_API_KEY>" \
  -d "size_gb=50" \
  -d "display_name=web-data" \
  -d "source_image_type=EMPTY"
```

Response:

```json
{
  "uuid": "05a61876-86f3-4b05-b0ec-53ee6fa03ced",
  "status": "Active",
  "size_gb": 50,
  "source_image_type": "EMPTY",
  "created_at": "2022-09-01T12:03:14.355+0000"
}
```

`source_image_type` is one of `OS_BASE`, `DISK`, `SNAPSHOT`, or `EMPTY` (the default). Note the returned disk `uuid`.

---

## Step 2 — Attach the disk to a VM

Attach the disk to a VM. Pass the VM UUID as `uuid` and the disk UUID as `storage_uuid`. **Form-encoded** body.

```bash
curl -X POST https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/storage/attach \
  -H "apikey: <YOUR_API_KEY>" \
  -d "uuid=fc880f74-cf03-4a7a-93da-74c506157023" \
  -d "storage_uuid=05a61876-86f3-4b05-b0ec-53ee6fa03ced"
```

Response:

```json
{
  "uuid": "3d91aa31-16ec-44ee-b8b3-22a0bda6559e",
  "size": 15
}
```

The disk now appears as a block device on the VM. Log in and run `lsblk` to find it, then partition, format, and mount it.

---

## Step 3 — Update the disk

Use `PATCH /storage/disks/{disk_uuid}` to rename a disk, move its billing account, or flag it read-only/bootable. **Form-encoded** body.

```bash
curl -X PATCH https://api.tenbytecloud.com/v1/cyc01/storage/disks/05a61876-86f3-4b05-b0ec-53ee6fa03ced \
  -H "apikey: <YOUR_API_KEY>" \
  -d "display_name=web-server-backup"
```

Response:

```json
{
  "uuid": "05a61876-86f3-4b05-b0ec-53ee6fa03ced",
  "display_name": "web-server-backup"
}
```

---

## Notes

- The attach response's `uuid` identifies the attachment; the disk keeps the UUID returned in Step 1.
- `PATCH /storage/disks/{disk_uuid}` accepts only `display_name`, `billing_account_id`, and `read_only_bootable` — it does **not** resize the disk. Block-storage capacity is fixed at creation time, so size the disk for your needs in Step 1.
- Set `read_only_bootable=true` to mark a disk as a shareable read-only boot source.

## Next steps

- Detach a disk with `POST /user-resource/vm/storage/detach` (same `uuid` / `storage_uuid` fields).
