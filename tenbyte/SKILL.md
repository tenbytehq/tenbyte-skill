---
name: tenbyte
description: Comprehensive guide to building applications with Tenbyte's full product suite — CDN, Livestream, Vidinfra (video-on-demand infrastructure), and Cloud. Covers global content delivery, live broadcasting, video hosting and transcoding, cloud compute, object storage, networking, security, webhooks, and API integrations. Whether you are building a video platform, live streaming application, content delivery pipeline, or cloud-native infrastructure, this skill provides the patterns, API references, and code examples needed to ship quickly on Tenbyte.
---

# Tenbyte Platform

Comprehensive reference for building on Tenbyte's full product suite. Tenbyte is a cloud and video infrastructure provider with products accessible through a unified API and dashboard at [console.tenbyte.io](https://console.tenbyte.io), with documentation at [docs.tenbyte.io](https://docs.tenbyte.io).

## Products at a Glance

| Product | Base URL | What it does |
|---|---|---|
| **CDN** | `https://api.tenbyte.io/v1/cdn` | Global content delivery with caching, access rules, SSL, WAAP, and image optimization |
| **Livestream** | `https://api.tenbyte.io/v1/livestream` | Live video ingest (RTMP/SRT), transcoding, HLS/DASH delivery, and webhooks |
| **Vidinfra** | `https://api.tenbyte.io/v1/vidinfra` | Video-on-demand hosting, transcoding, player themes, subtitles, and migration |
| **Cloud** | `https://api.tenbytecloud.com/v1` | VMs, block storage, S3-compatible object storage, VPC, firewalls, and load balancers |

---

## Authentication

### CDN, Livestream, Vidinfra (api.tenbyte.io)
All requests to `api.tenbyte.io` use an API key passed as a request header:
```bash
X-API-Key: <YOUR_API_KEY>
```

### Cloud (api.tenbytecloud.com)
Cloud API requests use a lowercase `apikey` header:
```bash
apikey: <YOUR_API_KEY>
```

API keys are generated from the Tenbyte console. Never expose API keys in client-side code.

---

## Quick Start

### CDN — Create a distribution and serve content
```bash
# Create a distribution
curl -X POST https://api.tenbyte.io/v1/cdn/distributions \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-distribution",
    "domain_type": "system",
    "cache_strategy": "static",
    "host_header": "origin.example.com",
    "waf_mode": "disabled",
    "origin": {
      "name": "my-origin",
      "type": "custom",
      "endpoint": "https://origin.example.com"
    }
  }'

# Add a cache rule
curl -X POST https://api.tenbyte.io/v1/cdn/distributions/{distributionID}/cache-rules \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "cache-images",
    "match_type": "prefix",
    "match_pattern": "/images/*",
    "ttl": 86400
  }'
```

### Livestream — Create and start a live stream
```bash
# Create a stream
curl -X POST https://api.tenbyte.io/v1/livestream/streams \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "my-live-stream" }'

# Response includes stream_key and playback_url
# Use stream_key in your encoder (OBS, FFmpeg, etc.)
# Viewers use playback_url for HLS playback
```

### Vidinfra — Upload and stream a video
```bash
# Create a library
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "My Library", "region": "us-east-1", "usage_type": "vod" }'

# Create a video (returns upload URL)
curl -X POST https://api.tenbyte.io/v1/vidinfra/libraries/{libraryId}/videos \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{ "title": "My First Video" }'
```

### Cloud — Provision a VM
```bash
# List available locations
curl https://api.tenbytecloud.com/v1/config/locations \
  -H "apikey: <YOUR_API_KEY>"

# Create a VM
curl -X POST https://api.tenbytecloud.com/v1/user-resource/vm \
  -H "apikey: <YOUR_API_KEY>" \
  -d "name=web-server&os_name=ubuntu&os_version=22.04&vcpu=2&ram=2048&disks=50&billing_account_id=123"
```

---

## Reference Documentation

### CDN

