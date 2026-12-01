---
title: Internal Services
description: Server-side Kyro services and utilities available to applications, hooks, and plugins.
---

# Internal Services

Kyro exports several server-side services and helpers that are useful when building custom routes, hooks, and plugins. These are package APIs; they are not automatically available as global variables in `kyro.config.ts`. Import the service you need from `@kyro-cms/core`, then provide the database, registry, storage provider, or Redis client required by that service.

Use these APIs in server-only code. Do not import database services into browser bundles or expose secrets to client code.

## Email delivery

`EmailTransport` sends transactional email through SMTP, Resend, SendGrid, Mailgun, or Amazon SES. Kyro also exports email templates and `getEmailTemplates()`; see [Authentication](/guides/authentication) for the built-in authentication email behavior.

```ts
import { EmailTransport } from "@kyro-cms/core";

const email = EmailTransport.fromEnv();
if (!email) throw new Error("Email is not configured");

await email.send({
  to: "traveler@example.com",
  subject: "We received your request",
  html: "<p>Our team will be in touch.</p>",
  text: "Our team will be in touch.",
});
```

Use `EmailTransport.fromConfig(db)` to load provider settings from Kyro’s stored configuration; it returns `null` if configuration is unavailable. `EmailTransport.fromEnv()` reads environment variables. The provider’s required credentials must be present. `send()` accepts `to` (one address or an array), `subject`, `html`, and optional `text` and `replyTo`.

For hooks, initialize the transport when the hook runs (or reuse a server-side instance); avoid sending mail while the config module is being imported. An `afterChange` hook can use `args.doc` to build the message and send it after a successful write. See [Lifecycle Hooks](/guides/hooks).

## Authentication security primitives

Kyro exports `PasswordPolicy`, `RateLimiter`, `AccountLockout`, and `AuditLogger`, plus in-memory implementations for rate limiting, lockout, and audit logging. They are primitives for custom authentication flows and integrations; Kyro’s built-in auth routes already apply the configured protections.

```ts
import { PasswordPolicy, InMemoryRateLimiter } from "@kyro-cms/core";

const policy = new PasswordPolicy({ minLength: 14 });
const result = policy.validate(password);
if (!result.valid) throw new Error(result.errors.join("; "));

const limiter = new InMemoryRateLimiter({
  "booking:create": { window: 60_000, max: 5 },
});
const status = await limiter.check("booking:create", clientIp);
if (!status.allowed) throw new Error("Too many requests");
```

The Redis-backed `RateLimiter`, `AccountLockout`, and `AuditLogger` constructors require a Redis-compatible client. Their in-memory counterparts are suitable for local development or single-process use; their state is lost on restart and is not shared across instances. The Redis implementations are needed for shared state in multi-instance deployments. `AuditLogger` exposes `log`, `get`, `query`, and activity/statistics helpers; avoid writing secrets or unnecessary personal data to audit events.

## Media service

`MediaService` provides programmatic upload, search, lookup, update, folder, and deletion operations. The normal upload field and Admin Media Library are described in [Media Storage](/guides/media-storage); use this class when server code needs to manage media directly.

```ts
import { MediaService } from "@kyro-cms/core";

const media = await MediaService.init(db, {
  dialect: "postgres", // or "sqlite" / "mongodb"
});

const results = await media.find({ search: "passport", limit: 20 });
const asset = await media.findById(mediaId);
```

`init()` prepares the media tables and resolves storage from Kyro’s stored settings unless a `storageConfig` is supplied. The service also provides `upload`, `uploadFromUrl`, `update`, `rename`, `delete`, `listFolders`, `createFolder`, and `deleteFolder`. Pass the adapter/connection shape expected by the selected dialect; this is a lower-level server API than collection upload fields.

## Studio and forms

`handleFormSubmission()` validates and stores a submission against a configured Studio form. It expects the active database adapter and Registry, not just a payload:

