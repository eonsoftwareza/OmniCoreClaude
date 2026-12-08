# webparts.json, settings schemas and endpoints

## The manifest

`webparts.json` sits at the root of the package (the `package/` folder of an `occtl webpart new` project):

```json
{
  "$schema": "../node_modules/@eon.software/omnicore-webpart-sdk/schema/webparts.schema.json",
  "id": "contoso.charts",
  "version": "1.2.0",
  "name": "Contoso charts",
  "publisher": "contoso",
  "description": "Charts for Contoso dashboards.",
  "webParts": [
    {
      "id": "contoso.donut-chart",
      "name": "Donut chart",
      "description": "A donut of one column, grouped.",
      "module": "charts.js",
      "export": "DonutChart",
      "element": "contoso-donut-chart",
      "configSchema": "donut.config.schema.json",
      "size": { "minColumns": 2, "minRows": 2, "defaultColumns": 4, "defaultRows": 3 },
      "provides": [{ "name": "selectedCategory", "kind": "field", "type": "Text", "label": "Selected category" }],
      "consumes": [{ "name": "highlight", "kind": "field", "type": "Text" }],
      "proxies": ["billing"]
    }
  ]
}
```

| Key | |
|---|---|
| `id` | The package id. The server keeps the package by it. Not one of OmniCore's own. |
| `version` | `major.minor.patch`. Each version is installed alongside the others. |
| `publisher` | Lower-case letters and digits. Prefixes every web part id (`contoso.`) and element (`contoso-`). |
| `webParts[].id` | Unique across **every** installed package. |
| `webParts[].kind` | `dashboard` (the default), `form` or `view`. Form components and view types can't have `provides` or `consumes`. See [components.md](components.md). |
| `webParts[].rows` | View types only: `paged` (the default) or `all`. |
| `webParts[].module`, `export` | The file (relative, `/` separators) and the exported class. |
| `webParts[].element` | A valid custom element name starting with `<publisher>-`. The host defines it. |
| `webParts[].configSchema` | JSON Schema for the settings form. |
| `webParts[].size` | Grid sizing in the designer. |
| `webParts[].provides`, `consumes` | Endpoints (below). |
| `webParts[].proxies` | Proxy routes the part calls through the portal. |
| `webParts[].configVersion` | Raise it when the settings' shape changes, and add `static migrateConfig(config, fromVersion)`. |
| `webParts[].configExport`, `configElement` | A custom set-up element, for set-up a schema form can't do. |
| `webParts[].icon` | An icon file in the package. |

`npx omnicore-webparts validate package` (or `npm run validate`) checks all of it.

## Settings schema

```json
{
  "type": "object",
  "required": ["datasource", "value"],
  "properties": {
    "title": { "type": "string", "title": "Heading" },
    "datasource": { "type": "string", "title": "Data source", "x-omnicore-widget": "datasource" },
    "value": { "type": "string", "title": "Value column", "x-omnicore-widget": "column", "x-omnicore-dependsOn": "datasource" },
    "target": { "type": "number", "title": "Target" }
  }
}
```

- The designer builds the settings form from it and checks every change against it.
- `"x-omnicore-widget": "datasource"` gives a picker of the dashboard's data sources.
- `"x-omnicore-widget": "column"` with `"x-omnicore-dependsOn": "<property>"` gives a picker of that data source's
  columns.
- `"x-omnicore-widget": "field"` gives a picker of the form's perspective fields (a form component) or the view's
  selected fields (a view type).
- The part reads the saved values as `this.context.config`.

## Endpoints and connections

A part declares endpoints; the dashboard connects one part's provider to another's consumer, or a provider to a data
source parameter. Parts never refer to each other.

| Kind | Value shape | Example |
|---|---|---|
| `table` | `{ columns, rows, total? }` | A grid sharing its filtered rows |
| `row` | `{ columns, values, entityId? }` | A grid's selected row |
| `field` | `{ name, type, values: [] }` | A chart's selected category |
| `event` | Any JSON | "Slice clicked" |

- `table`, `row` and `field` are **state**: a consumer that connects later gets the latest value at once. `null`
  clears it. Events aren't kept.
- Delivery is asynchronous and coalesced.
- `type` is a database field type (`Text`, `Integer`, `Decimal`, `DateTime`, `Reference`…). Integer and Decimal are
  interchangeable.
- Providing through an undeclared endpoint, or a value of the wrong shape, throws with the part's and endpoint's names.

A field or row provider can fill a **data source parameter**, so clicking a slice filters a grid's data source.

## harness.json

Only for `npm run harness`, never packed:

```json
{
  "datasources": [
    { "name": "people",
      "columns": [ { "name": "name", "type": "Text", "label": "Name" }, { "name": "city", "type": "Text", "label": "City" } ],
      "rows": [ { "name": "Ada Lovelace", "city": "London" } ] }
  ],
  "webParts": [
    { "instanceId": "list", "type": "contoso.kpi-tile", "config": { "title": "People", "datasource": "people", "column": "name" } }
  ],
  "connections": []
}
```

Without a `harness.json`, the harness shows each part once with no settings. Form components and view types go in
`forms` and `views`, and a form component's other entities in `entities`: see [components.md](components.md#in-the-harness).
