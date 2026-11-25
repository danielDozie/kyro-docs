---
title: Kyro Studio
description: Visual page composition on top of Kyro CMS's canonical headless document model, with recursive validation, OCC, authenticated preview, and delivery coordination.
---

# Kyro Studio

Kyro Studio is an optional visual page composer built directly on top of Kyro CMS's headless engine. Every page remains a **single canonical document** with **one composition field** (`admin.studio.field`, defaulting to `content`), ensuring Design, Content, Settings, and Version History all read and write the exact same data without secondary tables or saved HTML blobs.

## Enabling Studio on a Collection

Opt any collection into Studio in your collection schema via `admin.studio`:

```typescript
export const pagesCollection = {
  slug: "pages",
  versions: { drafts: true },
  admin: {
    studio: {
      field: "content",
    },
  },
  fields: [
    { name: "title", type: "text", required: true },
    { name: "slug", type: "text", required: true, unique: true },
    { name: "content", type: "blocks", blocks: [...] },
  ],
};
```

## Finite Layout Grammar & Server Validation

All REST, GraphQL, and tRPC writes to Studio collections are validated recursively against the collection schema:

- `section` → `container` | `row` | `grid` | leaf content blocks
- `container` → `row` | `grid` | leaf content blocks
- `row` → `column`
- `column` → leaf content blocks | `spacer` | `divider`
- `grid` → `column` | leaf content blocks

The validator enforces resource limits (maximum depth `16`, maximum total nodes `500`), rejects prototype pollution keys (`__proto__`, `constructor`, `prototype`), applies the declared read-only field checks, and returns `400 STUDIO_VALIDATION_ERROR` with exact field-path diagnostics (for example `content.0.children.1.children.0`).

## Draft Isolation & Optimistic Concurrency Control (OCC)

- **Draft Isolation**: Saving with `X-Draft: true` or `?draft=true` updates only the draft revision without affecting published output.
- **OCC**: Pass `If-Match: "<updatedAt>"` or `baseUpdatedAt` in the update payload. Conflicting writes fail with `409 CONCURRENT_MODIFICATION` and return `latestDoc` so editors retain unsaved local changes.

