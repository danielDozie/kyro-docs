---
title: Kyro Studio
description: Visual page composition on top of Kyro CMS's canonical headless document model, with recursive validation, OCC, authenticated preview, and delivery coordination.
---

# Kyro Studio

> **Development status:** Active development of Kyro Studio is currently paused. This guide describes the feature as it exists today; its availability and documented behavior remain as described below.

Kyro Studio is an optional visual page composer built directly on top of Kyro CMS's headless engine. Every page remains a **single canonical document** with **one composition field** (`admin.studio.field`, defaulting to `content`), ensuring Design, Content, Settings, and Version History all read and write the exact same data without secondary tables or saved HTML blobs.

## When to use Studio

Use Studio when editors need to compose pages and see their layout as they work. It suits landing pages, campaign pages, and reusable page sections that need visual arrangement rather than a fixed frontend template.

- **See the composition:** select a component in Layers or on the live canvas and edit the same document.
- **Control the design:** adjust structure, spacing, backgrounds, typography, and responsive settings in the inspector.
- **Reuse content:** combine schema-defined components with shared media and relationships.
- **Keep publishing deliberate:** changes sync into drafts; publishing remains a separate action.
- **Keep the data accessible:** page composition stays in structured data, with no separate saved HTML store.

Studio previews the configured component renderer. If your public frontend uses a different renderer or stylesheet, verify the final output there too. If you mainly need reusable content and want presentation entirely in your frontend, use the [Structured editor](./structured-editor).

## Enable Studio globally

In your existing `defineKyroConfig` configuration, set:

```ts
studio: { enabled: true },
```

Keep your existing adapter, authentication, and collection configuration, then restart the application. This enables Studio availability; only eligible collections configured with `admin.studio` use it. Other collections remain in the structured editor.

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

## Your first editing session

1. Open Studio from the sidebar or open a configured collection. Its list, create, and edit routes open in Studio automatically.
2. Use **Insert** on the left to add a page-level component. Use **Add** in a selected component’s Contents to insert inside it.
3. Select a component in Layers or on the canvas. **Component** edits its content; **Design** edits its presentation; **Page** contains document-level settings.
4. Expand nested layers, follow parent breadcrumbs, or close the selected component to return to its parent. The sidebar stays open.
5. Check desktop, tablet, and mobile canvas sizes. Resize or collapse the side panels to give the canvas more room.
6. Wait for draft synchronization or save explicitly, then publish when ready. Undo and Redo restore the relevant editing context along with the change.

Studio is the exclusive authoring workspace for eligible collections while globally enabled. There is no per-document editor switch. The top-level Content view contains document fields; layout composition belongs in the canvas workspace.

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

Enable `versions: { drafts: true }` and `admin.studio` on Studio collections, plus global `studio.enabled`. These collections open exclusively in Studio. Standard list, create, and edit URLs redirect to Studio, including `?view=structured`; there is no editor chooser or switch-editor action. Other collections keep their standard editor. Disabling global Studio restores standard authoring and preserves saved layouts.

The library and inspector can close and resize independently. The insertion library changes column count with panel width. The viewport switcher is a compact menu. Settings excludes the composition content and slug controls shown elsewhere.

Crop and hotspot editing supports selectable output previews and original-image access. See [Media storage](./media-storage) for metadata and delivery parameters.

## Layout and element design

Select an element and open **Design**. Layouts and content elements share the same design controls where those properties apply. The fields available depend on the component schema. Typography is omitted for non-text elements; media controls appear on media elements.

### Colors and backgrounds

Click a color swatch to open the custom picker. Use the color area, hue/opacity sliders, or HEX/RGB values. Keyboard users can adjust saturation and brightness under **Color channels**. **Transparent** keeps an explicit transparent value; **Inherit** clears the setting.

Theme swatches store named references for Primary, Surface, Soft surface, Text, Muted text, and Border. They follow the shared renderer's palette through its `--studio-*` variables. Choosing a custom color replaces that reference with an explicit value. Theme previews in the admin identify the role; a public frontend that overrides the renderer's palette supplies the final token colors.

Background choices expose only their relevant controls. Choose None, Preset, Color, Gradient, Image, or Video where supported. Image/video backgrounds use the media library and can include overlays. Gradients support two to eight stops: edit each color, drag its stop along the strip or type a position, then use the angle dial or numeric value. A media position grid offers all nine anchors.

### Measurements and units

Each measurement has its own unit selector beside the value. Depending on the property, available units include px, rem, em, %, vw, vh, dvw, dvh, ch, ex, in, cm, mm, pt, and pc. Unsupported units are hidden for that property. A unit change keeps the numeric value; it does not guess a conversion.

- Use rem for measurements relative to the root font size, and em relative to the element's font size.
- Use % for relationships to a containing dimension where CSS permits it, or viewport units for viewport-relative sizing.
- Use physical units such as in, cm, mm, pt, or pc when they fit your design. Browsers resolve them as CSS units; they do not guarantee a physical screen measurement.
- Opacity and grid spans use their own numeric scales. Line height is a unitless multiplier; stacking order and flex grow/shrink do not have length units.

Auto, Fill, Fit, and Custom sizing choices reveal exact measurements when needed. Fill uses 100%; Fit uses `fit-content`. Parent constraints and custom CSS still affect the final layout. Grid controls provide visual cell choices and precise numeric entry.

### Spacing, borders, and shadows

Click a side in the padding/margin box to edit that measurement and its unit. Link sides to change them together, or choose a pixel spacing preset. Presets operate on the selected side unless sides are linked. Row and column gaps remain available under **More options**.

Border and corner diagrams let you edit individual edges or corners, with optional linking. Shadow previews offer presets; Custom reveals offsets, blur, spread, and color. Opacity, typography, and other bounded visual properties pair sliders with numeric inputs. Sliders cover useful working ranges; exact inputs remain available for supported values outside those ranges.

### Typography, positioning, and responsive context

Typography includes a font preview and controls for font family, size, weight, line height, tracking, and alignment. See [Fonts and icon selection](#fonts-and-icon-selection) for loading behavior. Position choices reveal a directional offset editor where applicable. Custom IDs, classes, and CSS declarations remain direct inputs. The CSS editor accepts declarations and custom properties; use frontend stylesheets for selectors, pseudo-states, and at-rules.

Desktop, tablet, and mobile contexts show inherited values and explicit overrides. Tablet applies at 1024px and below; mobile applies at 600px and below. Resetting a property removes both its explicit value and its unit in the active context. A theme-token reference remains linked until replaced or reset. Continuous slider, color, gradient-stop, or angle-dial gestures form one undo step.

The icon picker includes library filters, categories, search, and a selected-icon preview. Icon IDs remain available for precise entry.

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
