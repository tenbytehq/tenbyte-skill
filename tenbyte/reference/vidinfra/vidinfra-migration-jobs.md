# Vidinfra Migration Jobs

Migration jobs import existing videos into a Vidinfra library from a third-party source provider. Supported sources are **Vimeo**, **YouTube**, and **Bunny**. Each job authenticates with the source provider using an access token, then transfers and re-ingests the videos into your library. Before creating a job you should validate the credentials so the migration does not fail mid-transfer.

## Base URL

```
https://api.tenbyte.io/v1/vidinfra
```

All Vidinfra API endpoints are relative to this base URL. Every request must include the `X-API-Key` header.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/libraries/{libraryId}/migration-jobs/validate` | Validate source provider credentials |
| POST | `/libraries/{libraryId}/migration-jobs` | Create a migration job |

---

## Supported Providers

| Provider | `provider` value | Credential |
|---|---|---|
| Vimeo | `vimeo` | Vimeo API access token |
| YouTube | `youtube` | YouTube/Google API access token |
| Bunny | `bunny` | Bunny Stream API access key |

---

## Validate Credentials

```http
POST /libraries/{libraryId}/migration-jobs/validate
```

Verifies that the supplied access token can authenticate against the source provider. **Always validate before creating a migration job** — this catches expired or wrong-scope tokens before any transfer is started.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `provider` | string | ✅ | Source provider to validate: `vimeo`, `youtube`, or `bunny` |
| `credentials` | object | ✅ | Authentication details for the provider |

### Credentials Object Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `access_token` | string | ✅ | Access token or API key used to authenticate with the provider's API |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/migration-jobs/validate \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "vimeo",
    "credentials": {
      "access_token": "vimeo_pat_8f2c9a1b4d6e7f8a"
    }
  }'
```

### Response
```json
{
  "message": "Credentials are valid",
  "success": true
}
```

---

## Create Migration Job

```http
POST /libraries/{libraryId}/migration-jobs
```

Starts a migration that imports videos from the source provider into the target library. Run **Validate Credentials** first.

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `libraryId` | string | ✅ | Unique identifier of the library |

### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `provider` | string | ✅ | Source provider to migrate from: `vimeo`, `youtube`, or `bunny` |
| `credentials` | object | ✅ | Authentication credentials for the source provider |

### Credentials Object Fields
| Field | Type | Required | Description |
|---|---|---|---|
| `access_token` | string | ✅ | Access token or API key used to authorize migration requests |

### Example
```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/4f0d8c1e-7a2b-4c9d-8e3f-1a2b3c4d5e6f/migration-jobs \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "vimeo",
    "credentials": {
      "access_token": "vimeo_pat_8f2c9a1b4d6e7f8a"
    }
  }'
```

### Response
```json
{
  "message": "Migration job created successfully",
  "success": true
}
```

---

## Important Notes

- **Always validate credentials before creating a job.** Call `POST /migration-jobs/validate` first and only proceed when `success` is `true`.
- The `provider` field accepts `vimeo`, `youtube`, or `bunny`.
- Credentials are passed as `{ "credentials": { "access_token": "..." } }` for every provider — supply the provider's API token or key in `access_token`.
- A migration job runs asynchronously; imported videos enter the standard transcoding pipeline once transferred.
- Use a token with read access to the source account's video library, scoped to the content you intend to migrate.
