# What OmniCore definitions contain

The JSON shapes occtl returns with `-o json`. For views, forms, dashboards and workflows it's the Database API's JSON
(`GET /api/views/{name}`, `/api/forms/…`, `/api/dashboards/…`, `/api/workflows/…`) unchanged. Every one of those has
`name`, `displayName`, `description`, `modified`, `modifiedBy` and `problems` (a list; empty when nothing's wrong).

## Field types

| Type | Stored as | Notes |
|---|---|---|
| `Text` | string | Compared ignoring case; `~=` is "contains". |
| `Integer` | 64-bit integer | |
| `Decimal` | number | |
| `Boolean` | `true` / `false` | `=` and `!=` only. |
| `DateTime` | ISO 8601 string | Compared by instant. |
| `Reference` | GUID string | Another entity's id. Relationships are built on Reference fields. `=` and `!=` only. |
| `Options` | string: an option's **key** | Names an option set. |
| `Json` | any JSON | Not type-checked, not indexable. |
| `File` | `{ name, contentType, size, path }` | What the file is, not its bytes. |
| `RichText` | string: cleaned HTML | |

Every entity also has metadata fields: `_id`, `_version`, `_created`, `_modified`, `_createdBy`, `_modifiedBy` and
`_interfaces` (its perspectives). Views can show `_created` and the like as columns.

A field's type can't change once it exists.

## Schema (`occtl schema get -o json`)

```json
{
  "fields": [ { "systemName": "stage", "displayName": "Stage", "type": "Options", "description": "…", "optionSet": "opportunityStage" } ],
  "interfaces": [ { "name": "Opportunity", "displayName": "Opportunity", "id": "da3a…", "fields": [ { "field": "stage", "required": true } ] } ],
  "relationships": [ … ],
  "optionSets": [ … ]
}
```

## Perspective

```yaml
name: Staff
displayName: Staff Member
fields:
- field: employeeId
  required: true
- field: department
  required: false
description:
id: 84d016e3-d80b-4228-89d8-69d4f71642bb
groups:
- Person
```

- `fields` is in display order. A field listed here is the same field wherever else it's listed.
- `groups` names the groups the perspective belongs to.

## Option set

```yaml
name: opportunityStage
displayName: Opportunity stage
options:
- key: closed-won
  value: Closed won
description: Sales stages for opportunities, including won and lost outcomes.
fields:
- stage
```

`key` is what's stored and what queries compare (`stage = 'closed-won'`). `value` is the label people see.

## Relationship

| Key | |
|---|---|
| `name`, `displayName` | |
| `kind` | `OneToMany` or `ManyToOne`. |
| `from`, `to` | `{ perspective, multiplicity: "One" \| "Many", field? }`. The **Many** side names the Reference field that holds the link. |

`Company (One) → Contact.company (Many)`: each Contact's `company` field holds a Company's id. A relationship can link
a perspective to itself (`Staff.manager → Staff`).

## View

```json
{
  "name": "crm-open-opportunities", "displayName": "Open Opportunities", "description": "…",
  "perspective": "Opportunity", "perspectiveId": "…",
  "columns": [ { "field": "opportunityName", "label": "Opportunity" } ],
  "filter": "stage != 'closed-won' & stage != 'closed-lost'",
  "order": "expectedCloseDate,-value",
  "pageSize": 50,
  "modified": "…", "modifiedBy": "…",
  "problems": []
}
```

- `filter` is in the query language (`&` and, `|` or, `!=`, `~=`…). Values for Options fields are keys.
- `order` is comma-separated fields, `-` for descending.
- A column's `label` overrides the field's display name; `null` when it isn't overridden.
- `problems` lists what's broken, such as a column naming a field the perspective no longer has.

## Form

`occtl form get CustomerDetails`:

```json
{
  "name": "CustomerDetails",
  "displayName": "Customer Details",
  "description": null,
  "perspective": "Customer",
  "perspectiveId": "86304e7d-…",
  "layout": "two-over-three",
  "zones": {
    "top-left": [ { "id": "c3vt09g", "kind": "field", "field": "accountNumber", "config": {} } ],
    "top-right": [
      { "id": "cxaudr4", "kind": "webpart", "webPart": "omnicore.subgrid",
        "config": { "relationship": "CustomerOrder", "view": "OrdersByCustomer" } }
    ]
  },
  "modified": "…", "modifiedBy": "…",
  "problems": []
}
```

`occtl form list -o json` gives `{ name, displayName, perspective, perspectiveId, layout, components, modified,
modifiedBy }` for each form, where `components` is how many fields and web parts it places.

- `kind: "field"` places a field. Its `config` can set `label`, `hint`, `placeholder` and `readOnly`.
- `kind: "webpart"` places a web part. Built-in form parts:

  | Web part | Shows | Config |
  |---|---|---|
  | `omnicore.heading` | A heading over a group of fields | `text`, `level` (`large`, `small`) |
  | `omnicore.text` | A paragraph of explanation | `text` |
  | `omnicore.divider` | A line | — |
  | `omnicore.subgrid` | The entities that refer to this one, such as a customer's orders | `relationship` (this perspective on the One side), `view` (of the other perspective), `title` |
  | `omnicore.lookup` | A picker for the entity this one refers to, such as an order's customer | `relationship` (this perspective on the Many side), `view`, `label`, `hint`, `placeholder`, `readOnly` |

  Installed web part packages can add more.

## Layouts

Forms and dashboards use the same layouts. Zones are listed in reading order.

| Layout | Zones |
|---|---|
| `one-column` | `main` |
| `two-columns` | `left`, `right` |
| `three-columns` | `left`, `middle`, `right` |
| `header-two-columns` | `header`; `left`, `right` |
| `two-over-three` | `top-left`, `top-right`; `bottom-left`, `bottom-middle`, `bottom-right` |
| `main-sidebar` | `main` (wide), `sidebar` |
| `header-main-sidebar` | `header`; `main` (wide), `sidebar` |
| `header-two-columns-footer` | `header`; `left`, `right`; `footer` |

A server can have more: the omnicore MCP server's `get_building_blocks` lists the current ones.

## Dashboard

`occtl dashboard get crm-overview`:

```json
{
  "name": "crm-overview",
  "displayName": "CRM Overview",
  "description": "…",
  "layout": "header-two-columns-footer",
  "dataSources": [
    { "name": "openByStage", "kind": "aggregate", "perspective": "Opportunity",
      "select": "stage=stage, amount=sum(value)", "group": "stage",
      "where": "stage != 'closed-won' & stage != 'closed-lost'", "order": "stage", "take": 20 },
    { "name": "selectedOpportunities", "kind": "query", "perspective": "Opportunity",
      "fields": ["opportunityName", "company", "stage", "value"], "where": "…", "order": "expectedCloseDate,-value", "take": 100,
      "parameters": [ { "name": "stage", "field": "stage", "operator": "=" } ] }
  ],
  "zones": {
    "header": [ { "id": "deal-count", "webPart": "omnicore.card", "version": null,
                  "config": { "title": "Open Opportunities", "datasource": "pipelineSummary", "value": "deals" } } ],
    "left": [ { "id": "stage-chart", "webPart": "omnicore.bar-chart-horizontal", "version": null, "config": { "datasource": "openByStage" } } ]
  },
  "connections": [
    { "part": "stage-chart", "endpoint": "selectedCategory", "dataSource": "selectedOpportunities", "parameter": "stage" }
  ],
  "modified": "…", "modifiedBy": "…",
  "parts": [ { "id": "deal-count", "webPart": "omnicore.card", "version": null, "config": { … } } ],
  "problems": []
}
```

- **Data sources** (`kind`):
  - `aggregate`: grouped totals (`select` as `alias=field` or `alias=fn(field)`, `group`, `having`).
  - `query`: entities of a perspective (`fields`).
  - `view`: a view's rows (`view`).
  - `static`: fixed `columns` and `rows`.

  All can have `where`, `order` and `take`. Unused keys are `null`.
- **Parameters** make a data source filterable from outside: `{ name, field, operator }` adds `field <operator> value`
  once a value arrives.
- **Parts** (`zones`) name a `webPart`, a `version` (`null` for built-ins; a package version for custom parts), and a
  `config` whose `datasource` names one of the data sources.
- **Connections** link a part's provider endpoint to a data source parameter (`dataSource`, `parameter`) or to another
  part's consumer endpoint. Above, clicking a bar in `stage-chart` filters `selectedOpportunities` to that stage.
- `parts` repeats every part from `zones` as one flat list, which is easier to search.
- Data sources run with the **viewer's** permissions.

## Workflow

`occtl workflow get TestWorkflow` (System Admin):

```json
{
  "name": "TestWorkflow",
  "displayName": "Test Workflow",
  "description": null,
  "enabled": true,
  "trigger": { "kind": "entity", "perspective": "Staff", "operations": ["added", "updated"], "fields": null, "schedule": null },
  "inputs": [],
  "nodes": [
    { "id": "log", "type": "omnicore.log", "label": null,
      "config": { "message": "{{input.before.firstName}} changed to {{input.after.firstName}}" }, "x": 224, "y": 40 }
  ],
  "edges": [
    { "id": "start", "from": null, "to": "log", "condition": null, "x": null, "y": null },
    { "id": "end", "from": "log", "to": null, "condition": null, "x": null, "y": null }
  ],
  "startX": …, "startY": …,
  "modified": "…", "modifiedBy": "…",
  "startValues": …,
  "problems": []
}
```

- **Trigger** `kind`:
  - `entity`: a `perspective`, its `operations` (`added`, `updated`…), optionally only some `fields`.
  - `schedule`: runs on its `schedule`.
  - `manual`: started by a person or the API, with the declared `inputs`.
- **Nodes** have a `type`. Built-in types start with `omnicore.`; custom ones come from plugin packages (their
  `[WorkflowNode]` ids). `config` sets each input, and text can use placeholders: `{{input.after.firstName}}` for the
  trigger's values, `{{nodeId.output}}` for an earlier node's output.
- **Edges** run `from` → `to`. `from: null` is the start and `to: null` the end. A `condition` (such as
  `band.needsReview = true`) decides whether the edge is followed.
- `x`, `y`, `startX` and `startY` are only the designer's layout.
- `occtl workflow list` adds whether each is enabled and how its last run went.

## Solution catalog item

```json
{ "kind": "forms", "key": "CustomerDetails", "title": "Customer Details", "detail": "Customer",
  "requires": "perspectives:Customer, fields:accountNumber, …, relationships:CustomerOrder, views:OrdersByCustomer" }
```

`requires` is a comma-separated list of `kind:key`. For a form, `detail` is its perspective; for a dashboard, its
layout; for a view, its perspective.
