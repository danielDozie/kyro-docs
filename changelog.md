# Changelog

All notable changes to **Kyro CMS** are documented here.

## v0.15.0 (2026-11-25)

- Core and Admin move to 0.15.0, Studio to 0.2.0, and Create to 0.12.76. Packages retain independent versions.
- Admin navigation adds compact organization controls, folder hierarchy, collapsed-rail flyouts, account menus, and system/light/dark appearance. Search and dialogs share a neutral dark backdrop, with compact search rows and keyboard-aware scrolling.
- Structured fields use consistent spacing across groups, tabs, and array items. Select controls use custom trigger-width menus with borders, and relationship selections use semantic accent colors.
- Studio offers explicit editor choice, switch warnings, independently resizable panels, adaptive insertion grids, selectable viewport sizes, theme-aware canvas, and simpler settings.
- Media library adds compact grid/list actions and selection feedback, an in-container details panel, preserved-original access, metadata saving, crop/hotspot tools, and selectable wide/square/portrait framing previews.
- Developer pages use compact diagnostics and device rows. Audit-event details expand inline. API-key examples, connection details, and suggested fixes use disclosure. REST and GraphQL playground controls and pane sizing are refined.
- Draft-enabled editors retain Publish changes after saving a draft. Save feedback distinguishes drafts from immediate saves. Newly generated posts and pages default to drafts while respecting explicit configuration.
- The health endpoint reports the core package version instead of a hard-coded legacy value. The publishing script includes the Studio package.
- Guides cover draft isolation, original media access, placement transforms, Studio workflows, and developer tools. Content-health documentation now describes the implemented checks and function signature.
- **Breaking mode contract:** Studio is explicitly enabled globally. Headless mode hides layout authoring, freezes saved layouts, and delivers content-only REST/GraphQL/tRPC responses; Studio mode delivers the full tree. Content-only output can be requested explicitly, while full output is unavailable in headless mode. Configuration switches preserve canonical data but intentionally change response shape.
- **Conversion and recovery:** More actions → Convert / recover previews affected layouts and creates an unpublished converted draft. A single protected pre-conversion recovery slot is reused per document, excluded from draft selection/autosave/history retention, and restored only into a draft. Local, Drizzle and MongoDB adapters support the slot. Current revisions and field/document permissions are checked before conversion or recovery.
- **Layout editing:** Compact Content / Design / Misc tabs separate content from structure, spacing, appearance, sizing, typography, positioning, responsive overrides, IDs/classes and declaration-only CSS. Contextual controls include colors, gradients, media backgrounds, overlays and visual option diagrams. Layouts show Read-only labels when Studio is disabled.
- **Typography and icons:** A curated 14-family Google Fonts selector includes supported weights and previews. Editor and frontend load selected families with deduplicated CSS requests and swap rendering. Font inheritance and system fonts remain available. Icon fields use searchable Lucide/Heroicons choices; block insertion uses centered monochrome icons, layout-first grouping and distinct Image Caption / Single Image choices.
- **Publishing and document tools:** Autosave feedback uses sync states, reload resumes saved drafts, and changed block borders persist until publishing. New drafts show neutral Draft status; only published documents with newer drafts show Published · Modified. History uses compact rows and the latest 15 snapshots. The API tab distinguishes authenticated published/draft responses from local editor data and supports refresh, copy, download and line wrapping.
- **Build and scaffolding:** Fixed generated collection-map keys to use collection slugs, preserved explicit draft opt-outs, added a Studio source type-check build, and moved build cleanup before parallel entries so browser declarations survive.

## v0.14.0 (2026-11-25)

