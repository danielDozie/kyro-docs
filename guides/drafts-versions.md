---
title: Drafts & Versioning
description: Draft isolation, autosave, version history, and explicit publishing in Kyro CMS.
---

# Drafts & Versioning

Draft snapshots and the published document are tracked separately when drafts are enabled. A published document can have newer unpublished changes while retaining its published status.

## Configuration

```ts
import { defineKyroConfig } from '@kyro-cms/core';

export default defineKyroConfig({
  collections: {
    posts: {
      slug: 'posts',
      fields: [{ name: 'title', type: 'text', required: true }],
      versions: { drafts: true, maxPerDoc: 10 },
    },
  },
});
```

Draft isolation requires `versions.drafts: true`. Version history alone does not enable a separate editorial publishing workflow.

Newly generated posts and pages default to drafts, while explicit collection settings take precedence. Existing installations keep their configuration. Operational collections such as orders and users should use their intended immediate-save behavior.

## Saving and publishing

| Operation | Request | Effect |
| --- | --- | --- |
| Create a draft | `POST /api/posts` with body `status: "draft"` | Creates a draft document |
| Save a draft revision | `PATCH /api/posts/:id` with `X-Draft: true` | Stores a draft snapshot and retains the published record |
| Autosave | Same PATCH with `?autosave=true` | Marks the saved draft as an autosave |
| Publish | PATCH with `X-Draft: false` and body `status: "published"` | Writes the main document and records the publishing state |

Use explicit status values when creating or publishing. The create route reads the submitted document body; do not rely on the draft header alone for POST requests.

Updates accept `baseUpdatedAt` or `If-Match` for optimistic concurrency. A conflicting update returns HTTP 409. Resolve the conflict before retrying with a newer base.

## Editor state

Unsaved changes are local edits awaiting persistence. Unpublished changes are saved draft edits awaiting publishing. Saving a draft can clear the first state while Publish changes remains available.

The editor reports Syncing and Synced for draft persistence. It loads the latest authorized draft after refresh so work can continue. Publish promotes the edited document to published output. Immediate-save collections use Save changes and Saved.

Version history provides previous revisions and restore actions. Restore a revision into the editing workflow, review it, and publish when ready.

## Reading content

| Request | Result |
| --- | --- |
| `GET /api/posts/:id?draft=true` | Authorized draft-merged document |
| `GET /api/posts/:id?draft=false` | Published document view |
| Authenticated request without a draft parameter | Can return a draft-merged document |
| Anonymous request | Subject to public access and published-content rules |

Request `draft=false` for public rendering, particularly when a frontend server uses privileged credentials. Saving draft metadata does not itself make the draft public.

Studio and the structured editor share the same page document and draft lifecycle. See [Studio](./studio).


## Version history endpoint

`GET /api/posts/:id/_versions` lists the document's version history subject to access control. Autosave snapshots are omitted from the manual version list. The admin History view supports inspection, comparison, and restoration.

## Preview links

Use the editor Preview action to open the configured frontend preview. Studio can create a document-scoped preview session through `POST /api/studio/preview-session`. See [Studio](./studio) for the preview token and frontend integration contract. Keep draft access separate from ordinary public reads.

### Protected composition recovery

Converting a Studio document to content only first creates a protected recovery snapshot. It is retained independently of `versions.maxPerDoc`, excluded from autosave reuse and latest-draft loading, and can be restored into an unpublished draft through **More actions → Convert / recover**. Conversion and recovery leave published content unchanged. Explicitly deleting the document or its complete history also deletes these snapshots. See the [Studio guide](./studio.md#explicit-conversion-and-recovery).

Only one recovery snapshot is offered per document. Each new conversion updates that protected slot to the latest pre-conversion state rather than accumulating recovery entries.

## Document status and change indicators

A document without a published baseline is a Draft, shown in neutral gray. Published documents with newer draft edits show Published · Modified in the document browser and Unpublished draft in the editor. A left border on changed blocks uses `--kyro-sidebar-text-active` and remains after sync until the changes are published; it indicates a difference from the published baseline, not a pending network save.

History displays the latest 15 snapshots in compact rows, with comparison and restoration available. This display limit does not delete older history. The API tab separately offers Published response, Draft response and Editor data, so local edits are not mislabeled as server responses.
