---
name: omnicore-solutions
description: Package and move OmniCore customisations between servers with solution files (.ocs) - choose what goes in one from the solution catalog, export it, import it into another OmniCore, and read the import's outcomes (created, updated, unchanged, skipped, failed). Use when someone wants to promote schema, views, forms, dashboards or workflows from dev or test to production, back up their designs, share a package of customisations, or asks why part of an import failed.
---

# OmniCore solutions

A **solution** is a zip (`.ocs`) of schema and designs: option sets, custom web part packages, custom workflow node
packages, fields, perspectives, relationships, views, forms, dashboards and workflows, each in the shape its API takes,
plus a `manifest.json`. **Data (entities) is never included.** OmniCore's own web parts and workflow nodes are on every
server, so they're never included either. Only **System Admins** can export or import.

## Exporting

1. `solution_catalog` lists what can go in one: groups by `kind` in import order, each item with its `key` and what it
   `requires` (a field its option set, a perspective its fields, a view its perspective, a form its perspective,
   fields, views, relationships and custom web parts, a dashboard its views, perspectives and custom web parts, a
   workflow its trigger's perspective and custom node packages).
2. Choose the objects, **and everything they require** (walk `requires` until nothing new appears). The maker site
   ticks these automatically; through the API you must include them, or the import on the other server can fail for
   a missing perspective or field.
3. `export_solution` with `name` (e.g. `sales-pack`), `version` (e.g. `1.2.0`), a display name and description, the
   `include` map by kind, and a local `path` for the file:
   `{ "optionSets": ["orderStatus"], "fields": ["orderNumber", "status"], "perspectives": ["Order"], "views": ["open-orders"] }`.
   It waits for the background job and saves the file. Objects that no longer exist are left out and said so; nothing
   to include is a 400 `Invalid solution`.

Kinds in `include`: `optionSets`, `webParts` (custom web part packages), `workflowNodes` (custom workflow node
packages), `fields`, `perspectives`, `relationships`, `data` (a perspective's entities, by the perspective's name),
`views`, `forms`, `dashboards`, `workflows`. Take the keys from
`solution_catalog`.

## Importing

`import_solution` with the file's path (on the machine running the MCP server). Objects are applied in this order, so
each can rely on those before it:

1. Option sets → 2. Custom web parts → 3. Custom workflow nodes → 4. Fields → 5. Perspectives → 6. Relationships →
7. Data → 8. Views → 9. Forms → 10. Dashboards → 11. Workflows

Data (kind `data`) carries every entity of a perspective with its id and that perspective's fields only. On import an
existing id is updated (the perspective added if missing, its fields set to the file's, ones the file lacks removed),
an unknown id is created with that id, and failures are retried after the rest, then counted in the report. Only
include data when the user asks to move records, not just the design.

Each object goes through the same checks as its API. Outcomes:

| Outcome | When |
|---|---|
| **Created** | It didn't exist. |
| **Updated** | It existed and now has the solution's definition (it **replaces** what was there). |
| **Unchanged** | It already had that definition. |
| **Skipped** | It's built into OmniCore. |
| **Failed** | It couldn't be applied: a field's type would change, a perspective is missing, a duplicate… |

An import is **fault tolerant**: a failed object doesn't stop the rest. The finished job's `text` sums it up ("Applied
Sales pack 1.2.0: 10 created, 1 updated, 0 unchanged, 1 failed.") and its `link` is the HTML report listing every
object with its outcome and reason. A file that isn't a solution (not a zip, no manifest, a newer format) is a 400
`Invalid solution`.

## Before importing into production

Importing **replaces** definitions on the target, so:

- Ask the user to confirm the target server (`who_am_i` shows who and where you're signed in as).
- Compare: `describe_schema` on the target, against what the solution contains, and point out anything that would be
  updated (e.g. a perspective whose field list would change) or fail (a field that exists there with another type).
- Export the target's current versions of the same objects first, as a backup to re-import if needed.
- After importing, read the summary, explain every **Failed** with its reason, and suggest the fix.

## Other ways

- occtl: `occtl solution catalog`, `occtl solution export sales --include perspectives:Customer --version 1.2.0
  --output-dir .` (it adds what the chosen objects need), `occtl solution import sales.ocs --report report.html`,
  `occtl solution list`.
- Maker site: **Solutions** (the last icon in the left bar): **New solution…** and **Import solution…**.
- REST: `GET /api/solutions/catalog`, `POST /api/solutions/exports`, `POST /api/solutions/imports` (the file as the
  body, up to 64 MB), `GET /api/jobs/{id}`, `GET /api/solutions` (imports and exports here), and
  `GET /api/solutions/imports/{id}/report`.

Details of the file format and jobs: [references/format.md](references/format.md).