- **Kyro Studio Visual Page Composer (`@kyro-cms/core` v0.14.0, `@kyro-cms/admin` v0.14.0, `@kyro-cms/studio` v0.1.0)**: Introduced Studio as an optional visual page composer operating directly on a single canonical document and composition field (`admin.studio.field`, default `content`), preserving full draft/publish isolation with zero secondary storage or HTML blobs.
- **Recursive Schema Validation & Finite Layout Grammar (`@kyro-cms/core` v0.14.0)**: Added server-side recursive validation across REST, GraphQL, and tRPC write paths enforcing the finite layout hierarchy (`section` → `container`/`row`/`grid`/leaf; `container` → `row`/`grid`/leaf; `row` → `column`; `column` → leaf/`spacer`/`divider`; `grid` → `column`/leaf), prototype-key rejection, depth/node resource bounds (max depth 16, max nodes 500), read-only enforcement, and field-path error reporting (`STUDIO_VALIDATION_ERROR`).
- **Optimistic Concurrency Control & Draft Safety (`@kyro-cms/core` v0.14.0)**: Added `If-Match` / `baseUpdatedAt` concurrency checks (`checkOptimisticConcurrency`) returning HTTP `409 CONCURRENT_MODIFICATION` with `latestDoc` on conflicting edits, preventing stale drafts from overwriting newer revisions.
- **Batched Reference Resolution & Public Form Sanitization (`@kyro-cms/core` v0.14.0)**: Added `POST /api/studio/resolve-references` and recursive relationship population for nested `children` and `elements` blocks with deduplicated queries and automatic sanitization of public form definitions (stripping `entries`, `webhooks`, `secretKey`, and `access`).
- **Public Form Submission Adapter (`@kyro-cms/core` v0.14.0)**: Added `POST /api/forms/:id/submit` and `POST /api/forms/submit` with honeypot spam filtering (`_gotcha`, `hp`, `honeypot`), sliding-window IP rate limiting (`429`), and isolated `form-entries` persistence without exposing `/api/form-entries` to anonymous reads or writes.
- **Connected Site Capabilities, Preview Sessions & Delivery Coordinator (`@kyro-cms/core` v0.14.0)**: Added `GET /api/studio/capabilities`, `POST /api/studio/preview-session` (HMAC-SHA256 document-scoped tokens and root URL resolution), typed bridge message validation (`isStudioBridgeMessage`), and idempotent publish delivery tracking (`/api/studio/delivery/trigger`, `/status/:deliveryId`, `/retry`).
- **Image Placement Crop & Hotspot Pipeline (`@kyro-cms/core` v0.14.0, `@kyro-cms/admin` v0.14.0, `@kyro-cms/studio` v0.1.0)**: Added explicit per-placement `{ id, metadata: { crop, hotspot } }` support alongside backward-compatible scalar IDs, automatic collapse back to scalar IDs when transforms are cleared, remote storage buffer fetching in `/api/media/resize`, EXIF auto-rotation before crop extraction, and `imageFrame` aspect framing parity.

## v0.13.10 (2026-10-14)

- **Local Database Path Auto-Resolution & Directory Provisioning (`@kyro-cms/core` v0.13.10)**: `LocalAdapter.connect()` now automatically detects parent-directory paths (`..`) when running within workspace subpackages (such as `admin/`) and provisions missing target directories via `fs.mkdirSync(dir, { recursive: true })`, preventing `ERR_SQLITE_ERROR: unable to open database file` errors.
- **Admin Esbuild External Package Resolution (`@kyro-cms/admin` v0.13.7)**: Configured `packages: 'external'` in the `kyroAdmin` integration's `esbuild` options. This ensures transitive dependencies and Node built-ins (`node:https`, `@smithy/*`) imported by `defineKyroConfig` remain externalized during runtime config extraction, preventing `Dynamic require of "node:https" is not supported` errors in ESM worker threads.

## v0.13.9 (2026-09-08)

- **Vite Pre-bundling & Ad-Blocker Resiliency (`@kyro-cms/admin` v0.13.6)**: Added `lucide-react`, `@kyro-cms/admin > lucide-react`, and `@heroicons/react` to Vite's `optimizeDeps.include` in the `kyroAdmin` integration. Pre-compiling icon catalogs eliminates unbundled HTTP requests to `icons/fingerprint.js` that trigger false-positive `net::ERR_BLOCKED_BY_CLIENT` errors in ad blockers (uBlock Origin, Brave Shields) and prevents island hydration failures.
- **Icon Dependency Decoupling (`@kyro-cms/admin` v0.13.6)**: Decoupled `DynamicIcon` from common icon exports in `icons.tsx` and updated `CommandPalette` to import it directly, preventing lightweight admin components (`UserMenu`, `Toaster`, `GlobalModal`, `MediaGallery`) from eagerly evaluating the 1,500-icon dynamic catalog on initial page load.

## v0.13.8 (2026-09-08)

- **SSR Module Resolution & Driver Lazy-Loading (`@kyro-cms/core` v0.13.8, `@kyro-cms/admin` v0.13.5)**: Converted static imports of `unstorage/drivers/indexedb` to dynamic imports inside `createBrowserStorage()` and `useAutoFormStore`'s `getStorage()`, preventing Node.js ESM evaluation crashes on missing browser-only peer dependencies during Astro server startup and SSR.
- **Explicit Browser Storage Dependency (`@kyro-cms/core` v0.13.8, `@kyro-cms/admin` v0.13.5)**: Declared `idb-keyval` directly in package dependencies to guarantee runtime availability for client-side IndexedDB persistence without requiring manual installation by end users.

## v0.13.7 (2026-09-08)

- **Global MongoDB Connection Pooling (`@kyro-cms/core` v0.13.7)**: Implemented global `MongoClient` instance caching and customizable connection pool settings to optimize resource utilization and prevent socket exhaustion across serverless and long-running Node.js runtimes.

## v0.13.6 (2026-09-08)

