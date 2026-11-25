---
title: Media Storage
description: Learn how to handle file uploads, configure storage providers, and use the built-in media library in Kyro CMS.
---

# Media Storage

Kyro CMS includes a robust media management system. It allows you to define collections that handle file uploads, extract metadata, and store files locally or on cloud providers.

## The Upload Field

To allow file uploads in any standard collection, use the `upload` field type:

```typescript
import { defineKyroConfig } from "@kyro-cms/core";

export default defineKyroConfig({
  collections: {
    documents: {
      slug: "documents",
      fields: [
        { name: "title", type: "text", required: true },
        { name: "file", type: "upload" },
      ],
    },
  },
});
```

For managing a shared image library used across multiple collections, use a dedicated Media Collection.

## Media Collections

Kyro provides a pre-built media collection template:

```typescript
import { defineKyroConfig, mediaCollections } from "@kyro-cms/core";

export default defineKyroConfig({
  collections: { ...mediaCollections },
});
```

When you use `mediaCollections`, the Admin UI automatically gains a "Media Library" tab, and any `relationship` field pointing to `media` opens a media picker modal.

## Storage Providers

By default, files are stored on the local filesystem in `/public/uploads`. For production, you can configure cloud storage via the admin **Settings → Storage Settings** page.

### Changing the Storage Provider

1. Go to **Settings → Storage Settings** in the admin dashboard
2. Select your provider: Local, AWS S3, Cloudflare R2, Cloudinary, or FTP
3. Fill in the required credentials and configuration
4. Save — the new provider takes effect immediately

The following providers are built in:

| Provider | Type | Description |
|----------|------|-------------|
| Local | `local` | Filesystem storage (default) |
| AWS S3 | `aws` | Amazon S3-compatible object storage |
| Cloudflare R2 | `r2` | S3-compatible with Cloudflare's global network |
| Google Cloud Storage | `gcs` | GCS S3-compatible gateway |
| DigitalOcean Spaces | `digitalocean` | S3-compatible Spaces |
| Backblaze B2 | `backblaze` | S3-compatible B2 Cloud Storage |
| Wasabi | `wasabi` | S3-compatible hot cloud storage |
| Cloudinary | `cloudinary` | Cloudinary image management |
| FTP/SFTP | `ftp` | FTP and SFTP servers |

### How It Works

When a storage provider is configured:
- New uploads are streamed directly to the provider
- Existing files remain at their original location


## Crop, hotspot, and originals

Crop and hotspot edits save percentage rectangles in media metadata through `PATCH /api/media/:id`. Each rectangle contains `x`, `y`, `width`, and `height`, measured from the image's top-left corner on a 0–100 scale.

The crop defines the allowed region. The hotspot identifies the subject used to position additional framing for a requested aspect ratio. Output dimensions determine the final shape.

1. Open an asset and choose Crop & focus.
2. Drag a crop region or move and resize the hotspot.
3. Click a Wide, Square, or Portrait preview to select that framing. Click it again to retain the free crop.
4. Choose Save edits.

The original file is preserved. The asset panel provides an expandable Original image view, Open original, and Download original. Reset followed by Save edits clears saved transforms.

### Per-placement overrides

Upload values support scalar media IDs and placement metadata.

```ts
const image = {
  id: "media-id",
  metadata: {
    crop: { x: 10, y: 0, width: 80, height: 100 },
    hotspot: { x: 35, y: 20, width: 20, height: 30 },
  },
};
```

This supports separate framing for different uses of one asset. Existing ID values remain supported. Clearing both placement transforms returns the value to its scalar representation.

### Image delivery

`GET /api/media/resize` accepts `url`, output `w` and `h`, crop parameters `cx`, `cy`, `cw`, and `ch`, and hotspot parameters `hx`, `hy`, `hw`, and `hh`. It orients the image before extraction and supports storage-backed image buffers.

For target-aspect focal framing, supply the crop region and both output dimensions. Use `cx=0&cy=0&cw=100&ch=100` to allow the full image. The original asset URL addresses the source file.

Custom headless frontends must request transformed images or apply metadata in their renderer. A raw asset URL alone does not apply saved settings. The Studio renderer forwards transforms to Kyro's image endpoint. Ensure that endpoint is reachable on the frontend origin or adapt URL resolution for a separately hosted CMS.
