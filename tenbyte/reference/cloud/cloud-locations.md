# Cloud Locations

A location is a data centre where Tenbyte Cloud compute and storage resources physically run. Each location is identified by a short `slug` used for slug-based routing. Use the locations endpoint to discover which data centres are available and which one is the default.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/config/locations` | List available locations (data centres) |

---

## List Locations

```http
GET /config/locations
```

Returns the list of available locations. The location endpoint itself is account-wide and is **not** location-specific.

### Example

```bash
curl https://api.tenbytecloud.com/v1/config/locations \
  -H "apikey: <YOUR_API_KEY>"
```

### Response

```json
[
  {
    "slug": "cyc01",
    "display_name": "Cycletown",
    "description": "The original location",
    "country_code": "est",
    "order_nr": 1,
    "is_default": true,
    "is_preferred": false
  },
  {
    "slug": "bus02",
    "display_name": "Busburg",
    "description": "Secondary location",
    "country_code": "est",
    "order_nr": 2,
    "is_default": false,
    "is_preferred": true
  }
]
```

### Response Fields
| Field | Type | Description |
|---|---|---|
| `slug` | string | Short identifier used in slug-based routing (e.g. `cyc01`) |
| `display_name` | string | Human-readable location name |
| `description` | string | Description of the location |
| `country_code` | string | Country code for the data centre |
| `order_nr` | integer | Display ordering number |
| `is_default` | boolean | Whether this location is used when no slug is supplied |
| `is_preferred` | boolean | Whether this location is the preferred/recommended one |

---

## Slug-Based Routing

Resources that physically live in a data centre — virtual machines, block storage disks, replicas, and resource pools — are location-specific. To target a particular data centre, insert the location `slug` immediately **after** the `/v1/` version segment and **before** the resource path:

```
https://api.tenbytecloud.com/v1/{slug}/{resource-path}
```

### Examples

```bash
# List VMs in the cyc01 data centre
curl https://api.tenbytecloud.com/v1/cyc01/user-resource/vm/list \
  -H "apikey: <YOUR_API_KEY>"

# List VMs in the bus02 data centre
curl https://api.tenbytecloud.com/v1/bus02/user-resource/vm/list \
  -H "apikey: <YOUR_API_KEY>"

# Without a slug — uses the default location (is_default: true)
curl https://api.tenbytecloud.com/v1/user-resource/vm/list \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Important Notes

- The slug goes **between** `/v1/` and the resource path, never at the end of the URL.
- When no slug is present, the request is routed to the location marked `is_default`.
- Account-wide endpoints — `/config/locations`, `/user-resource/token`, `/user-resource/ssh_keys`, `/user-resource/user`, and the image catalogues — are global and must **not** be given a slug.
- A resource (such as a VM or disk) exists only in the location where it was created; to manage it, route requests to that same location's slug.
