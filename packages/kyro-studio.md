---
title: "@kyro-cms/studio"
description: Shared browser-safe visual page renderer, block registry, reference helpers, preview bridge, and image framing utilities for Kyro Studio.
---

# `@kyro-cms/studio`

`@kyro-cms/studio` (`v0.2.0`) provides the shared, browser-safe React and Astro rendering primitives used by both the Kyro Admin Studio canvas and your public frontend.

## Installation

```bash
pnpm add @kyro-cms/studio
```

## Core Exports

- **`StudioPage` / `KyroStudioPage.astro`**: Renders a canonical page document's block tree using the shared component registry and styles.
- **`imageFrame(width, height, crop, hotspot, aspect)`**: Computes normalized percentage crop windows centered on the active hotspot, matching `/api/media/resize` server-side framing.
- **`isStudioBridgeMessage`**: Type-safe validator for authenticated parent/iframe preview bridge messages (`READY`, `SELECT`, `HOVER`, `DRAFT_UPDATE`, `ACTION`).
- **Reference Collection & Resolution**: Helpers compatible with both `fetchReference(collection, id)` adapters and `POST /api/studio/resolve-references`.
- **Form Rendering Context**: Accepts `StudioContext.renderForm(form, props)` connected to `/api/forms/:id/submit` for public sites while keeping editor previews non-submitting.

## Layouts, fonts and delivery modes in 0.2.0

The renderer supports responsive layout styles, color/gradient/media backgrounds, overlays, dimensions, spacing, typography, positioning, flex/grid sizing, IDs/classes and declaration-only custom CSS. `studioFonts`, `fontStack`, `fontStylesheet` and `pageFontStylesheet` expose the curated Google Fonts catalog, fallback stacks and deduplicated font loading. See [Studio layout styling](../guides/studio#layout-styling).

Global `studio.enabled` determines API delivery shape. Headless content-only delivery unwraps layout nodes without rewriting stored documents; Studio delivery retains them. Explicit conversion and its single protected recovery slot are owned by Core/Admin, not by the renderer. See the [upgrade guide](../reference/upgrade-guide#v0150).

The package ships React/TypeScript and Astro source files for consumer bundlers. Its build command type-checks the source package.
