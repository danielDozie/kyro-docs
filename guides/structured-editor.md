---
title: Structured editor
description: Create and publish schema-driven content while keeping frontend layout in your application.
---

# Structured editor

The structured editor turns your collection schema into a content form. Editors work with titles, rich text, media, relationships, and reusable content blocks. Your application decides how that content looks on a website, in an app, or across multiple channels.

## When to use it

Choose structured editing when you want content to stay independent of page layout. It suits articles, products, directories, documentation, and content reused by more than one frontend.

- **Consistent content:** field types, required values, and validation guide editors through the same content model.
- **Frontend freedom:** build presentation in your preferred framework and consume content through Kyro’s APIs.
- **Less visual configuration:** editors focus on the information they need to maintain.
- **Reusable relationships:** connect entries and media instead of repeating the same content.
- **Editorial control:** draft-enabled collections let you sync changes, review versions, and publish deliberately.

It is a content workspace, not a live page designer. If editors need to arrange page sections, control spacing, or preview responsive layouts while composing, use [Studio](./studio).

## Open the editor

Open a collection in the admin, then create or select a document. The fields come from the collection’s schema; different collections can have different forms.

The standard editor is used when global Studio is disabled or the collection has not opted into Studio. When Studio is globally enabled and a collection qualifies for it, that collection opens exclusively in Studio. Standard list, create, and edit URLs redirect there. Other collections continue using their standard forms.

## Define the content model

For example, an article collection can define its own editorial fields:

```ts
const articles = {
  slug: 'articles',
  versions: { drafts: true },
  fields: [
    { name: 'title', type: 'text', required: true },
    { name: 'slug', type: 'text', required: true, unique: true },
    { name: 'body', type: 'richtext' },
    { name: 'cover', type: 'upload', relationTo: 'media' },
  ],
}
```

Add the collection to your existing configuration. This collection does not specify `admin.studio`, so it remains in the standard editor even if Studio is enabled for other collections. The `media` collection must exist for the upload relationship.

See [Configuration](./configuration), [Field types](./field-types), and [Blocks builder](./blocks-builder) for the available schema controls.

## Edit, sync, and publish

For a draft-enabled collection:

1. Open a document and edit its fields. Unsynced changes are different from changes that are already saved in a draft.
2. Allow autosave to finish, or save the draft explicitly. A synced draft can still contain unpublished changes.
3. Review the document. Use Preview where the project provides a preview integration.
4. Publish when the changes are ready for delivery. Saving or syncing a draft does not publish it.

After a confirmed draft save, reopening the editor loads the saved draft. If saving is still pending or has failed, resolve that state before leaving. Collections without drafts do not have this separate publishing workflow. See [Drafts and versioning](./drafts-versions).

## Deliver content to your application

Consume entries through [REST](./rest-api), [GraphQL](./graphql), or the [client SDK](../packages/kyro-connect). Your frontend supplies the templates, component styling, navigation, and responsive behavior.

With global Studio disabled, delivery omits layout wrappers and design settings. This is a global delivery mode, not a per-document editor preference. With global Studio enabled, the full composition representation is the default; clients can request content-only delivery. See [Studio delivery modes](./studio#headless-mode-and-content-only-apis).

## Existing Studio layouts

Disabling Studio does not delete saved layouts. Their wrappers and design settings remain read-only in the standard editor, while their content stays editable. Enabling Studio again exposes the preserved design controls.

Changing the mode can change API response shapes. Check your frontend before switching. For deliberate conversion to content-only documents, use the explicit [conversion and recovery workflow](./studio#headless-mode-and-content-only-apis); conversion is not performed automatically.

## Compare the approaches

| | Structured editor | Studio |
| --- | --- | --- |
| Main task | Maintain schema-defined content | Compose and design pages visually |
| Presentation | Owned by your frontend | Layout and design stored with the page composition |
| Editing surface | Fields and content blocks | Layers, live canvas, and component inspector |
| Good fit | Reusable content and frontend-controlled templates | Pages that editors need to arrange visually |
| Drafts | Available when enabled on the collection | Required |

Both approaches use Kyro’s content model, permissions, media, and publishing infrastructure. Choose the authoring experience through configuration rather than switching editors inside a document.
