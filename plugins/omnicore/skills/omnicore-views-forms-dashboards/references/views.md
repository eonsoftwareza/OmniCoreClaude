# OmniCore views

A **view** is a sortable, searchable table over the entities of **one perspective**. It names its perspective by id, so
renaming the perspective's display name doesn't break it. Views are what the portal lists, what sub-grids and lookups
show, and one kind of dashboard data source.

## Definition (`PUT /api/views/{name}`)

```json
{
  "displayName": "Customers by credit",
  "description": "Customers with credit, biggest first.",
  "perspective": "Customer",
  "columns": ["accountNumber", { "field": "lastName", "label": "Surname" }, "creditLimit", "_created"],
  "filter": "creditLimit > 0",
  "order": "-creditLimit",
  "pageSize": 50
}
```

Only `perspective` and `columns` are required. **201** for a new view, **200** for a replaced one; an invalid view is a
**400** `Invalid view` listing every problem. Needs **Manage** on the perspective (and on the old one when a view moves
to another perspective).

## Rules

- **Name:** 1–100 letters, digits, `.`, `-` and `_`, starting with a letter. Names ignore case and keep the spelling of
  the first save.
- **Columns:** 1–100, each a field of the perspective (or `_created` / `_modified`), no repeats, optional `label` up
  to 200 characters. A column's heading is its label, else the field's display name.
- **Filter and order:** the query language, using only the perspective's fields and metadata.
- **Page size:** 1–1,000.

## Rows (`GET /api/views/{name}/rows`, the `view_rows` tool)

| Parameter | |
|---|---|
| `search` | Every word must appear, ignoring case, in at least one Text column. At most 10 words of 100 characters; a view with no Text columns can't be searched (400). |
| `$order` | Sort by the view's columns. Default: the view's order. |
| `$where` | A further filter over the view's columns (and `_id`), ANDed with the view's filter. |
| `related` | `related=CustomerOrders:<id>`: only rows referring to that entity (a sub-grid). The view's perspective must hold the reference. |
| `$skip`, `$take` | Paging; `$take` defaults to the view's page size. |

Response: `columns` (`field`, `label`, `heading`, `type`, and `references` for relationship columns), `rows` (each
`_id`, `_version`, one value per column, and `_display` with names for relationship and Options columns), `order`,
`skip`, `take`, `total` (rows matching before paging) and `hasMore`.

**Relationship columns** show the referred-to entity's name: its first three Text fields with a value, joined with
` · ` (`"_display": { "manager": "E-1 · Grace · Hopper" }`); `null` if the reader can't see that perspective.
**Options columns** show the option's value in `_display`; search matches values as well as keys.

## After a schema change

A view reports `problems` against the current schema whenever it's read. A view with problems doesn't run: its rows are
a **409** `View out of date` until it's saved again (fix the columns or filter, then save).

## Designing well

- Put the identifying column first (an account number or name): the portal links rows by it.
- Include at least one Text column, or the view can't be searched.
- Keep the filter for what defines the list ("open orders"); users narrow further with search.
- A sub-grid or lookup needs a view of the perspective at the other end of its relationship; make one with the
  columns that identify an entity.

## Other ways

occtl: `occtl view set <name> --perspective P --columns "a, b=Heading" [--filter] [--order] [--page-size n]`
(options left out keep their values), `occtl view list|get|delete`, `occtl view show <name> --search smith`.
The maker site's **Views** page has a designer with a live preview.
