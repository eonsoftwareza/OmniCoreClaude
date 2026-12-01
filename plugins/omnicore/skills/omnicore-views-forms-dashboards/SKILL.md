---
name: omnicore-views-forms-dashboards
description: Design OmniCore views (searchable tables of a perspective), forms (capture forms with fields, sub-grids, lookups and web parts in a layout's zones) and dashboards (charts, grids and cards over aggregate, query, view or static data sources, with connections between parts), and read the ones that exist through the omnicore MCP tools. Use when someone wants a list, table, screen, form, report page, chart or dashboard in OmniCore, or asks why one shows a problem.
---

# Views, forms and dashboards in OmniCore

All three are JSON definitions the database validates on every save and re-checks against the schema whenever they're
read (they report `problems`; a view with problems doesn't run: its rows are a 409 *View out of date* until it's saved
again).

| | What it is | Who can read | Who can design |
|---|---|---|---|
| **View** | A table over **one perspective**: columns, a fixed filter, a default sort, a page size | Read on the perspective | Manage on the perspective |
| **Form** | A capture form for **one perspective**, in a layout's zones | Read or Manage on the perspective (editing through it needs Write) | Manage on the perspective |
| **Dashboard** | Web parts in a layout's zones, reading the dashboard's data sources | Anyone signed in (data sources run with the reader's permissions) | System Admin |

## Workflow

1. `describe_schema` for the perspective's fields, types and relationships.
2. See what exists: `list_views`, `list_dashboards` (and `view_rows` / `run_dashboard_data` to see the data).
3. Draft the JSON (shapes below and in the references), keeping to the rules: names are 1–100 letters, digits, `.`,
   `-`, `_`, starting with a letter; display names up to 200 characters, descriptions 2,000.
4. **Check the data side first**: run a view's filter and order with `query_entities`, and a dashboard data source's
   select/group with `aggregate`, so the design shows something.
5. Show the user the design, then save it. The MCP server has no tools to save these yet, so use:
   - views: `occtl view set customers --perspective Customer --columns "accountNumber, lastName=Surname, creditLimit" --filter "creditLimit > 0" --order -creditLimit`,
     or `PUT /api/views/{name}`;
   - forms: `PUT /api/forms/{name}`, or the maker site's form designer;
   - dashboards: `PUT /api/dashboards/{name}`, or the maker site's dashboard designer;
   - or put them in a solution file and import it (omnicore-solutions skill).
6. Read it back (`list_views`, `list_dashboards name=…`) and fix any `problems`.

## A view

```json
{ "displayName": "Customers by credit", "perspective": "Customer",
  "columns": ["accountNumber", { "field": "lastName", "label": "Surname" }, "creditLimit", "_created"],
  "filter": "creditLimit > 0", "order": "-creditLimit", "pageSize": 50 }
```

1–100 columns of the perspective's fields (or `_created`/`_modified`); page size 1–1,000. Search matches every word in
some Text column. A relationship's reference column shows the referred-to entity's name. Details:
[references/views.md](references/views.md).

## A form

```json
{ "displayName": "Customer details", "perspective": "Customer", "layout": "two-columns",
  "zones": {
    "left":  [ { "id": "c1", "kind": "field", "field": "accountNumber", "config": { "readOnly": true } },
               { "id": "c2", "kind": "field", "field": "firstName", "config": { "label": "Given name" } } ],
    "right": [ { "id": "h1", "kind": "webpart", "webPart": "omnicore.heading", "config": { "text": "Orders", "level": "large" } },
               { "id": "g1", "kind": "webpart", "webPart": "omnicore.subgrid", "config": { "relationship": "CustomerOrders", "view": "orders" } } ] } }
```

Perspective and layout **can't change** after the first save. Each field at most once. Sub-grid on the One side,
lookup on the side holding the reference, each needing a view of the **other** end. Details:
[references/forms.md](references/forms.md).

## A dashboard

```json
{ "displayName": "Staff overview", "layout": "two-columns",
  "dataSources": [
    { "name": "byDepartment", "kind": "aggregate", "perspective": "Staff", "select": "department=department, people=cnt()", "group": "department", "order": "-people" },
    { "name": "people", "kind": "query", "perspective": "Staff", "fields": ["employeeId", "lastName", "department"], "order": "lastName",
      "parameters": [ { "name": "department", "field": "department", "operator": "=" } ] } ],
  "zones": {
    "left":  [ { "id": "donut", "webPart": "omnicore.donut-chart", "config": { "title": "People", "datasource": "byDepartment", "category": "department", "value": "people" } } ],
    "right": [ { "id": "list", "webPart": "omnicore.grid", "config": { "title": "Staff", "datasource": "people" } } ] },
  "connections": [ { "part": "donut", "endpoint": "selectedCategory", "dataSource": "people", "parameter": "department" } ] }
```

Clicking a slice sets `people`'s `department` parameter; a parameter with no values doesn't filter. Data source kinds,
parameters, web parts and their settings: [references/dashboards.md](references/dashboards.md). Layouts (for forms
and dashboards): [references/layouts.md](references/layouts.md).