| File | Description |
|------|-------------|
| [reference/cdn/cdn-overview.md](reference/cdn/cdn-overview.md) | CDN concepts, distribution lifecycle, and base URL structure |
| [reference/cdn/cdn-authentication.md](reference/cdn/cdn-authentication.md) | API key setup and header format for CDN requests |
| [reference/cdn/cdn-distributions.md](reference/cdn/cdn-distributions.md) | Create, update, delete, and patch distributions; toggle WebP |
| [reference/cdn/cdn-origins.md](reference/cdn/cdn-origins.md) | Origin configuration and management per distribution |
| [reference/cdn/cdn-cache-rules.md](reference/cdn/cdn-cache-rules.md) | Cache rule types (prefix, regex), TTL settings, and rule ordering |
| [reference/cdn/cdn-access-rules.md](reference/cdn/cdn-access-rules.md) | Country, IP, referrer, and token-based access control |
| [reference/cdn/cdn-ssl-certificates.md](reference/cdn/cdn-ssl-certificates.md) | Let's Encrypt and custom SSL, certificate assignment and revocation |
| [reference/cdn/cdn-http-headers.md](reference/cdn/cdn-http-headers.md) | Custom HTTP response headers per distribution |
| [reference/cdn/cdn-purge-prefetch.md](reference/cdn/cdn-purge-prefetch.md) | Cache purge and prefetch operations |
| [reference/cdn/cdn-analytics.md](reference/cdn/cdn-analytics.md) | CDN analytics endpoint and available metrics |

### Livestream

| File | Description |
|------|-------------|
| [reference/livestream/livestream-overview.md](reference/livestream/livestream-overview.md) | Livestream concepts, ingest protocols, and delivery formats |
| [reference/livestream/livestream-authentication.md](reference/livestream/livestream-authentication.md) | API key and Bearer token auth for Livestream endpoints |
| [reference/livestream/livestream-streams.md](reference/livestream/livestream-streams.md) | Create, list, get, delete, stop, restart streams and reset stream keys |
| [reference/livestream/livestream-playback.md](reference/livestream/livestream-playback.md) | HLS/DASH playback URLs, player integration, and DVR |
| [reference/livestream/livestream-webhooks.md](reference/livestream/livestream-webhooks.md) | Transcoder status callbacks and webhook event handling |
| [reference/livestream/livestream-health.md](reference/livestream/livestream-health.md) | Ping and health check endpoints for service monitoring |

### Vidinfra

| File | Description |
|------|-------------|
| [reference/vidinfra/vidinfra-overview.md](reference/vidinfra/vidinfra-overview.md) | Vidinfra concepts: libraries, videos, transcoding, and delivery |
| [reference/vidinfra/vidinfra-authentication.md](reference/vidinfra/vidinfra-authentication.md) | API key and Bearer token auth for Vidinfra endpoints |
| [reference/vidinfra/vidinfra-libraries.md](reference/vidinfra/vidinfra-libraries.md) | Library CRUD, metrics, region/usage_type configuration |
| [reference/vidinfra/vidinfra-folders.md](reference/vidinfra/vidinfra-folders.md) | Folder management, bulk move, and delete within libraries |
| [reference/vidinfra/vidinfra-videos.md](reference/vidinfra/vidinfra-videos.md) | Video CRUD, search, pull, bulk move, custom ID lookup, timelines |
| [reference/vidinfra/vidinfra-subtitles.md](reference/vidinfra/vidinfra-subtitles.md) | Subtitle/caption upload, update, and delete per video |
| [reference/vidinfra/vidinfra-thumbnails.md](reference/vidinfra/vidinfra-thumbnails.md) | Thumbnail upload, delete, and set default thumbnail |
| [reference/vidinfra/vidinfra-transcoding-profiles.md](reference/vidinfra/vidinfra-transcoding-profiles.md) | Transcoding profile CRUD and marking default profile |
| [reference/vidinfra/vidinfra-player-themes.md](reference/vidinfra/vidinfra-player-themes.md) | Player theme CRUD and marking default player |
| [reference/vidinfra/vidinfra-chapters.md](reference/vidinfra/vidinfra-chapters.md) | Upsert and list video chapters |
| [reference/vidinfra/vidinfra-security.md](reference/vidinfra/vidinfra-security.md) | Library security settings: referrer whitelist, country blacklist |
| [reference/vidinfra/vidinfra-webhooks.md](reference/vidinfra/vidinfra-webhooks.md) | Webhook endpoint CRUD, delivery listing, retry, and transcoding callbacks |
| [reference/vidinfra/vidinfra-multipart-upload.md](reference/vidinfra/vidinfra-multipart-upload.md) | S3 multipart upload: initialize, get part URL, list parts, complete, abort |
| [reference/vidinfra/vidinfra-migration-jobs.md](reference/vidinfra/vidinfra-migration-jobs.md) | Migrate content from Vimeo, YouTube, Bunny and validate credentials |

