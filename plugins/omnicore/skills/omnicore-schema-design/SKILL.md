---
name: omnicore-schema-design
description: Design or change an OmniCore database schema - fields and their types, option sets, perspectives (interfaces) with required fields, and relationships between perspectives - and apply it with the omnicore MCP write tools, occtl or the REST API. Use when someone wants to model new data in OmniCore, add or change a field or perspective, add a picklist, link two kinds of entity, or asks how to structure their OmniCore schema.
---

# Designing an OmniCore schema

## The model

- **Fields** live in one global **catalogue**: a system name (`creditLimit`, the JSON key), a display name
  (`Credit Limit`), a **type** and a description. Every perspective that needs a credit limit uses the same field.
  System names are unique ignoring case and can't start with `_`. **A field's type can never change.**
- A **perspective** (API: *interface*) is a named, ordered list of fields, each **required or not**. Requiredness
  belongs to the perspective: `email` can be required on Contact and optional on Customer. Each has a stable id.
  Views, forms, permissions and workflow triggers are all per perspective.
- An **entity** implements any number of perspectives and **shares** their fields: a person who is a Contact, a
  Customer and Staff is one entity with one `firstName`. So model *roles* as perspectives, not copies.
- **Option sets** are key/value lists for `Options` fields (`open` → *Open*). Keys are stored; values are shown.
- **Relationships** link two perspectives through a `Reference` field, and are enforced (restrict on delete).

## How to design

1. **Read what exists** (`describe_schema`). Reuse fields already in the catalogue (`email`, `firstName`) instead of
   making `customerEmail`: shared fields are the point. Check `fieldsInNoPerspective` for orphans to reuse.
2. **Name things consistently:** fields camelCase (`orderNumber`), perspectives PascalCase singular (`Order`),
   option sets camelCase (`orderStatus`), relationships PascalCase (`CustomerOrders`), option keys lower-case and
   stable (`awaiting-approval`).
3. **Choose types carefully** — they're permanent. Money and quantities with fractions: Decimal. Counts: Integer.
   Dates and times: DateTime. Yes/no: Boolean. A fixed list: Options (not Text). A link to another entity:
   Reference (with a relationship). Free-form structures: Json (not queryable or indexable — avoid if you'll filter).
   See [references/field-types.md](references/field-types.md).
4. **Mark required** only what every entity of that perspective must have from its first save: making a field
   required later doesn't re-check stored entities, they fail on their next save.
5. **Plan relationships**: the **Many** end holds a Reference field to the **One** end (`Order.customer` → Customer).
   Many-to-many isn't supported: model it as a link perspective with two references. See
   [references/relationships.md](references/relationships.md).
6. **Present the design** to the user as a table (perspective → fields, type, required) and relationships, and get a
   yes before changing anything.

## Applying it (in this order)

With the MCP server started with `--allow-writes` (each call is destructive; confirm first):

1. `define_option_set` for each picklist.
2. `define_field` for each new field (`type`: Text, Integer, Decimal, Boolean, DateTime, Reference, Json, Options, File, RichText; an
   Options field names its `optionSet`).
3. `define_perspective` — this **replaces the whole field list**, so to add a field to an existing perspective pass
   all its current fields plus the new one, in order.
4. Relationships: there's no MCP tool yet. Use occtl or the API:
   `occtl schema relationship set CustomerOrders --from Order:Many:customer --to Customer:One`, or
   `PUT /api/schema/relationships/CustomerOrders` (shape in [references/api.md](references/api.md)).
5. Check with `describe_schema`, and create a test entity if the user wants.

Equivalent occtl: `occtl schema optionset set orderStatus --option open=Open --option shipped=Shipped`,
`occtl schema field set creditLimit --type Decimal --display-name "Credit Limit"` (`--option-set S` for Options),
`occtl schema perspective set Order --fields "orderNumber!,status"` (`!` = required) or `--add-field f` to add one
without restating the rest. The maker site has Fields, Option sets, Perspectives and Relationships pages.

## Permissions

Creating a perspective needs System Admin; changing one needs **Manage** on it. Changing a field needs Manage on every
perspective that uses it. A relationship needs Manage on both ends. Deleting a field (only once no perspective uses
it) is System Admin and runs in the background, removing its values from every entity. A 403 means ask an admin.

## Gotchas

- Removing a field from a perspective **keeps** entities' values; deleting the field removes them everywhere.
- A field a relationship uses can't be removed from its perspective while the relationship exists.
- Defining a relationship checks existing data and is refused (listing up to 20 problems) if any entity breaks it.
- Removing an option from a set leaves entities holding its key until they're next saved.
- An option set can't be deleted while a field uses it.
- To move schema between servers, use a solution (see the omnicore-solutions skill), not hand-copying.
