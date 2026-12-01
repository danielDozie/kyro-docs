---
title: Dashboard Widgets
description: Register React components on the Kyro Admin Overview dashboard.
---

# Dashboard widgets

Dashboard widgets are project owned React components that appear on the Kyro Admin **Overview** page. Use them for concise summaries and actions that help a team start its work, such as recent content, review queues, or operational metrics.

This feature is separate from the Astro Dev Toolbar widget and from custom block preview components.

## How registration works

Add widget descriptors to `admin.dashboardWidgets` in `kyro.config.ts`. Each descriptor contains a stable ID, a component module entry, an accessible title, and optional grid placement and size settings.

During Astro integration setup, Kyro serializes these descriptors into `.kyro-admin-config.json`. The admin integration reads that file and creates lazy imports in the virtual module `virtual:kyro-plugins`. The Overview page renders those imported components in a responsive grid. A widget is loaded on the client when the Overview dashboard is mounted.

The dashboard does not pass data or props to a widget. Each component owns its data loading, loading and error states, and visible content. The configured `title` is used for a screen reader heading and the default loading message, so render a visible heading inside the component too. `description` is available in the configuration but is not currently displayed by the dashboard.

## Register a widget

Create a React component and point to its default export from `kyro.config.ts`. The `entry` must be an absolute filesystem path or a package resolvable module path. Resolve a local component relative to the config file so the path works regardless of the shell's current directory:

```ts
import { fileURLToPath } from "node:url";
import { defineKyroConfig } from "@kyro-cms/core";

const recentPostsEntry = fileURLToPath(
  new URL("./src/admin/widgets/RecentPosts.tsx", import.meta.url),
);

export default defineKyroConfig({
  // Add your collections, adapter, auth, and other settings here.
  admin: {
    dashboardWidgets: [
      {
        id: "recent-posts",
        title: "Recent posts",
        description: "Recently updated posts",
        entry: recentPostsEntry,
        position: { row: 1, column: 1 },
        size: { columns: 2, rows: 1 },
        minSize: { columns: 2, rows: 1 },
      },
    ],
  },
});
```

Keep `id` stable between restarts so the widget has a predictable identity. If your config already has an `admin` object, add `dashboardWidgets` to it instead of defining a second `admin` property.

## Build the React component

The module must default export a React component. This example uses the `useKyroQuery` hook exported by `@kyro-cms/admin` to load the latest posts from the collection API:

```tsx
import { useKyroQuery } from "@kyro-cms/admin";

type Post = {
  id: string;
  title?: string;
  updatedAt?: string;
};

export default function RecentPosts() {
  const { data, loading, error } = useKyroQuery<Post[]>("posts", {
    limit: 5,
    sort: "updatedAt",
    order: "desc",
  });

  const posts = Array.isArray(data) ? data : [];

  return (
    <section className="recent-posts" aria-labelledby="recent-posts-title">
      <div className="recent-posts__header">
        <div>
          <p className="recent-posts__eyebrow">Content</p>
          <h2 id="recent-posts-title">Recent posts</h2>
        </div>
      </div>

      {loading && <p role="status">Loading posts…</p>}
      {error && <p role="alert">Could not load posts. Check collection access.</p>}
      {!loading && !error && posts.length === 0 && <p>No posts yet.</p>}

      {!loading && !error && posts.length > 0 && (
        <ul className="recent-posts__list">
          {posts.map((post) => (
            <li key={post.id}>
              <span>{post.title || "Untitled"}</span>
              {post.updatedAt && (
                <time dateTime={post.updatedAt}>
                  {new Date(post.updatedAt).toLocaleDateString()}
                </time>
              )}
            </li>
          ))}
        </ul>
      )}

      <style>{`
        .recent-posts{box-sizing:border-box;width:100%;height:100%;min-height:220px;padding:16px;border:1px solid var(--kyro-border);border-radius:var(--kyro-panel-radius);background:var(--kyro-surface);color:var(--kyro-text-primary)}
        .recent-posts__eyebrow{margin:0 0 4px;color:var(--kyro-text-secondary);font-size:12px;line-height:16px}
        .recent-posts h2{margin:0;font-size:18px;line-height:28px;font-weight:500;letter-spacing:-.02em}
        .recent-posts__list{display:grid;gap:10px;margin:18px 0 0;padding:0;list-style:none}
        .recent-posts__list li{display:flex;justify-content:space-between;gap:12px;font-size:13px;line-height:20px}
        .recent-posts__list time{flex:none;color:var(--kyro-text-secondary);font-size:12px}
      `}</style>
    </section>
  );
}
```

`useKyroQuery` requests `/api/{collection}` with the signed in user's browser session. The `page`, `limit`, `sort`, and `order` options are supported. The API response is subject to the same authentication, access control, and field permissions as other collection requests. Handle loading, error, and empty states, and request only the information the widget needs.

Widgets can also call the API directly with `fetch` when they need a custom query or combine multiple requests. Include same origin credentials, avoid embedding server secrets in client code, and cancel or ignore pending work if the component unmounts.

## Grid placement and sizing

The desktop dashboard grid has four columns and a minimum row height of 220 pixels. `position.row` and `position.column` select the starting cell. `size.columns` and `size.rows` set how many cells the widget spans. Positions and column spans are clamped to the available four columns; omitted values default to row 1, column 1, and a one column by one row span.

`minSize.columns` sets a minimum width and `minSize.rows` sets a minimum height in 220 pixel units. Use these when a widget needs room for a chart, table, or longer summary. Keep the widget itself responsive and use `min-width: 0` on inner flex or grid items so content does not force horizontal overflow.

At widths of 1024 pixels or less, each widget spans the full row in a two column grid. At 640 pixels or less, the dashboard becomes a single column. Those responsive rules override the configured desktop column placement and minimum width. Widgets should remain usable at the full row width and at the minimum 220 pixel row height.

## Practical guidance

- Keep each widget focused on one useful question or action.
- Render your own visible heading; the configured title is not shown visually.
- Use Kyro theme variables such as `--kyro-surface`, `--kyro-border`, `--kyro-text-primary`, and `--kyro-text-secondary` so the widget follows the active admin theme.
- Match the widget's height to its configured row span and provide compact loading, empty, and error states.
- Use the signed in user's API permissions. Do not put database credentials, API secrets, or privileged server tokens in the component.
- Give links clear destinations and make interactive controls keyboard accessible.

## Example in a project

The Ledeoya application includes a working operations summary widget that queries several collections and displays its own metrics: [TourConciergeWidget.tsx](https://github.com/danielDozie/ledeoya/blob/main/src/components/admin/TourConciergeWidget.tsx). Its [Kyro config](https://github.com/danielDozie/ledeoya/blob/main/kyro.config.ts) registers the component through `admin.dashboardWidgets`.
