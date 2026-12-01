# OmniCore forms

A **form** is a capture form for **one perspective**: its fields and web parts, laid out in the **zones** of a layout.
When someone opens an entity in the portal, its perspectives are offered, and under each, that perspective's forms (in
order of display name). A perspective with no forms gets **All fields**: each field in order, in one column.

## Definition (`PUT /api/forms/{name}`)

```json
{
  "displayName": "Customer details",
  "description": "Who the customer is, and their account.",
  "perspective": "Customer",
  "layout": "two-over-three",
  "zones": {
    "top-left": [
      { "id": "c1", "kind": "field", "field": "firstName", "config": { "label": "Given name", "readOnly": false } },
      { "id": "c2", "kind": "field", "field": "lastName" }
    ],
    "bottom-left": [
      { "id": "c3", "kind": "webpart", "webPart": "omnicore.heading", "config": { "text": "Account", "level": "large" } },
      { "id": "c4", "kind": "webpart", "webPart": "omnicore.subgrid", "config": { "title": "Orders", "relationship": "CustomerOrders", "view": "orders" } }
    ]
  }
}
```

**201** new, **200** replaced; **400** `Invalid form` lists every problem. Needs **Manage** on the perspective.

## Rules

- **Name:** 1–100 letters, digits, `.`, `-` and `_`, starting with a letter; not `index`, `layouts` or `webparts`.
- **Perspective and layout** are required on the first save and **can't change** afterwards.
- **Zones** must be the layout's (see layouts.md). At most 200 components, each with an `id` (1–64 letters, digits,
  `-`, `_`) unique on the form, and a `kind`: `field` (a field of the perspective, **at most once** on the form) or
  `webpart`.
- **`config`:** an object of at most 16 KB. Fields and built-in parts take only their own settings, text up to 4,000
  characters. A package's web part takes any object (it checks it itself).

## Components

| Component | `webPart` / kind | Settings |
|---|---|---|
| A field | `kind: "field"`, `field` | `label`, `hint`, `placeholder`, `readOnly` |
| Heading | `omnicore.heading` | `text`; `level`: `large` or `small` |
| Text | `omnicore.text` | `text` (several lines) |
| Divider | `omnicore.divider` | — |
| Sub-grid | `omnicore.subgrid` | `title`, `relationship`, `view` |
| Lookup | `omnicore.lookup` | `label`, `hint`, `placeholder`, `readOnly`, `relationship`, `view` |
| A package's part | its id | any JSON object |

`GET /api/forms/webparts` lists what can go on a form (built-in and the latest version of each package), with each
part's `properties` and `relationshipSide`.

## Relationships on a form

| Part | When | Shows |
|---|---|---|
| **Sub-grid** | The perspective is **referred to** (Customer in Customer → Orders) | A table of the entities that refer to this one, with a view's columns, filter and order |
| **Lookup** | The perspective **holds the reference field** (Order) | A search box and drop-down picking the entity it refers to |

Both need `relationship` (one where the perspective is on the part's side) and `view`: a view of the perspective at
the **other** end (for Customer → Orders, a view of Order on Customer's form). A lookup sets the reference field, so a
form has at most one lookup per relationship, and then not the reference field too. In one-to-one, the end with the
reference field is the "many" side. A self-relationship (Staff → manager) is offered both ways.

## Permissions

Seeing a form: Read (or Manage) on its perspective. Editing through it: **Write** on the perspective (otherwise the
portal shows it read-only). Designing: Manage.

## After a schema change

A form reports `problems` whenever it's read: a field no longer in its perspective, a sub-grid whose view was deleted.

## Designing well

- Put required fields first, in the perspective's order, so a new entity can be saved quickly.
- Group with headings and dividers; use a sidebar layout for related lists (sub-grids).
- Make read-only what's set by plugins or workflows.
- Forms are stored as resources `forms/<name>.json`; only this API writes there.
