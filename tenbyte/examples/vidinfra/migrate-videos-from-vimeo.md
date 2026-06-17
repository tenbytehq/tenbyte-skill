# Migrate Videos from Vimeo

Bring an existing Vimeo catalog into a Vidinfra library. The flow is two steps: validate your Vimeo access token, then create a migration job that pulls and transcodes the videos into your library.

## Prerequisites

- A Tenbyte API key with Vidinfra access.
- A destination library `id` (see [create-library-and-upload-video.md](create-library-and-upload-video.md)).
- A Vimeo access token with permission to read the videos you want to migrate.

All requests use the base URL `https://api.tenbyte.io/v1/vidinfra` and the `X-API-Key` header.

---

## Step 1 — Validate the Vimeo credentials

Before starting a job, confirm the token works. Send the `provider` and a `credentials` object containing the `access_token`.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/migration-jobs/validate \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "vimeo",
    "credentials": {
      "access_token": "<YOUR_VIMEO_ACCESS_TOKEN>"
    }
  }'
```

A valid token returns:

```json
{
  "success": true,
  "message": "Credentials are valid"
}
```

If validation fails, fix the token (scopes or expiry) before continuing — a migration job created with bad credentials cannot pull anything.

---

## Step 2 — Create the migration job

With the credentials confirmed, create the job using the same `provider` and `credentials` shape. Vidinfra connects to Vimeo and begins importing videos into the target library.

```bash
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/migration-jobs \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "vimeo",
    "credentials": {
      "access_token": "<YOUR_VIMEO_ACCESS_TOKEN>"
    }
  }'
```

```json
{
  "success": true,
  "message": "Migration job created successfully"
}
```

The import runs asynchronously. Imported videos appear in the library and are transcoded using the library's default transcoding profile.

---

## Step 3 — Track imported videos

As the job progresses, list the library's videos to watch them arrive and check their `status`.

```bash
curl https://api.tenbyte.io/v1/vidinfra/libraries/ab0507fa-3020-4cfa-8f6a-a5864e65f06c/videos \
  -H "X-API-Key: <YOUR_API_KEY>"
```

Each migrated video processes like a normal upload; once `status` is ready, its playback URLs are available via `GET /libraries/{libraryId}/videos/{videoId}`.

---

## Notes

- Always run the `validate` step first — it catches expired tokens or missing scopes before a job is queued.
- The `provider` field also accepts other sources such as `youtube` and `bunny`; the `credentials.access_token` shape is the same. This walkthrough uses `vimeo`.
- Imported videos inherit the library's default transcoding profile — set that up first if you want a specific encoding ladder ([transcode-with-custom-profile.md](transcode-with-custom-profile.md)).
- Migration is asynchronous; there is no synchronous "done" response — poll the videos list or use webhooks to know when assets are ready.
