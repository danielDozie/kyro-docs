---
title: Content Health
description: Review content quality, filter issues, and open affected documents in Kyro Admin.
---

# Content Health

Open `/admin/content-health` to run checks over the documents returned by the content-health endpoint. Refresh reruns the report. This view is a diagnostic report, rather than a publishing gate.

## Checks

The auditor inspects SEO metadata where configured, image alt text, required fields, and URL syntax. It validates URL formatting and protocols. It does not perform HTTP reachability checks for every external URL or guarantee that every relationship target exists.

## Reading the report

The summary shows quality score, scanned documents, issues, and healthy documents. Multiple issues can belong to one document. The overall report score is the percentage of scanned documents without issues.

Diagnostics can be viewed by category or collection. The issue list supports category and collection filters. Expand Suggested fix for remediation guidance, then use the editor link to change the affected document. A filtered empty list means no issues match the current filter.

The audit endpoint supplies its report at `/api/content-health` subject to administrator access. Images and focal points should also be checked in their actual page layouts.

## Programmatic access

Use the authenticated REST report endpoint for integrations.

```ts
const response = await fetch(new URL('/api/content-health', cmsOrigin), {
  headers: { Authorization: `Bearer ${adminToken}` },
});
if (!response.ok) throw new Error(`Audit failed (${response.status})`);
const report = await response.json();
```

Keep administrator credentials on the server. The report contains issue and collection summaries for the documents scanned by the endpoint.
