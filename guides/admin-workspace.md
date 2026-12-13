---
title: Admin Workspace
description: Navigation, search, media tools, editorial workflows, and developer diagnostics in Kyro Admin.
---

# Admin Workspace

The admin uses shared spacing and color tokens across light, dark, and system appearance modes. Form selectors use custom dropdowns sized to their trigger. Action menus use content-sized menus. Both retain subtle borders and keyboard navigation.

## Navigation and search

Collapse the sidebar to reduce its width. Clicking a grouped folder opens a flyout containing its permitted links. Escape or an outside click closes it. Account and appearance controls remain available in the footer.

Universal search opens from Search anything or the shortcut shown in the header. Type to filter actions and collections or search documents. Use arrow keys and Enter to navigate. The selected result stays visible in a long list. Escape dismisses search.

## Pages and editors

The Studio launcher opens Studio directly. With global Studio enabled, collections configured for Studio use it exclusively; standard list, create, and edit routes redirect there. Other collections keep the standard editor. Disabling Studio restores standard authoring without deleting saved layouts. **Active development of Kyro Studio is currently paused; see the [Studio guide](./studio) for the feature's current documentation.**

Studio has independently collapsible, resizable library and inspector panels. The library adapts to panel width. A compact viewport menu offers desktop, tablet, and mobile canvas sizes. The canvas follows the active theme.

See [Structured editor](./structured-editor), [Studio](./studio), and [Drafts and versioning](./drafts-versions) for configuration and publishing behavior.

## Media library

Use grid or list view, folders, search, and selection controls to find assets. Selected items expose an action bar with their count, Clear, and permitted actions. List rows include details and download actions.

Asset details open inside the media workspace from its right edge, with their own scroll area. Crop and hotspot editing opens a dedicated workspace. Original image, Open original, and Download original provide access to the source file. See [Media storage](./media-storage).

## Developer pages

| Page | Information and controls |
| --- | --- |
| `/admin/health` | System availability, runtime information, and workspace metrics |
| `/admin/api-health` | API availability, service summaries, collection counts, refresh, and monitoring endpoint |
| `/admin/content-health` | Quality metrics, category and collection views, issue filters, expandable fixes, and editor links |
| `/admin/sessions` | Signed-in devices, current-device identification, expandable connection details, and revocation |
| `/admin/keys` | API-key management, collapsible request examples, and security guidance |
| `/admin/webhooks` | Endpoint configuration and delivery testing |
| `/admin/audit` | Actor, action, and outcome filters with inline event details |
| `/admin/rest-playground` | Requests, headers, bodies, saved requests, and responses |
| `/admin/graphql-explorer` | GraphQL requests, variables, responses, and schema documentation |

System and API health share a diagnostics component. An overall successful check does not replace a delivery test for each integration.

In Activity log, click an event action to expand its details beneath the row. The actor filter accepts a user ID. Details can include changed values, metadata, request information, and errors.

The GraphQL playground initially shows its response pane. Open schema documentation when needed. Playground requests use their configured authentication and can modify data when executing writes.

## Document tools

History uses compact, regular-weight rows and displays the latest 15 snapshots. Select two snapshots to compare changed fields and expand a field for its before/after values. This display limit does not delete stored versions. Technical recovery IDs are kept in hover details rather than primary row labels.

The document API tab offers saved Published response / Draft response views and separate local Editor data. Saved responses are fetched through the authenticated API with an explicit draft flag and the active public representation policy. Refresh, Copy URL, Copy JSON, Download and Wrap controls share a bounded, independently scrolling JSON viewer.

More actions includes the separate **Convert / recover** action, styled with the sidebar's active surface/text color combination. Wait for synchronization before opening it. One protected recovery slot is shown per document; a later conversion replaces it with the latest pre-conversion state. See [Studio conversion](./studio#explicit-conversion-and-recovery).

Headless layouts are labeled Read-only, including compact and nested rows. New unpublished documents use a gray Draft label; Published · Modified requires a published baseline. Metadata labels are muted and their values use primary text contrast.