## Studio Backend Endpoints

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/api/studio/capabilities` | `GET` | Returns `StudioSiteCapabilities` (`siteId`, `previewOrigin`, `rendererRevision`, `blockTypes`, `features`). |
| `/api/studio/preview-session` | `POST` | Mints a 15-minute document-scoped HMAC-SHA256 preview token and resolves `publicUrl` / `previewUrl`. |
| `/api/studio/resolve-references` | `POST` | Batches and deduplicates nested media, polymorphic feed, and sanitized public form references. |
| `/api/forms/:id/submit` | `POST` | Public form submission endpoint with honeypot filtering and sliding-window IP rate limiting. |
| `/api/studio/delivery/trigger` | `POST` | Idempotent publish delivery trigger for SSR cache invalidation or SSG rebuilds. |
| `/api/studio/delivery/status/:deliveryId` | `GET` | Polls delivery lifecycle (`draft`, `published`, `delivering`, `live`, `delivery_failed`). |
| `/api/studio/delivery/retry` | `POST` | Retries failed deliveries up to the configured retry limit. |

## Image Placement Crop & Hotspot Pipeline

Upload fields support both backward-compatible scalar IDs (`"media-1"`) and explicit per-placement transforms:

```json
{
  "id": "media-1",
  "relationTo": "media",
  "metadata": {
    "crop": { "x": 10, "y": 10, "width": 80, "height": 80 },
    "hotspot": { "x": 45, "y": 35, "width": 20, "height": 20 }
  }
}
```

Clearing transforms (`crop: null, hotspot: null`) automatically collapses the stored value back to the scalar ID. The `/api/media/resize` delivery endpoint supports remote storage buffers, applies EXIF auto-rotation before crop extraction, and uses the shared `imageFrame` calculation for aspect ratio parity across wide, square, and portrait views.

## Editor workflow

Enable `versions: { drafts: true }` on Studio collections. Open the page collection to choose Studio or the structured editor. The sidebar Studio link leads to this choice. Changing editors shows a layout warning, and pending changes must be saved before navigation.

The library and inspector can close and resize independently. The insertion library changes column count with panel width. The viewport switcher is a compact menu. Settings excludes the composition content and slug controls shown elsewhere.

Crop and hotspot editing supports selectable output previews and original-image access. See [Media storage](./media-storage) for metadata and delivery parameters.

## Layout styling

Layout inspectors group Structure, Spacing, Appearance, Item sizing, Typography, Position, Responsive, and Attributes & CSS. A small diagram illustrates the flow. Individual side spacing is disclosed on demand. Background-specific controls follow the selected preset, color, gradient, image, or video type.

Background image/video fields use the media library. Overlays provide color and opacity, and images support fit and position controls. Layouts support dimensions, borders, radius, opacity, typography, offsets, stacking order, flex sizing, and grid spans. Grid spans use automatic placement on smaller screens.

Tablet overrides apply at 1024px and below, and mobile overrides at 600px and below. Padding, gaps, direction, and grid columns can be overridden.

Custom IDs and classes attach to the layout wrapper. The CSS editor accepts declarations and custom properties for that wrapper, overriding visual controls. Use frontend classes and stylesheets for selectors, pseudo-states, and at-rules. The Icon element uses a searchable Lucide/Heroicons picker.

## Headless mode and content-only APIs

Studio requires the global `studio: { enabled: true }` configuration as well as the collection's `admin.studio` setting. With Studio omitted or disabled, layout choices and design controls are hidden. Existing layout wrappers and settings are preserved as read-only structure, while their content remains editable.

| Mode | Default delivery |
| --- | --- |
| Studio enabled | Full content/layout tree and settings |
| Studio disabled or omitted | Content without layout wrappers or design settings |

This intentionally changes the delivery contract. Switching Studio off changes API response shapes; update frontend consumers before restarting with the new mode. Switching it back on restores access to saved layouts. The editor last used does not decide the mode.

Request content-only output explicitly with `?representation=content` in REST or on the GraphQL request URL. In tRPC, pass `representation: "content"` to find/findByID. Full representation is unavailable in headless mode. Section, Container, Row, Column and Grid are unwrapped, Spacer and Divider are omitted, and block design groups are removed. IDs, content, references, media crop/hotspot metadata and document order are preserved. Authenticated admin sessions retain a private canonical-data representation for safe editing; raw database reads are also canonical.

### Explicit conversion and recovery

On an existing document with drafts enabled, use **More actions → Convert / recover** in its editor header:

1. Wait for edits to sync, then review the affected layout types/counts.
2. Choose **Convert to content only**. A protected recovery version is persisted before the converted draft.
3. Review the draft and publish explicitly when ready. The published document is not changed by conversion.
4. Restore a protected snapshot from the same dialog to recover its layouts into a draft. Recovery does not publish.

Snapshots survive automatic history retention and are never used as autosave slots or mistaken for the latest draft. Explicit document/history deletion still removes them. Stale conversion previews return 409. The feature requires Local, Drizzle or MongoDB adapters' protected-recovery support and document read/update access; unsupported adapters cannot perform conversion.

Flattening follows document order rather than CSS visual ordering, so review multi-column pages before publishing.

| Endpoint | Action |
| --- | --- |
| `GET /api/:collection/:id/composition` | Authenticated conversion summary, revision and protected recovery list |
| `POST /api/:collection/:id/composition` | `{ action: "convert", revision }` creates the protected snapshot and content-only draft |
| `POST /api/:collection/:id/composition` | `{ action: "recover", revision, versionId }` restores a protected snapshot into a draft |

Each document has one protected recovery slot. A later conversion replaces that snapshot with the latest pre-conversion document. Public API projection does not rewrite stored content.


## Fonts and icon selection

In **Design → Typography**, choose the site font, system font, or one of 14 curated Google Fonts. The selector previews the family and only offers weights supported by that family; switching families resets an unsupported weight. Selected families load in Studio and the public renderer through one deduplicated Google Fonts CSS request using `display=swap`. Inheritance/system fonts do not request Google assets. This is a curated selector, not the entire Google Fonts catalog.

The Icon element offers the searchable Lucide/Heroicons picker. Insertion tiles use monochrome icons and labels, with layouts first. Image Caption and Single Image remain distinct block types. Block inspectors place the compact diagram/caption in the header and group fields under Content, Design and Misc.
