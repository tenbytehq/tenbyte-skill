# Cloud Parameters & Image Catalogues

Before creating a virtual machine you need two things: the **constraints** that creation parameters must satisfy (min/max sizes, naming rules) and the **catalogue** of OS and boot images you can install. These read-only endpoints provide both. They are account-wide and are **not** location-specific.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/parameters/vm` | VM creation parameter constraints |
| GET | `/config/vm_images` | All VM images (plain OS + app catalogue) |
| GET | `/config/vm_images/plain_os` | Plain OS images only |
| GET | `/config/vm_images/app_catalog` | App Catalogue images only |
| GET | `/config/boot_images` | Bootable ISO / rescue media images |

---

## VM Parameter Constraints

```http
GET /api/parameters/vm
```

Describes the VM creation parameters and their expected and allowed values. Each entry declares a `constraint` type (`range`, `regexp`, or `enum`) and whether the parameter is `mandatory`.

### Example

```bash
curl https://api.tenbytecloud.com/v1/api/parameters/vm \
  -H "apikey: <YOUR_API_KEY>"
```

### Response

```json
[
  {
    "parameter": "disks",
    "type": "integer",
    "constraint": "range",
    "description": "Size of main storage in gigabytes.",
    "mandatory": true,
    "min": 20,
    "max": 240
  },
  {
    "parameter": "name",
    "type": "string",
    "constraint": "regexp",
    "description": "Name of the VM",
    "mandatory": true,
    "expression": "^[0-9a-zA-Z][-0-9a-zA-Z]{2,}[0-9a-zA-Z]$"
  },
  {
    "parameter": "os_name",
    "type": "string",
    "constraint": "enum",
    "description": "OS name of VM base image.",
    "mandatory": true,
    "values": ["centos", "ubuntu", "windows", "debian"]
  },
  {
    "parameter": "os_version",
    "type": "string",
    "constraint": "enum",
    "description": "OS version of VM base image.",
    "mandatory": true,
    "limited_by": "os_name"
  },
  {
    "parameter": "password",
    "type": "string",
    "constraint": "regexp",
    "description": "Password for logging in to the VM.",
    "mandatory": true,
    "expression": "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d).{8,}$"
  },
  {
    "parameter": "ram",
    "type": "integer",
    "constraint": "range",
    "description": "Amount of RAM.",
    "mandatory": true,
    "min": 512,
    "max": 65536
  },
  {
    "parameter": "username",
    "type": "string",
    "constraint": "regexp",
    "description": "Username for logging in to the VM.",
    "mandatory": true
  },
  {
    "parameter": "vcpu",
    "type": "integer",
    "constraint": "range",
    "description": "Number of CPUs.",
    "mandatory": true,
    "min": 1,
    "max": 16
  }
]
```

### Constraint Fields
| Field | Description |
|---|---|
| `parameter` | The VM create field this constraint applies to |
| `type` | Data type (`integer`, `string`) |
| `constraint` | `range` (min/max), `regexp` (pattern), or `enum` (allowed values) |
| `mandatory` | Whether the parameter is required |
| `min` / `max` | Bounds for `range` constraints |
| `expression` | Regex pattern for `regexp` constraints |
| `values` | Allowed values for `enum` constraints |
| `limited_by` | Another parameter that narrows the allowed values (e.g. `os_version` is limited by `os_name`) |

> The values above are illustrative; always read the live endpoint, as constraints can change per platform. Note `password` requires at least one lowercase, one uppercase, one digit, and 8+ characters.

---

## VM Images

```http
GET /config/vm_images
```

Returns the full list of VM images and their versions for the Compute section, including both plain OS images and app-catalogue images.

```bash
curl https://api.tenbytecloud.com/v1/config/vm_images \
  -H "apikey: <YOUR_API_KEY>"
```

```json
[
  {
    "os_name": "almalinux",
    "display_name": "Almalinux",
    "ui_position": 1,
    "is_default": true,
    "is_app_catalog": false,
    "versions": [
      { "os_version": "8", "display_name": "8", "published": true }
    ]
  },
  {
    "os_name": "centos",
    "display_name": "Centos",
    "ui_position": 2,
    "is_default": false,
    "is_app_catalog": true,
    "versions": [
      { "os_version": "7.3.1611", "display_name": "7.3.1611", "published": true }
    ]
  }
]
```

### Image Fields
| Field | Description |
|---|---|
| `os_name` | OS identifier used as `os_name` when creating a VM |
| `display_name` | Human-readable image name |
| `ui_position` | Suggested display order |
| `is_default` | Whether this is the default image |
| `is_app_catalog` | Whether this image comes from the app catalogue |
| `versions[].os_version` | Version identifier used as `os_version` when creating a VM |
| `versions[].published` | Whether the version is available for use |

---

## Plain OS Images

```http
GET /config/vm_images/plain_os
```

Returns only plain operating-system images (no pre-installed applications).

```bash
curl https://api.tenbytecloud.com/v1/config/vm_images/plain_os \
  -H "apikey: <YOUR_API_KEY>"
```

```json
[
  {
    "os_name": "almalinux",
    "display_name": "Almalinux",
    "is_app_catalog": false,
    "versions": [
      { "os_version": "8", "display_name": "8", "published": true }
    ]
  }
]
```

---

## App Catalogue Images

```http
GET /config/vm_images/app_catalog
```

Returns only app-catalogue images (OS images with pre-installed applications).

```bash
curl https://api.tenbytecloud.com/v1/config/vm_images/app_catalog \
  -H "apikey: <YOUR_API_KEY>"
```

```json
[
  {
    "os_name": "centos",
    "display_name": "Centos",
    "is_app_catalog": true,
    "versions": [
      { "os_version": "7.3.1611", "display_name": "7.3.1611", "published": true }
    ]
  }
]
```

---

## Boot Images

```http
GET /config/boot_images
```

Returns the list of available bootable ISO images (rescue and installation media). Use a boot image's `uuid` with `POST /user-resource/vm/boot_iso_media` (see Cloud Virtual Machines).

```bash
curl https://api.tenbytecloud.com/v1/config/boot_images \
  -H "apikey: <YOUR_API_KEY>"
```

```json
[
  {
    "uuid": "e3a5f2d6-7d15-11f0-85ba-047bcbc1cb26",
    "image_name": "systemrescue-12.x-amd64.iso",
    "description": "SystemRescue 12",
    "is_installation_media": false,
    "is_published": true
  }
]
```

### Boot Image Fields
| Field | Description |
|---|---|
| `uuid` | Boot image identifier — pass as `boot_image_uuid` when booting media |
| `image_name` | ISO file name |
| `description` | Human-readable description |
| `is_installation_media` | Whether the image is OS installation media |
| `is_published` | Whether the image is available for use |

---

## Important Notes

- These endpoints are read-only and account-wide — do **not** include a location slug.
- `os_version` allowed values depend on the chosen `os_name` (`limited_by: os_name`); pick a matching `os_name` / `os_version` pair from the image catalogue.
- Use `is_app_catalog` to distinguish plain OS images from app-catalogue images when reading `/config/vm_images`, or call the dedicated `plain_os` / `app_catalog` endpoints.
- Only versions and boot images with `published` / `is_published` set to `true` can be used for VM creation or media boot.
- Always validate `disks`, `ram`, `vcpu`, `name`, `username`, and `password` against `GET /api/parameters/vm` before creating a VM. Remember that Windows VMs additionally require at least 2 vCPU and 1024 MB RAM.
