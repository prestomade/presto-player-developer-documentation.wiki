# BunnyCDN Integration

Presto Player Pro integrates with [Bunny.net](https://bunny.net) for video hosting and delivery. The integration covers two distinct Bunny products: **Bunny Stream** (video encoding and delivery library) and **Bunny Storage** (file storage with CDN pull zones).

---

## Architecture Overview

```
BunnyService (Services/Bunny/BunnyService.php)
  │  Main facade — URL signing, JS vars, user video sync
  │
  ├─ BunnyCDNBlock (Blocks/BunnyCDNBlock.php)
  │    Block that renders Bunny stream videos (public + private)
  │
  ├─ Controllers/
  │   ├─ BunnyStreamController       — library + pull zone setup
  │   ├─ BunnyVideoLibraryController — create/update video libraries
  │   ├─ BunnyVideosController       — upload/list/delete stream videos
  │   ├─ BunnyCollectionsController  — video collection management
  │   └─ BunnyPullZoneController     — fetch/configure pull zones
  │
  ├─ Libraries/
  │   ├─ BunnyApiRequest             — general Bunny API (CDN/storage API)
  │   ├─ BunnyVideoApiRequest        — Bunny Stream API
  │   └─ Services/Bunny/CDNRequest   — CDN/storage HTTP requests
  │
  └─ Models/Bunny/
      ├─ Account                     — account-level settings
      ├─ PullZone                    — pull zone config (ArrayAccess)
      ├─ StorageZone                 — storage zone config (ArrayAccess)
      └─ Collection                  — video collection config (ArrayAccess)
```

---

## Configuration

Bunny account settings (library IDs, API keys, pull zone details, and token auth keys) are stored in `wp_options` and managed through the `SettingModel`-based models listed above (`Account`, `PullZone`, `StorageZone`). Credentials are entered by the site administrator in **Presto Player settings → BunnyCDN** and are never exposed to the frontend.

---

## Public vs Private Videos

Bunny Stream supports two video library types:

| Type | Access | Delivery |
|------|--------|----------|
| Public | Open — no auth | Standard CDN URL |
| Private | Restricted | Time-limited signed URL + token-authenticated HLS |

The `BunnyCDNBlock` checks the video's library type and injects the appropriate playback configuration at render time. For private libraries, the raw storage URL is never sent to the browser — only a short-lived, server-generated URL is delivered.

---

## URL Signing

For private videos, `BunnyService` replaces the raw video URL with a time-limited signed URL before the response reaches the browser. Signing is performed server-side and only runs once the account is fully configured (pull zone, library, and token auth key present).

> The exact signing algorithm, token format, and filter wiring are intentionally not documented here. Extension developers should treat signed URLs as opaque and rely on the documented block attributes and REST responses rather than constructing URLs directly.

---

## Video Upload Flow (Bunny Stream)

1. User uploads via Media Hub block or WP admin
2. `RestBunnyStreamController` receives `POST /bunny-stream/videos`
3. `BunnyVideosController` calls `BunnyVideoApiRequest` to create a video in the library
4. File is uploaded to Bunny Stream via tus or direct upload
5. Bunny transcodes to HLS
6. `presto_player_videos_created` fires → user video ownership is recorded so the Media Hub only shows a user their own videos

---

## Storage API (Legacy)

For direct file storage (not Stream), `Services/Bunny/Storage/StorageAPI.php` handles file upload, deletion, and directory listing against a Bunny storage zone. All storage operations validate the caller's capabilities and the target path before executing.

---

## Setup Checklist

1. Obtain API key from Bunny.net dashboard
2. Create a video library (public or private)
3. In Presto Player settings → BunnyCDN → enter library ID + API key
4. Run the pull zone setup wizard (creates CDN pull zone automatically)
5. For private videos: enable token authentication in Bunny dashboard and copy the token auth key
6. Add `BunnyCDNBlock` to a post and select the video

---

## Related Pages

- [Pro-Plugin-Architecture](Pro-Plugin-Architecture)
- [REST-API-Reference](REST-API-Reference)
- [Settings-Reference](Settings-Reference)
- [Database-Schema](Database-Schema)
