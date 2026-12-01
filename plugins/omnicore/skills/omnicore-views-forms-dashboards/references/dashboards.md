# OmniCore dashboards

A **dashboard** is web parts (charts, grids, cards…) in the zones of a layout, reading the dashboard's **data
sources**, with **connections** that let a part fill a data source's parameter (a clicked pie slice filtering another
chart). Anyone signed in can open one; only System Admins design them. Data sources **run on the server with the
reader's permissions**: a perspective the reader can't read is an error for that data source only.

## Definition (`PUT /api/dashboards/{name}`)

```json
{
  "displayName": "Staff overview",
  "layout": "two-columns",
  "dataSources": [
    { "name": "byDepartment", "kind": "aggregate", "perspective": "Staff",
      "select": "department=department, people=cnt()", "group": "department", "order": "-people" },
    { "name": "picked", "kind": "aggregate", "perspective": "Staff", "select": "department=department, people=cnt()",
      "group": "department", "parameters": [ { "name": "department", "field": "department", "operator": "=" } ] }
  ],
  "zones": {
    "left": [ { "id": "donut", "webPart": "omnicore.donut-chart", "version": "1.0.0",
                "config": { "title": "People", "datasource": "byDepartment", "category": "department", "value": "people" } } ],
    "right": [ { "id": "bars", "webPart": "omnicore.bar-chart-horizontal",
                 "config": { "datasource": "picked", "category": "department", "value": "people" } } ]
  },
  "connections": [ { "part": "donut", "endpoint": "selectedCategory", "dataSource": "picked", "parameter": "department" } ]
}
```

**201** new, **200** replaced; **400** `Invalid dashboard` lists every problem.

## Data sources

| Kind | Settings | Rows |
|---|---|---|
| `aggregate` | `perspective`, `select`, `group`, `having`, `where`, `order` (as aggregation takes them) | One per group, keyed by alias |
| `query` | `perspective`, `fields`, `where`, `order` | One per entity: `_id` and the fields |
| `view` | `view`; `where` (on its columns) and `order` | The view's columns |
| `static` | `columns` (`name`, `type`, `label`) and `rows`, `order` | The rows typed in |

All take `take` (default 500, at most 5,000) and **`parameters`**: `{ name, field, operator }`, `operator` one of
`= != < <= > >= ~=` (default `=`), `field` a field **of the data source's perspective** (or a column of a view or
static source). A parameter with values adds `(field op 'v1' | field op 'v2' …)`; with none it doesn't filter. Values
are quoted literals converted to the field's type, so they can't change the filter's shape.

Run one: `run_dashboard_data` (`POST /api/dashboards/{name}/data/{source}` with `{ "parameters": { "department":
["Legal"] }, "take": 100 }` → `{ columns, rows }`). Options fields come back as Text with their keys.

## Web parts

Charts (`omnicore.charts`):

| Part | Id | Settings |
|---|---|---|
| Line chart | `omnicore.line-chart` | `title`, `datasource`, `category`, `value`, `value2`, `value3`, `color`, `showValues`, `showLegend` |
| Bar chart (vertical) | `omnicore.bar-chart` | as line |
| Bar chart (horizontal) | `omnicore.bar-chart-horizontal` | as line |
| Pie chart | `omnicore.pie-chart` | `title`, `datasource`, `category`, `value`, `showLegend`, `showPercent` |
| Donut chart | `omnicore.donut-chart` | as pie |

Every chart provides **`selectedCategory`** (clicking a bar, point or slice) and raises `clicked`.

Basics (`omnicore.basics`):

| Part | Id | Settings |
|---|---|---|
| Grid | `omnicore.grid` | `title`, `datasource`, `columns` (comma-separated; empty for all), `pageSize` (default 20, at most 500), `searchable` |
| Heading | `omnicore.heading` | `text`, `subtitle`, `size` (large, medium, small), `align`, `color`, `divider` |
| HTML | `omnicore.html` | `html`, `css` (no scripts or inline handlers) |
| Card | `omnicore.card` | `title`, `datasource`, `value`, `summary` (`first`, `sum`, `average`, `count`, `min`, `max`), `prefix`, `suffix`, `decimals`, `caption`, `color` |

A grid provides **`selectedRow`** (with its entity) and **`rows`**. Custom packages (`.owp`) add more:
`GET /api/dashboards/webparts` lists the installed ones with their manifests.

## Connections

`{ "part", "endpoint", "dataSource", "parameter" }`: when the part's provider (declared in its manifest, such as a
chart's `selectedCategory`) changes, the parameter is set, the data source runs again, and every part reading it
redraws. Types must be compatible (numbers with numbers; untyped with anything). No repeats.

## Rules

- **Name:** 1–100 letters, digits, `.`, `-`, `_`, starting with a letter. **Layout:** a built-in one; zones must be
  the layout's.
- **Parts:** at most 100; ids 1–64 letters, digits, `-`, `_`, unique; the type installed (in its `version`, if given);
  settings at most 32 KB; a `datasource` setting must name one of the dashboard's.
- **Data sources:** at most 50; names 1–64 letters, digits and `_`, unique; each must be able to run.

## Designing well

- Start from the question: a card for one number (aggregate without group, `summary: first`), a bar or donut for a
  breakdown (aggregate with group), a line for a trend over a date, a grid for the entities behind it.
- Make the breakdown chart drive a detail grid through a connection.
- Test every data source with `aggregate`/`query_entities` (same select, group, where) before saving.
