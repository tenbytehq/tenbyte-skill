# Cloud Private Networks

A private network (VPC) is an isolated L2 network within a location. Virtual machines and other resources placed on the same private network can communicate over a private subnet. Each user has one network marked as **default**, which new resources join unless another network is specified.

All private network endpoints are location-specific — prefix the path with a location slug (e.g. `/v1/cyc01/network/networks`) to target a specific data centre. If omitted, the default location is used.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/network/network` | Create a private network |
| GET | `/network/networks` | List networks |
| GET | `/network/network/{network_uuid}` | Get network details |
| PATCH | `/network/network/{network_uuid}` | Rename a network |
| DELETE | `/network/network/{network_uuid}` | Delete a network |
| PUT | `/network/network/{network_uuid}/default` | Set a network as default |

---

## Create Private Network

```http
POST /network/network
```

Creates a new private network with a descriptive name. If it is the user's first network, it is automatically set as the default. The name is passed as a query parameter.

### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | ❌ | Descriptive network name |

### Example
```bash
curl -X POST "https://api.tenbytecloud.com/v1/cyc01/network/network?name=network3" \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{ "name": "network3", "uuid": "2e8cd389-27fe-45ce-a63d-d536068659e5", "is_default": true }
```

---

## List Networks

```http
GET /network/networks
```

Lists the user's networks along with the resources on them.

### Example
```bash
curl https://api.tenbytecloud.com/v1/cyc01/network/networks \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
[
  { "name": "Private network B", "uuid": "4e5eadd3-8b11-4c34-812a-2cf97120b628", "is_default": false },
  { "name": "Privat network - default", "uuid": "2e8cd389-27fe-45ce-a63d-d536068659e5", "is_default": true }
]
```

---

## Get Network Details

```http
GET /network/network/{network_uuid}
```

Returns details for a single network, including its VLAN ID and subnet.

### Example
```bash
curl https://api.tenbytecloud.com/v1/cyc01/network/network/50341410-9e88-4af2-a21e-b8c898e33e51 \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{
  "vlan_id": 104,
  "subnet": "10.1.104.0/24",
  "name": "Default network",
  "uuid": "2e8cd389-27fe-45ce-a63d-d536068659e5",
  "is_default": true
}
```

---

## Rename Network

```http
PATCH /network/network/{network_uuid}
```

Changes a network's name. This endpoint accepts a **JSON** body.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | New network name |

### Example
```bash
curl -X PATCH https://api.tenbytecloud.com/v1/cyc01/network/network/4e5eadd3-8b11-4c34-812a-2cf97120b628 \
  -H "apikey: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "My new network name" }'
```

### Response
```json
{ "name": "My new network name", "uuid": "4e5eadd3-8b11-4c34-812a-2cf97120b628", "is_default": true }
```

---

## Set Network as Default

```http
PUT /network/network/{network_uuid}/default
```

Marks the given network as the default. Any other network that was previously default is changed to non-default. No request body is required.

### Example
```bash
curl -X PUT https://api.tenbytecloud.com/v1/cyc01/network/network/4e5eadd3-8b11-4c34-812a-2cf97120b628/default \
  -H "apikey: <YOUR_API_KEY>"
```

### Response
```json
{ "name": "network3", "uuid": "4e5eadd3-8b11-4c34-812a-2cf97120b628", "is_default": true }
```

---

## Delete Network

```http
DELETE /network/network/{network_uuid}
```

Deletes a network. A network can only be deleted if it contains **no resources** and is **not** the default network. Returns an empty `200` response.

### Example
```bash
curl -X DELETE https://api.tenbytecloud.com/v1/cyc01/network/network/4e5eadd3-8b11-4c34-812a-2cf97120b628 \
  -H "apikey: <YOUR_API_KEY>"
```

---

## Important Notes

- All private network endpoints are location-specific — include the location slug (e.g. `/v1/cyc01/...`) to target a data centre other than the default.
- The user's first network is automatically set as default; exactly one network is default at a time.
- The rename endpoint (`PATCH`) uses a **JSON** body, unlike many other Cloud endpoints that use form-encoded bodies.
- A network can be deleted only when it is empty (no attached resources) and is not the default. Promote another network to default first if needed.
- Setting a network as default via `PUT .../default` automatically demotes the previous default.