- **Field Normalization & Helper Consolidation (`@kyro-cms/core` v0.13.6)**: Centralized recursive wrapper field flattening (`flattenFields`) and nested dynamic blocks upload normalization (`processBlocksUploadFields`) into `@kyro-cms/core/utils/field-helpers`, deduplicating schema processing across local SQLite, Drizzle schema mapper, and Zod validation builders.
- **Enhanced URL Auditing (`@kyro-cms/core` v0.13.6)**: Extended content health diagnostics to automatically detect and validate URLs in text fields declaring `format: 'url'` or following URL/link naming conventions alongside native `url` field types.
- **Admin Table & List View Standardization (`@kyro-cms/admin` v0.13.4)**: Extracted centralized `flattenAdminFields` utility across `ListView` and `CompactListView` to ensure consistent handling of layout wrappers (`tabs`, `row`, `collapsible`) and strict filtering of hidden and internal ID fields.
- **Admin Performance & Lazy Component Loading (`@kyro-cms/admin` v0.13.4)**: Refactored heavy form controls (`RichTextField` TipTap editor and `IconPickerModal`) with `React.lazy()` and `<Suspense>` boundaries, and trimmed legacy `@radix-ui` dependencies to streamline admin bundle footprint.

## v0.13.5 (2026-08-31)

- **Modular Sidebar Architecture (`@kyro-cms/admin` v0.13.3)**: Refactored `Sidebar.astro` monolith into modular sub-components (`SidebarHeader`, `ProjectSwitcher`, `SidebarNav`, `SidebarNavItem`, `SidebarIcon`, `SidebarFooter`, `sidebar-client.ts`), eliminating redundant polling intervals and streamlining multi-namespace icon resolution.
- **Content Health Diagnostics & Live Link Engine (`@kyro-cms/core` v0.13.5, `@kyro-cms/admin` v0.13.3)**: Added live link & URL validation across `url`, `richtext`, and `textarea` fields; enhanced audit report with dynamic `collectionScores`; added Categories vs Collections view toggle and collection filtering to `/admin/content-health`.
- **Scaffolding CLI & `.env` Compatibility (`@kyro-cms/create` v0.12.74)**: Excluded `#` character from super_admin password generation and double-quoted credential variables in `.env` scaffolding to prevent comment truncation in standard environment parsers.

## v0.13.4 (2026-08-27)

- **Experimental Feature Flagging & Config (`@kyro-cms/core` v0.13.4)**: Introduced typed `ExperimentalConfig` in `KyroConfig` allowing opt-in activation of active development features (`websockets`, `aiAssistant`, `vectorSearch`, `designTokens`, `visualCanvas`). Added `@experimental` JSDoc annotations to `EmbeddingField` and real-time engine components.
- **Model Context Protocol Status & Metadata (`@kyro-cms/mcp` v0.13.2)**: Tagged package as experimental tracking MCP specification updates, added status notices and TypeScript declaration mapping improvements.
- **AI Plugin Suite Status & Guidance (`@kyro-cms/ai` v0.13.1)**: Tagged AI extension suite as experimental to reflect rapid LLM provider SDK iteration cycles.

## v0.13.3 (2026-08-25)

- **Auth Adapter Enhancements (`@kyro-cms/core`)**: Standardized multi-database authentication adapters (PostgreSQL, SQLite, Cloudflare D1, MongoDB, Redis, In-Memory) with support for role assignments, password policies, session revocation, and security audit log streams.
- **Scaffolding CLI & Database Guidance (`@kyro-cms/create` v0.12.73)**: Enhanced terminal guidance for database connection strings (`DATABASE_URL`, `MONGODB_URI`), prompt descriptions, generated project `tsconfig.json` (`moduleResolution: "bundler"`, `skipLibCheck: true`), and dynamic next steps.

## v0.13.2 (2026-08-24)

- **Dynamic Icon Rendering Engine (`@kyro-cms/admin`, `@kyro-cms/core`)**: Added `DynamicIcon` component with support for cross-library icon rendering, interactive `IconPickerModal`, icon picker form fields, and updated schema override path traversal logic.
- **Model Context Protocol Enhancements (`@kyro-cms/mcp`)**: Added documentation, JSON-RPC stdio protocol refinements, schema scaffolding tools, and configuration validation utilities.

## v0.13.1 (2026-08-24)

- **Admin UI Code Splitting & Performance**: Optimized chunk distribution and lazy loading for heavy admin views and dashboards.
- **Dependency & Package Resolvers**: Improved package installation and workspace dependency linking across monorepo packages.

## v0.13.0 (2026-08-23)

