# Tenbyte Skill

> **Experimental**: This skill is under active development and may change significantly. Use at your own discretion.

A skill package that provides comprehensive documentation and examples for building applications with [Tenbyte](https://www.tenbyte.io/) — a platform offering CDN, Livestream, Video Infrastructure (Vidinfra), and Cloud services.

## What is this?

This is a skill package that can be installed into AI coding assistants (Claude Code, Cursor, Windsurf, etc.) to give them deep knowledge about Tenbyte's platform and APIs. When enabled, your AI assistant can help you:

- Manage and configure CDN distributions, cache rules, access rules, and SSL certificates
- Build and integrate live streaming workflows with stream keys, playback, and webhooks
- Upload, transcode, and deliver video content using Tenbyte's Vidinfra video infrastructure
- Provision and manage cloud resources including VMs, block storage, networks, firewalls, and load balancers

## What's included

```
skills/tenbyte/
├── SKILL.md                        # Skill definition and quick start guide
├── reference/                      # Reference docs covering core concepts per product
│   ├── cdn/
│   │   ├── cdn-overview.md
│   │   ├── cdn-authentication.md
│   │   ├── cdn-distributions.md
│   │   ├── cdn-cache-rules.md
│   │   ├── cdn-access-rules.md
│   │   ├── cdn-ssl-certificates.md
│   │   ├── cdn-origins.md
│   │   ├── cdn-http-headers.md
│   │   ├── cdn-purge-prefetch.md
│   │   └── cdn-analytics.md
│   ├── livestream/
│   │   ├── livestream-overview.md
│   │   ├── livestream-authentication.md
│   │   ├── livestream-streams.md
│   │   ├── livestream-playback.md
│   │   ├── livestream-webhooks.md
│   │   └── livestream-health.md
│   ├── vidinfra/
│   │   ├── vidinfra-overview.md
│   │   ├── vidinfra-authentication.md
│   │   ├── vidinfra-libraries.md
│   │   ├── vidinfra-videos.md
│   │   ├── vidinfra-folders.md
│   │   ├── vidinfra-transcoding-profiles.md
│   │   ├── vidinfra-player-themes.md
│   │   ├── vidinfra-subtitles.md
│   │   ├── vidinfra-thumbnails.md
│   │   ├── vidinfra-chapters.md
│   │   ├── vidinfra-security.md
│   │   ├── vidinfra-webhooks.md
│   │   ├── vidinfra-multipart-upload.md
│   │   └── vidinfra-migration-jobs.md
│   └── cloud/
│       ├── cloud-overview.md
│       ├── cloud-authentication.md
│       ├── cloud-locations.md
│       ├── cloud-virtual-machines.md
│       ├── cloud-block-storage.md
│       ├── cloud-object-storage.md
│       ├── cloud-private-networks.md
│       ├── cloud-floating-ip.md
│       ├── cloud-firewall.md
│       ├── cloud-load-balancer.md
│       └── cloud-parameters.md
└── examples/
    ├── cdn/
    │   ├── create-distribution-with-origin.md
    │   ├── setup-cache-rules.md
    │   ├── configure-access-rules-by-country.md
    │   ├── configure-ip-access-rules.md
    │   ├── assign-ssl-certificate.md
    │   └── purge-cdn-cache.md
    ├── livestream/
    │   ├── create-and-start-stream.md
    │   ├── playback-live-stream.md
    │   ├── reset-stream-key.md
    │   └── handle-stream-webhooks.md
    ├── vidinfra/
    │   ├── create-library-and-upload-video.md
    │   ├── multipart-upload-large-video.md
    │   ├── transcode-with-custom-profile.md
    │   ├── add-subtitles-and-chapters.md
    │   ├── manage-thumbnails.md
    │   ├── secure-video-with-signed-urls.md
    │   ├── customize-player-theme.md
    │   └── migrate-videos-from-vimeo.md
    └── cloud/
        ├── create-vm-with-ssh-key.md
        ├── attach-block-storage-to-vm.md
        ├── setup-private-network.md
        ├── configure-firewall-rules.md
        ├── setup-load-balancer.md
        └── setup-object-storage.md
```

### Reference documentation covers

- **CDN**: Distribution management, origin configuration, cache and access rules, SSL certificates, HTTP headers, purge and prefetch, analytics
- **Livestream**: Stream creation and management, ingest keys, playback URLs, webhook integration, health and ping checks
- **Vidinfra**: Library and folder management, video upload (direct and multipart), transcoding profiles, player themes, subtitles, thumbnails, chapters, security policies, webhooks, and content migration
- **Cloud**: VM lifecycle management, block and object storage, private networking, floating IPs, firewall rules, network load balancers, and resource parameters

### Examples include

- Creating a CDN distribution with a custom origin and cache rules
- Setting up country-based access rules on a CDN endpoint
- Assigning an SSL certificate to a CDN distribution
- Creating and starting a live stream with playback
- Uploading a video to Vidinfra with multipart support
- Transcoding videos with a custom profile
- Migrating video content from Vimeo or YouTube
- Provisioning a VM with SSH key and block storage
- Configuring a firewall and network load balancer for cloud resources

## Installation

```bash
npx skills add tenbytehq/tenbyte-skill
```

This will install the Tenbyte skill into your AI coding assistant.

## Usage

Once installed, your AI assistant will automatically use this knowledge when you ask about Tenbyte-related topics:

- "Create a CDN distribution with a custom origin"
- "Set up access rules to block all countries except Indonesia"
- "Start a live stream and get the playback URL"
- "Upload a video to Vidinfra and generate a thumbnail"
- "Provision a VM with 4 vCPUs and 8GB RAM"
- "Configure a firewall to allow only port 443 inbound"
- "Set up a network load balancer for two VMs"

## Requirements

- A Tenbyte account with API credentials
- An AI coding assistant with skills support (Claude Code, Cursor, Windsurf, etc.)