```ts
import { handleFormSubmission } from "@kyro-cms/core";

const result = await handleFormSubmission({
  db,
  registry,
  formIdOrSlug: "contact",
  data: { name: "A. Traveler", email: "traveler@example.com" },
  ipAddress,
  userAgent,
});
```

It returns a success response (and, when persisted, an entry ID), and can reject invalid submissions or rate-limited requests. Include the request IP and user agent from the server request context. Do not call it from browser code; submit to a server endpoint that validates and forwards the request.

Other Studio exports include `validateStudioDocument`, `enforceStudioValidation`, `resolveStudioReferencesServer`, `sanitizePublicForm`, `getStudioSiteCapabilities`, and preview-token helpers. `PublishDeliveryCoordinator` can trigger SSG rebuild webhooks or SSR cache invalidation after publish. For common webhook setup, see [Webhooks](/guides/webhooks); for Studio’s publishing flow, see [Kyro Studio](/guides/studio).

## Draft/version service

`VersionManager` is the version-history abstraction behind draft/publish workflows. It requires a `VersionAdapter` that implements the storage operations; it does not create a database adapter automatically.

```ts
import { VersionManager, type VersionAdapter } from "@kyro-cms/core";

const versions = new VersionManager<MyDocument>(versionAdapter, {
  maxVersionsPerDocument: 20,
});

const history = await versions.getVersionHistory("pages", pageId);
```

The manager provides version creation, publishing, unpublishing, reverting, history, comparison, draft/published lookups, scheduling, and pruning. Most projects should use the CMS draft and publish UI/API; instantiate this directly only when implementing a custom workflow. See [Drafts & Versioning](/guides/drafts-versions).

## Configuration and settings helpers

`ConfigService` reads and writes Kyro settings from a database connection. Call `load()` before reading settings. It exposes `get`, `getStorageConfig`, `getEmailConfig`, and `set`.

```ts
import { ConfigService } from "@kyro-cms/core";

const config = new ConfigService(db);
await config.load();
const emailSettings = config.getEmailConfig();
```

Kyro also exports `getSocialLinks`, `getStoreConfig`, and `getPaymentConfig` for reading their respective global settings through a `BaseAdapter`. The `*FromSettings` variants accept already-loaded settings. `generateSeoTags` and `generateAnalyticsTags` format HTML strings from settings; escape or validate untrusted values before rendering these strings into a page.

Secret helpers (`setDbAdapter`, `loadSecrets`, `getAppSecret`, `getEncryptionKey`, and `getSessionConfig`) read secret/session configuration with environment fallbacks. Initialize the database adapter and load secrets during server startup before relying on database-backed values. Never expose secret getters to client code. See [Configuration](/guides/configuration) for the supported project-level setup.

## In-process events

`PubSub` is a lightweight in-process event emitter. `KyroPubSub` adds collection and tenant channels and can register collection hooks.

```ts
import { PubSub } from "@kyro-cms/core";

const events = new PubSub();
const unsubscribe = events.subscribe("booking:created", (booking) => {
  console.log(booking.id);
});

events.publish("booking:created", booking);
unsubscribe();
```

These events are process-local: they are not durable, do not cross server instances, and are not a queue. Use webhooks or a shared message broker when delivery must survive restarts or span multiple processes.

## Other exported utilities

The package also exports `createStorage` / `createAuthStorage` for application state persistence, `kyroLoader`, `kyroAction`, and `kyroAuthMiddleware` for Astro integration, `generateKyroAstroTypes` for type generation, and `imageFrame` for media placement calculations. These are lower-level utilities; consult their TypeScript signatures in the installed package when building integrations around them.

## Related guides

- [Authentication](/guides/authentication)
- [Lifecycle Hooks](/guides/hooks)
- [Media Storage](/guides/media-storage)
- [Kyro Studio](/guides/studio)
- [Drafts & Versioning](/guides/drafts-versions)
- [Webhooks](/guides/webhooks)
