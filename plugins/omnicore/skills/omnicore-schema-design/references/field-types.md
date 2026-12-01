# OmniCore field types

| Type | JSON value | In queries | Use for |
|---|---|---|---|
| `Text` | string | Compared ignoring case; `~=` contains works only on Text | Names, codes, emails, free text |
| `Integer` | number (64-bit integer) | `= != < > <= >=` | Counts, whole quantities |
| `Decimal` | number | `= != < > <= >=` | Money, measurements |
| `Boolean` | `true` / `false` | Only `=` and `!=` | Flags |
| `DateTime` | ISO 8601 string | Compared as instants; no offset = UTC | Dates and times |
| `Reference` | GUID string | Only `=` and `!=` | Another entity's id; relationships use these |
| `Json` | any JSON value | Not type-checked; can't be indexed | Opaque structured data |
| `Options` | string: an option's **key** | Queried, sorted and indexed as Text | A fixed list (status, tier) |

- **The type can't change** once the field is defined. Pick it carefully; to "change" it, make a new field.
- An **Options** field must name an option set (`optionSet`); no other type may. Its set can change later.
- Writes are validated: every field must exist, be spelled exactly as defined, and hold a value of its type (an Options
  field: one of its set's keys; a write may use any case and is stored in the set's spelling).

## Option sets

A named, ordered list of key/value pairs, 1–1,000 options. Keys up to 100 characters, unique ignoring case, no space at
either end; values up to 200 characters. The key is stored and queried; the value is shown in forms (a searchable
drop-down) and views (`_display`). Several fields can share a set.

API: `PUT /api/schema/optionsets/orderStatus` with
`{ "displayName": "Order status", "options": [{ "key": "open", "value": "Open" }, { "key": "shipped", "value": "Shipped" }] }`.

## Fields

`PUT /api/schema/fields/creditLimit` with `{ "displayName": "Credit Limit", "type": "Decimal", "description": "…" }`;
an Options field adds `"optionSet": "orderStatus"`. Defining an existing field updates its display name, description
and option set (the type must match).