### Cloud

| File | Description |
|------|-------------|
| [reference/cloud/cloud-overview.md](reference/cloud/cloud-overview.md) | Cloud concepts: locations, billing accounts, location-specific endpoints |
| [reference/cloud/cloud-authentication.md](reference/cloud/cloud-authentication.md) | apikey header format and token management |
| [reference/cloud/cloud-locations.md](reference/cloud/cloud-locations.md) | Available data centre locations and slug-based routing |
| [reference/cloud/cloud-virtual-machines.md](reference/cloud/cloud-virtual-machines.md) | VM lifecycle: create, list, modify, start, stop, clone, reinstall, rebuild, replicas |
| [reference/cloud/cloud-block-storage.md](reference/cloud/cloud-block-storage.md) | Disk CRUD, attach/detach to VMs, resize, and snapshots |
| [reference/cloud/cloud-object-storage.md](reference/cloud/cloud-object-storage.md) | S3-compatible buckets, key management, and S3 API endpoint |
| [reference/cloud/cloud-private-networks.md](reference/cloud/cloud-private-networks.md) | VPC creation, listing, renaming, and setting default network |
| [reference/cloud/cloud-floating-ip.md](reference/cloud/cloud-floating-ip.md) | Floating IP lifecycle, assign/unassign to VMs, services, or load balancers |
| [reference/cloud/cloud-firewall.md](reference/cloud/cloud-firewall.md) | Firewall CRUD, FirewallRule structure, assign/unassign to VMs |
| [reference/cloud/cloud-load-balancer.md](reference/cloud/cloud-load-balancer.md) | Load balancer CRUD, targets, forwarding rules, billing account changes |
| [reference/cloud/cloud-parameters.md](reference/cloud/cloud-parameters.md) | VM parameter constraints, OS images, app catalog images, boot media |

---

## Examples

### CDN

| File | Description |
|------|-------------|
| [examples/cdn/create-distribution-with-origin.md](examples/cdn/create-distribution-with-origin.md) | End-to-end distribution setup with origin and CNAME validation |
| [examples/cdn/setup-cache-rules.md](examples/cdn/setup-cache-rules.md) | Creating prefix and regex cache rules with custom TTLs |
| [examples/cdn/configure-access-rules-by-country.md](examples/cdn/configure-access-rules-by-country.md) | Block all countries except specific ones using access rules |
| [examples/cdn/configure-ip-access-rules.md](examples/cdn/configure-ip-access-rules.md) | Allow or block specific IP ranges via CIDR notation |
| [examples/cdn/assign-ssl-certificate.md](examples/cdn/assign-ssl-certificate.md) | Request Let's Encrypt SSL and assign to a distribution |
| [examples/cdn/purge-cdn-cache.md](examples/cdn/purge-cdn-cache.md) | Programmatically purge and prefetch CDN cache paths |

### Livestream

| File | Description |
|------|-------------|
| [examples/livestream/create-and-start-stream.md](examples/livestream/create-and-start-stream.md) | Create a stream, configure encoder (OBS/FFmpeg), and go live |
| [examples/livestream/playback-live-stream.md](examples/livestream/playback-live-stream.md) | Embed HLS playback in a web page using Video.js or HLS.js |
| [examples/livestream/reset-stream-key.md](examples/livestream/reset-stream-key.md) | Securely rotate a stream key without deleting the stream |
| [examples/livestream/handle-stream-webhooks.md](examples/livestream/handle-stream-webhooks.md) | Handle transcoder status callbacks in a Node.js server |

### Vidinfra

| File | Description |
|------|-------------|
| [examples/vidinfra/create-library-and-upload-video.md](examples/vidinfra/create-library-and-upload-video.md) | Create a library, upload a video, and get a playback URL |
| [examples/vidinfra/multipart-upload-large-video.md](examples/vidinfra/multipart-upload-large-video.md) | S3 multipart upload for large video files with part tracking |
| [examples/vidinfra/transcode-with-custom-profile.md](examples/vidinfra/transcode-with-custom-profile.md) | Create a transcoding profile and apply it to a video |
| [examples/vidinfra/add-subtitles-and-chapters.md](examples/vidinfra/add-subtitles-and-chapters.md) | Upload subtitles and define chapter markers for a video |
| [examples/vidinfra/manage-thumbnails.md](examples/vidinfra/manage-thumbnails.md) | Upload, set default, and delete video thumbnails |
| [examples/vidinfra/secure-video-with-signed-urls.md](examples/vidinfra/secure-video-with-signed-urls.md) | Configure library security and generate signed playback URLs |
| [examples/vidinfra/customize-player-theme.md](examples/vidinfra/customize-player-theme.md) | Create and assign a custom player theme to a library |
| [examples/vidinfra/migrate-videos-from-vimeo.md](examples/vidinfra/migrate-videos-from-vimeo.md) | Validate Vimeo credentials and create a migration job |

