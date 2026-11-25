---
title: Upgrade Guide
description: Migration instructions for upgrading between major and minor versions of Kyro CMS.
---

# Upgrade Guide

Kyro CMS follows [semantic versioning](https://semver.org/). Future breaking changes and migration steps will be documented here.

---

## v0.15.0

Upgrade Core and Admin together to 0.15.0. Use Studio 0.2.0 for the matching renderer and Create 0.12.76 when generating new projects. Other packages retain independent versions.

**Breaking change:** Studio is now globally opt-in with `studio: { enabled: true }`. With Studio omitted or disabled, layout choices/settings are hidden and saved wrappers remain read-only; public delivery returns content only. Enabling Studio returns the full layout tree. Audit frontend consumers before changing mode. Saved documents are never flattened merely by toggling configuration.

REST and GraphQL request URLs accept `?representation=content`. tRPC find/findByID accept `representation: "content"`. `full` is rejected in headless mode. The authenticated admin retains a private canonical representation for safe editing.

Flatten documents explicitly through **More actions → Convert / recover**. One protected snapshot per document is saved before conversion and replaced on a later conversion; conversion and recovery create drafts without publishing. Supported adapters add the `recovery` column/field automatically when initializing version storage. Normal retention does not remove the slot; explicit history/document deletion does. Unsupported adapters cannot convert. See [Studio](../guides/studio#explicit-conversion-and-recovery).

Layout controls are grouped into Content / Design / Misc. Typography offers a curated Google Fonts selector; selected fonts are fetched from Google, so self-hosted deployments with a restrictive CSP must permit the font stylesheet/font hosts or use system/site fonts. CSS editing accepts declarations only, not selectors or at-rules.

Existing collection draft settings are preserved. Newly generated posts/pages default to drafts with explicit settings taking precedence. Confirm `versions.drafts: true` for editorial collections that need isolation. Immediate-save collections now show Save changes.

Public frontend reads using authenticated credentials should pass `draft=false`. The editor deliberately loads drafts to continue work after refresh.

Custom selectors replace native menus in the admin. Menus match field width and retain borders. Keyboard navigation, outside dismissal, and reduced-motion preferences remain supported. Audit-event details now expand inline.

Crop and hotspot settings retain originals. Custom frontend renderers must apply metadata through the resize endpoint or their own rendering pipeline. See [Media storage](../guides/media-storage).

## v0.14.0

- **Kyro Studio Opt-In (`@kyro-cms/core` v0.14.0, `@kyro-cms/admin` v0.14.0)**: Collections opting into visual page composition via `admin.studio: { field: "content" }` now enforce recursive layout grammar and resource bounds on all REST, GraphQL, and tRPC writes. Standard collections without `admin.studio` remain unaffected.
- **Optimistic Concurrency Control (`@kyro-cms/core` v0.14.0)**: Clients sending `If-Match` or `baseUpdatedAt` on updates will receive HTTP `409 CONCURRENT_MODIFICATION` with `latestDoc` if the document changed since load. Admin editors automatically retain local state on conflict.
- **Public Form Submissions (`@kyro-cms/core` v0.14.0)**: Frontends rendering Studio `formBlock` components should submit to `POST /api/forms/:id/submit` instead of writing directly to `/api/form-entries`. Anonymous direct access to `/api/form-entries` remains disabled.
- **Media Placement Crop & Hotspot (`@kyro-cms/core` v0.14.0, `@kyro-cms/studio` v0.1.0)**: Existing scalar string media IDs (`"media-1"`) and string arrays continue to work unchanged. Per-placement transforms (`{ id, metadata: { crop, hotspot } }`) are automatically preserved through validation, storage, population, and `/api/media/resize`, and collapse back to scalar IDs when cleared.

## v0.13.10

- **Config Transpilation Externalization (`@kyro-cms/admin` v0.13.7)**: The admin integration's background config loader now treats all packages as external during build. No action required; projects using `defineKyroConfig` with storage or server adapters will automatically avoid dynamic require errors.
- **Local SQLite Adapter Directory Provisioning (`@kyro-cms/core` v0.13.10)**: `createLocalAdapter({ path: "./data/kyro.db" })` now automatically creates missing target directories and resolves paths properly when commands run from subprojects. No manual `fs.mkdirSync` or path manipulation needed in user configs.

## v0.13.9

- **Icon Pre-bundling & Hydration Resiliency (`@kyro-cms/admin` v0.13.6)**: The `kyroAdmin` integration now automatically configures Vite dependency pre-bundling for `lucide-react` and `@heroicons/react`. This prevents ad blockers and privacy extensions from blocking icon files (such as `fingerprint.js`) on fresh projects. No manual Vite configuration or ad-blocker whitelisting is needed.

## v0.13.8

- **Storage Driver Dynamic Loading (`@kyro-cms/core` v0.13.8, `@kyro-cms/admin` v0.13.5)**: Unstorage IndexedDB drivers are now loaded asynchronously upon client interaction. Projects running SSR or `astro dev` will no longer evaluate browser drivers on the server, and `idb-keyval` is bundled directly into package dependencies without requiring manual application-level installation.

## v0.13.7

- **MongoDB Client Caching (`@kyro-cms/core` v0.13.7)**: MongoDB adapter queries now utilize pooled and globally cached client handles. No manual configuration updates are required.

## v0.13.6

- **Consolidated Field Helpers (`@kyro-cms/core` v0.13.6)**: `flattenFields` and `processBlocksUploadFields` are now exported from `@kyro-cms/core` utilities. Internal schema processors and database adapters automatically utilize the unified helpers without breaking changes to existing collection configurations.
- **Automated URL Health Auditing (`@kyro-cms/core` v0.13.6)**: The Content Health auditor automatically checks link syntax for text fields with URL formatting or names (`url`, `link`) in addition to explicit `url` fields.
- **Admin View Optimization (`@kyro-cms/admin` v0.13.4)**: `ListView` and `CompactListView` now share `flattenAdminFields` for recursive field flattening. Heavy editor modals load lazily with `<Suspense>` fallbacks, reducing initial admin page load overhead.

## v0.13.5

- **Modular Sidebar Architecture (`@kyro-cms/admin` v0.13.3)**: `Sidebar.astro` has been decomposed into dedicated sub-components (`SidebarHeader`, `ProjectSwitcher`, `SidebarNav`, `SidebarNavItem`, `SidebarIcon`, `SidebarFooter`, and `sidebar-client.ts`). No migration steps or manual import updates are required.
- **Live Content Health Diagnostics (`@kyro-cms/core` v0.13.5, `@kyro-cms/admin` v0.13.3)**: Real-time link validation and dynamic collection scoring are automatically enabled on `/admin/content-health`.
- **Scaffolding CLI Update (`@kyro-cms/create` v0.12.74)**: Generated `.env` files now format string credentials safely with double quotes, and generated passwords exclude `#` characters for parser compatibility.

## v0.13.4

- **Experimental Feature Configuration (`@kyro-cms/core`)**: You can now explicitly configure experimental features via the `experimental` property in `defineKyroConfig`:
  ```typescript
  export default defineKyroConfig({
    // ...
    experimental: {
      websockets: true,
      aiAssistant: true,
      vectorSearch: true,
      designTokens: true,
    },
  });
  ```
- **Experimental Packages (`@kyro-cms/mcp` v0.13.2, `@kyro-cms/ai` v0.13.1)**: Packages have been tagged with experimental status. No breaking changes or migration steps are required for existing installations.

## v0.13.2

- **Dynamic Icon Rendering Engine (`@kyro-cms/admin`, `@kyro-cms/core`)**: Added `DynamicIcon` component with support for cross-library icon rendering, interactive `IconPickerModal`, icon picker form fields, and updated schema override path traversal logic.
- **Model Context Protocol Enhancements (`@kyro-cms/mcp`)**: Updated MCP stdio transport, JSON-RPC protocol refinements, schema scaffolding tools, and configuration validation utilities.

## v0.13.1

- **Admin UI Code Splitting & Performance**: Optimized chunk distribution and lazy loading for heavy admin views and dashboards.
- **Dependency & Package Resolvers**: Improved package installation and workspace dependency linking across monorepo packages.

## v0.13.0

- **Model Context Protocol Server (`@kyro-cms/mcp`)**: New official package enabling LLMs and AI coding agents (Claude Desktop, Cursor, Antigravity) to query collections, mutate documents, inspect schemas, and scaffold Astro components. Add to your project via `pnpm add -D @kyro-cms/mcp`.
- **Multiplayer Presence & Real-Time Collaboration**: Real-time presence indicators and collaborative awareness are powered by the native WebSocket server. Ensure your Astro adapter supports persistent WebSocket connections (e.g. Node or Cloudflare Durable Objects).
- **Design Tokens API**: Dynamic CSS and token JSON endpoints are now available under `GET /api/tokens` and `GET /api/tokens.css` without requiring custom route configurations.
- **Content Health Dashboard**: The audit engine is now available at `/admin/content-health` for real-time SEO, accessibility, and schema health reports.

## v0.12.72
- **CLI Scaffolding Scope**: Standardized scaffolding package on `@kyro-cms/create`. Projects can now be generated using `pnpm create @kyro-cms@latest`.

## v0.12.71

- **Search & UI Refinements**: Non-breaking maintenance release improving quick search title resolutions and UI dashboard spacing. No migration steps required.

## v0.12.70

- **Zero-Config Browser Shims**: `@kyro-cms/admin` automatically injects SSR-aware browser shims into Vite so users do not need manual aliases or `events` polyfills in their `astro.config.mjs`.
- **Scaffolding CLI**: `@kyro-cms/create` now generates boilerplate instantaneously without running package installation during initialization.

## v0.12.69

- **Admin Client Islands**: All Admin Dashboard components rendered in Astro pages should use `client:only="react"` instead of `client:load` to prevent SSR serialization mismatches.

## v0.12.68

- **Live Preview System**: Full-width interactive preview viewport with signed 1-hour JWT tokens (`?draft=true&kyroToken=<token>`) and custom `admin.preview` resolvers on collections and `collectionOverrides`.
- **Global & Collection Overrides**: Added `admin.globalOverrides` and deep object traversal for schema overrides. No breaking changes; backward compatible with existing flat string paths.

## v0.12.66

- **Astro 7+ Required**: The `astro` peer dependency is now `^7.1.1`. Astro 5 and 6 are no longer supported. Upgrade your project with `pnpm add astro@latest`.

## v0.12.61

- **`defineKyroConfig` Standardization (Breaking)**: The config export is now exclusively `defineKyroConfig`. If you were importing `defineConfig` from `@kyro-cms/core`, rename it to `defineKyroConfig` to avoid collision with Astro/Vite's own `defineConfig`.
- **`kyro-app.ts` Rebranding**: Internal server init renamed from `hono-app.ts` / `HonoAppOptions` to `kyro-app.ts` / `KyroAppOptions`. Update any direct imports of `HonoAppOptions`.

## v0.12.44

- **ESM Code-Splitting Enabled**: `@kyro-cms/core` now emits split ESM chunks (`splitting: true`). If you previously relied on the monolithic bundle shape, dynamic imports may now resolve differently. Verify any custom Vite/Rollup configurations that reference `dist/` internals.

## v0.12.21

- **Admin Sidebar Minimization**: The admin sidebar now collapses to a 76px icon rail. No config changes required; purely additive.
- **Role-Based Navigation**: Sidebar links are automatically filtered by user role (`super_admin`, `admin`, `editor`, `author`, `customer`). Review role assignments to ensure users see the correct navigation items.

## v0.12.20

- **User Registration Toggle**: A new `Enable User Registration` setting controls access to `POST /api/auth/register` and the `/admin/register` page. Registration is disabled by default on new installs — enable it explicitly in **System Settings** if needed.
- **RBAC Role Protection**: Role changes are now restricted to `super_admin` only. Existing `admin`-level code that modifies user roles via the API will receive `403 Forbidden` responses.

## v0.12.18

- **Dynamic Content Overrides**: Full support for `"<blocksFieldName>.<blockSlug>.<fieldInBlock>"` syntax in `collectionOverrides`.
- **Form State & React Deduplication**: Updated `@kyro-cms/astro` integration to deduplicate `react` and `react-dom` in Vite config.
- **Array Item Titles**: Excluded discriminator keys (`linkType`, `type`, `blockType`, etc.) from being selected as tab titles.

## v0.12.17

- **Dynamic Content Overrides**: Supports path syntax `"<blocksFieldName>.<blockSlug>.<fieldInBlock>"` in `collectionOverrides`.
- **Array Item Tab Titles**: Discriminators (`linkType`, `type`, `blockType`, etc.) are automatically ignored in favor of real title/label/relationship targets.
- **Legacy Tabs Migration**: If migrating from legacy nested tab structures, use `node scripts/flatten-tabs.mjs --execute`.

## v0.12.16

Release of Kyro CMS v0.12.16.
