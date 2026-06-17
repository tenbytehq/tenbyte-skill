# Vidinfra Folders

Folders organize videos within a library into a hierarchy. A folder can be nested under another folder via `parent_id`, or sit at the library root when `parent_id` is null. All folder endpoints are scoped to a single library.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/libraries/{libraryId}/folders` | List folders |
| POST | `/libraries/{libraryId}/folders` | Create a folder |
| GET | `/libraries/{libraryId}/folders/{folderId}` | Get folder details |
| PUT | `/libraries/{libraryId}/folders/{folderId}` | Update a folder |
| DELETE | `/libraries/{libraryId}/folders/{folderId}` | Delete a folder |
| PATCH | `/libraries/{libraryId}/folders/{folderId}/move` | Move a folder to a new parent |
| PATCH | `/libraries/{libraryId}/folders/bulk/move` | Move multiple folders to a new parent |
| POST | `/libraries/{libraryId}/folders/bulk` | Bulk delete folders |

---

## List Folders

```http
GET /libraries/{libraryId}/folders
```

Returns a paginated list of folders in the library. Use the `parent_id` query parameter to list the children of a specific folder.

### Query Parameters
| Parameter | Type | Description |
|---|---|---|
| `parent_id` | string | List folders under this parent. Omit for root-level folders. |

### Example
```bash
curl "https://api.tenbyte.io/v1/vidinfra/libraries/5c59072e-2762-4ae9-889e-4ffbe32f7662/folders" \
  -H "X-API-Key: <YOUR_API_KEY>"
```

### Response
```json
{
  "success": true,
  "message": "Folders Fetched Successfully",
  "data": [
    {
      "id": "fcd82c40-4d0c-4cc7-a357-0774e2cab7b8",
      "name": "Product",
      "created_at": "2025-10-09T16:32:15.870776Z",
      "updated_at": "2025-10-09T16:32:15.870776Z"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "page_size": 20, "total": 1, "total_pages": 1 }
  }
}
```

---

## Create Folder

```http
POST /libraries/{libraryId}/folders
```

Creates a new folder. The `name` field is required. Provide `parent_id` to nest the folder, or omit it (or set null) for a root-level folder.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Display name of the folder |
| `parent_id` | string | ❌ | ID of the parent folder. Use null for root level. |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/314221a1-3cbf-4d3c-846e-f6c22bc43064/folders \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "New Folder" }'
```

### Response
```json
{
  "success": true,
  "message": "Folder Created Successfully",
  "data": {
    "id": "8946e490-2cf3-48d2-82ae-99ab8e65a795",
    "name": "New Folder",
    "library_id": "314221a1-3cbf-4d3c-846e-f6c22bc43064",
    "created_at": "2025-11-10T14:35:09.411038+06:00",
    "updated_at": "2025-11-10T14:35:09.411038+06:00"
  }
}
```

---

## Get Folder Details

```http
GET /libraries/{libraryId}/folders/{folderId}
```

Returns details for a single folder.

### Example
```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/314221a1-3cbf-4d3c-846e-f6c22bc43064/folders/8946e490-2cf3-48d2-82ae-99ab8e65a795 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Update Folder

```http
PUT /libraries/{libraryId}/folders/{folderId}
```

Updates a folder. The `name` field is required.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Display name of the folder |
| `parent_id` | string | ❌ | ID of the parent folder |

### Example
```bash
curl -X PUT https://api.tenbyte.io/v1/vidinfra/libraries/314221a1-3cbf-4d3c-846e-f6c22bc43064/folders/8946e490-2cf3-48d2-82ae-99ab8e65a795 \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Renamed Folder" }'
```

---

## Delete Folder

```http
DELETE /libraries/{libraryId}/folders/{folderId}
```

Deletes a single folder.

### Example
```bash
curl -X DELETE https://api.tenbyte.io/v1/vidinfra/libraries/314221a1-3cbf-4d3c-846e-f6c22bc43064/folders/8946e490-2cf3-48d2-82ae-99ab8e65a795 \
  -H "X-API-Key: <YOUR_API_KEY>"
```

---

## Move Folder

```http
PATCH /libraries/{libraryId}/folders/{folderId}/move
```

Moves a folder under a new parent folder. The folder identified in the path is reparented to `new_parent_id`.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `new_parent_id` | string | ❌ | ID of the new parent folder. Use null to move to the root. |

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/ed286498-36a0-48b0-9211-030ddfed2bc0/folders/a2cf2ed7-90ea-4770-9995-082bc6f96946/move \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "new_parent_id": "5df82c45-defc-4f75-9caa-535c466e9200" }'
```

### Response
```json
{
  "success": true,
  "message": "Folder Updated Successfully",
  "data": {
    "id": "a2cf2ed7-90ea-4770-9995-082bc6f96946",
    "name": "Folder New 2",
    "parent_id": "5df82c45-defc-4f75-9caa-535c466e9200",
    "library_id": "ed286498-36a0-48b0-9211-030ddfed2bc0",
    "created_at": "2025-10-20T15:37:53.084332+06:00",
    "updated_at": "2025-10-20T15:38:52.963289858+06:00"
  }
}
```

---

## Bulk Move Folders

```http
PATCH /libraries/{libraryId}/folders/bulk/move
```

Moves several folders to the same new parent in one request. Both fields are required.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `new_parent_id` | string | ✅ | ID of the new parent folder for all moved folders |
| `folder_ids` | string[] | ✅ | IDs of the folders to move |

### Example
```bash
curl -X PATCH https://api.tenbyte.io/v1/vidinfra/libraries/ed286498-36a0-48b0-9211-030ddfed2bc0/folders/bulk/move \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "new_parent_id": "5df82c45-defc-4f75-9caa-535c466e9200",
    "folder_ids": [
      "a2cf2ed7-90ea-4770-9995-082bc6f96946",
      "8946e490-2cf3-48d2-82ae-99ab8e65a795"
    ]
  }'
```

---

## Bulk Delete Folders

```http
POST /libraries/{libraryId}/folders/bulk
```

Deletes multiple folders in one request. The `folder_ids` array is required.

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `folder_ids` | string[] | ✅ | IDs of the folders to delete |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ed286498-36a0-48b0-9211-030ddfed2bc0/folders/bulk \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "folder_ids": [
      "a2cf2ed7-90ea-4770-9995-082bc6f96946",
      "8946e490-2cf3-48d2-82ae-99ab8e65a795"
    ]
  }'
```

---

## Important Notes

- `name` is required when creating or updating a folder.
- Setting `parent_id` / `new_parent_id` to null places a folder at the library root.
- `POST /folders/bulk` performs a **bulk delete** — it does not create folders.
- The single-folder move endpoint returns the updated folder with its new `parent_id`.
- Bulk move and bulk delete require non-empty ID arrays; `new_parent_id` and `folder_ids` are both required for bulk move.