### Cloud

| File | Description |
|------|-------------|
| [examples/cloud/create-vm-with-ssh-key.md](examples/cloud/create-vm-with-ssh-key.md) | Add an SSH key and provision a VM in a specific location |
| [examples/cloud/attach-block-storage-to-vm.md](examples/cloud/attach-block-storage-to-vm.md) | Create a disk, attach it to a VM, and resize it |
| [examples/cloud/setup-private-network.md](examples/cloud/setup-private-network.md) | Create a VPC, set it as default, and provision a VM inside it |
| [examples/cloud/configure-firewall-rules.md](examples/cloud/configure-firewall-rules.md) | Create a firewall with inbound rules and assign it to a VM |
| [examples/cloud/setup-load-balancer.md](examples/cloud/setup-load-balancer.md) | Create a load balancer with targets and forwarding rules |
| [examples/cloud/setup-object-storage.md](examples/cloud/setup-object-storage.md) | Create an S3 bucket, generate keys, and connect via AWS SDK |

---

---

## Important Notes

### API Key Security
Never expose API keys in client-side code. All API requests must be made from a server environment. If a key is compromised, regenerate it from the Tenbyte console immediately.

### CDN — Custom Domains vs Tenbyte Subdomains
SSL certificate operations (request, revoke, assign) only apply to **custom domains**. Tenbyte-managed subdomains (`*.tenbytecdn.com`) use shared SSL automatically — no configuration needed.

### CDN — Access Rules Pattern Format
Match patterns must start with `/` and cannot start with `*`. Use `/*` to match all paths. Spaces are not allowed in patterns.

### CDN — WAAP (Web Application & API Protection)
Distributions support a `waf_mode` field set at create/update time: `disabled` (off), `monitoring` (detect and log threats without blocking), or `protection` (actively block malicious requests). It defaults to `disabled` when omitted.

### CDN — Origin Type and Field Names
HTTP/HTTPS origins use `type: "custom"` with an `endpoint` URL (not `type: "http"` / `url`). S3-compatible origins use `type: "s3"` with `bucket`, `region`, credentials, and `endpoint`.

### CDN — Subnet Mask for IP Access Rules
When adding IP-based access rules, always specify a CIDR subnet. Use `/32` for a single IP (e.g. `103.144.201.227/32`) or `/24` for a full subnet range.

### Livestream — Stream Key Security
Stream keys grant broadcast access to a live stream. Treat them as secrets. Use the reset-key endpoint immediately if a key is compromised. Anyone with the key can broadcast to your stream.

### Vidinfra — Library Required Fields
When creating a library, `name`, `region`, and `usage_type` are required. The `region` must match an available storage zone.

### Vidinfra — Multipart Upload Flow
Large video uploads must follow the S3 multipart protocol: initialize → get part URLs → upload parts → complete. Aborting a multipart upload releases the allocated storage. Never leave incomplete uploads without aborting them.

### Vidinfra — Migration Jobs
Before creating a migration job, always call the validate credentials endpoint first to confirm the source platform credentials are valid.

### Cloud — Location-Specific Endpoints
Many Cloud endpoints are location-specific. Prefix the path with `/{slug}/` after `/v1/` to target a specific data centre (e.g. `/v1/cyc01/user-resource/vm`). If no slug is provided, the default location is used.

### Cloud — VM Constraints
- `vcpu` and `ram` can only be changed when the VM is in a **stopped** state
- Disk size can only be increased, never decreased
- Primary/boot disks cannot be deleted while attached
- Windows VMs require a minimum of 2 vCPUs and 1024MB RAM

### Cloud — Firewall Rule Validation
- `direction` must be `inbound` or `outbound`
- `endpoint_spec_type` must be `any` or `ip_prefixes`
- If `endpoint_spec_type` is `ip_prefixes`, `endpoint_spec` must contain valid IP addresses or CIDR ranges
- `port_start` and `port_end` must be between 1 and 65535
- `port_start` cannot be greater than `port_end`