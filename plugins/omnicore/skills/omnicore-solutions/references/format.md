# Solution files and background jobs

## The file

An `.ocs` file is a zip holding:

- `manifest.json`: `format: "omnicore-solution"`, `formatVersion`, `name`, `displayName`, `version`, `description`,
  `created`, `createdBy` and `objects` (the keys of each kind);
- each object in its folder, in the shape its API accepts: `optionSets/<name>.json`, `fields/<name>.json`,
  `perspectives/<name>.json` (with its id), `relationships/<name>.json` (ends by perspective name), `views/`, `forms/`,
  `dashboards/`, `workflows/`;
- custom web part packages as their files (`webparts/<id>/<version>/…`) and custom workflow node packages as their
  `.opl` (`plugins/<id>.opl`).

Exports are kept on the server as the resource `solutions/exports/<id>.ocs`; imports keep the file, an HTML report and
a summary under `solutions/imports/`. These resources are read only by System Admins and written only by the
solutions API.

## Export request

```json
POST /api/solutions/exports
{ "name": "sales", "displayName": "Sales pack", "version": "1.2.0", "description": "Orders and their views",
  "include": { "optionSets": ["orderStatus"], "fields": ["status"], "perspectives": ["Order"] } }
```

**202** with the job; when it's done, its `link.url` (`api/resources/solutions/exports/…`) downloads the file.

## Catalog

`GET /api/solutions/catalog`: groups (`kind`, `title`, `items`) in import order; each item has `key`, `title`,
`detail`, `children` and `requires` (`kind`, `key`).

## Imports and exports here

`GET /api/solutions` → `{ imports, exports }`, newest first. An import: `id`, `manifest`, `applied`, `appliedBy`,
`file`, `report`, `summary` (a count per outcome) and `results` (`kind`, `key`, `outcome`, `message`). An export:
`id`, `manifest`, `file`, `size`.

## Background jobs

Exports, imports and field deletions run as jobs. The call that starts one answers **202** with the job and
`Location: /api/jobs/{id}`:

```json
{ "id": "solution-import-20261126101500-3f2a9c1d", "kind": "solution-import",
  "heading": "Importing solution 'Sales pack' 1.2.0", "description": "Applying 12 objects: …",
  "state": "done", "done": 12, "total": 12,
  "text": "Applied Sales pack 1.2.0: 10 created, 1 updated, 0 unchanged, 1 failed.",
  "link": { "text": "Open the import report", "url": "api/solutions/imports/20261126-101500-sales-1.2.0-ab12cd34/report" },
  "error": null, "startedBy": "dev-admin", "started": "…", "finished": "…" }
```

- `state`: `running`, `done` or `failed`; `done` of `total` is progress (`total` is 0 while unknown).
- `link` is set when done: a `url` starting `api/` is on the database; any other is a maker site page.
- Jobs are kept in memory (the newest 200) until the server restarts; then `/api/jobs/{id}` is a 404.
- `GET /api/jobs` lists the caller's jobs (all of them for a System Admin).

The MCP `export_solution` and `import_solution` tools poll the job (reporting progress) until it finishes, for up to
10 minutes; a job still running then is returned as is, with a note to check `/api/jobs/{id}` later.