- **Model Context Protocol Server (`@kyro-cms/mcp`)**: Introduced official MCP server empowering AI tools (Claude Desktop, Cursor, Antigravity, GitHub Copilot) to introspect collections, query data, mutate documents, diff & migrate schemas, validate config, and scaffold Astro components.
- **Multi-User Real-Time Collaboration & Presence**: Added native WebSocket presence engine (`/api/ws/presence`), live collaborator avatar stack (`CollaboratorAvatars`), active editing indicators, and per-contributor version attribution tracking (`AutoFormVersionView`).
- **Design Token Synchronization Engine**: Added centralized design token management with `/api/tokens` and dynamic `/api/tokens.css` endpoints for automatic real-time styling synchronization with Astro and Tailwind CSS.
- **AI Intelligence & Semantic Search (`@kyro-cms/ai`)**: Added Prompt-to-Schema synthesis directly within the Admin UI, automated vector embeddings pipeline (`AiVectorPlugin`) with `/api/:collection/semantic-search`, and Vision AI alt-text generation in Media Gallery.
- **Content Health & Quality Auditor**: Integrated real-time SEO, accessibility, and schema validation auditor with dedicated `/admin/content-health` dashboard.
- **Virtual Folder & Tree Hierarchy**: Added nested hierarchy management with tree view and compact mode options in Admin collection lists.
- **Form Layouts & E-Commerce Upgrades**: Enhanced draggable/collapsible Tabs, Accordion, and Array form layouts, multi-item order management schemas, and transactional email templates.

## v0.12.72 (2026-08-22)

- **CLI Package Standardization**: Reverted scaffolding CLI to `@kyro-cms/create` under the official `@kyro-cms` scope to ensure unified `pnpm create @kyro-cms@latest` execution.
- **Dependency Scaffolding Flow**: Scaffolding completes instantly with clear interactive instructions for the developer's detected package manager.

## v0.12.71 (2026-08-21)

- **Admin Dashboard Quick Search**: Improved document title resolution in quick search dropdown (resolving human-readable `name`, `label`, `title`, `email`, `slug` instead of raw hex IDs) with updated responsive styling.
- **Admin UX Refinements**: Polished mobile navigation behavior and layout spacing across admin dashboard views.

## v0.12.70 (2026-08-20)

- **Instant Scaffolding**: `@kyro-cms/create` now generates projects instantaneously without blocking on package installation. Automatically detects your active package manager (`pnpm`, `bun`, `yarn`, `npm`) and suggests tailored next steps.
- **Zero-Config Browser Shims**: Added SSR-safe browser `EventEmitter` shims to `@kyro-cms/admin`, eliminating hydration errors and manual Vite alias configuration in user projects.

## v0.12.69 (2026-08-20)

- **Admin Client Hydration**: Standardized admin page routes to `client:only="react"` to prevent SSR serialization mismatches on dynamic form fields.

## v0.12.68 (2026-08-20)

- **Interactive Live Preview**: Added real-time preview with signed JWT tokens (`?draft=true&kyroToken=...`) and custom `admin.preview` URL resolvers.
- **Schema & Global Overrides**: Added `admin.globalOverrides` and deep nested object support for granular collection and global schema customization.
- **Media Optimization**: Added AVIF image format support and improved thumbnail serving in the Admin Media Library.

## v0.12.66 (2026-08-17)

- **Astro 7+ Support**: Upgraded peer dependencies to require Astro 7+.

## v0.12.61 (2026-08-08)

- **`defineKyroConfig` Standardization**: Standardized configuration exports to `defineKyroConfig` to prevent collisions with Astro/Vite `defineConfig`.
- **Query Performance**: Batched relationship population to reduce database queries on nested documents.
- **Access Control Optimization**: Zero-latency permission checks via cached instance settings.
- **Headless CI/CD Scaffolding**: Added automatic non-TTY terminal detection in `@kyro-cms/create` for background jobs and headless environments.

## v0.12.44 (2026-08-04)

- **ESM Code Splitting**: Enabled code splitting across core entrypoints, reducing bundle sizes by up to 99%.
- **Admin Lazy Loading**: Code-split heavy admin views (Media Gallery, Webhooks, Dev Center) with `React.lazy` for faster initial dashboard loads.
- **Database Connection Recovery**: Improved SQLite connection lifecycle checks and handle recovery.

## v0.12.21 (2026-07-27)

- **Collapsible Sidebar**: Added minimizable sidebar that transitions into a compact icon rail mode with floating context tooltips.
- **Role-Based Navigation**: Admin sidebar items and actions automatically filter according to user permissions.

## v0.12.20 (2026-07-27)

- **User Registration Controls**: Added toggle in System Settings to control public registration access and default user roles.
- **Role Protection**: Restricted user role modifications exclusively to `super_admin` accounts.

## v0.12.18 (2026-07-25)

- **Dynamic Content Overrides**: Support for customizing dynamic block and relationship fields via `collectionOverrides`.
- **SEO Tab Injection**: Automated SEO metadata tab injection for collections with `seo: true`.
