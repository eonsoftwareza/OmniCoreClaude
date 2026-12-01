# OmniCore schema API

| Method and path | Description |
|---|---|
| `GET /api/schema` | `{ fields, interfaces, relationships, optionSets }` visible to the caller. |
| `GET /api/schema/fields/{name}/interfaces` | The perspectives that use a field. |
| `PUT /api/schema/fields/{name}` | `{ "displayName": "Credit Limit", "type": "Decimal", "description": "..." }`; Options fields add `optionSet`. The type can't change. |
| `DELETE /api/schema/fields/{name}` | System Admin; only a field no perspective uses. **202** with a background job (`/api/jobs/{id}`) removing its values from every entity. |
| `PUT /api/schema/optionsets/{name}` | `{ "displayName": "Order status", "options": [{ "key": "open", "value": "Open" }] }`. 400 `Invalid option set` lists every problem. |
| `DELETE /api/schema/optionsets/{name}` | **204**. Refused while a field uses it. |
| `PUT /api/schema/interfaces/{name}` | `{ "displayName": "Customer", "fields": [{ "field": "accountNumber", "required": true }, { "field": "email" }] }`. Replaces the field list. Every field must exist. |
| `PUT /api/schema/relationships/{name}` | `{ "displayName", "from": { "interface", "multiplicity", "field"? }, "to": { … } }`. Needs Manage on both. |
| `DELETE /api/schema/relationships/{name}` | **204**. Keeps data and index. |

## MCP tools (with --allow-writes)

| Tool | API |
|---|---|
| `define_option_set(name, displayName, options[{key,value}], description?)` | `PUT /api/schema/optionsets/{name}` |
| `define_field(name, displayName, type, description?, optionSet?)` | `PUT /api/schema/fields/{name}` |
| `define_perspective(name, displayName, fields[{field,required}], description?)` | `PUT /api/schema/interfaces/{name}` |

## Example: an order pipeline

1. `define_option_set` `orderStatus`: open → Open, awaiting-approval → Awaiting approval, shipped → Shipped.
2. `define_field` `orderNumber` (Text), `orderDate` (DateTime), `total` (Decimal), `status` (Options, `orderStatus`),
   `customer` (Reference).
3. `define_perspective` `Order`: orderNumber (required), orderDate (required), customer (required), status, total.
4. Relationship `CustomerOrders`: from Customer One, to Order Many with field `customer`.

## Validation messages

Every write is checked: perspectives must exist, fields must exist and be spelled exactly, values must fit the type,
required fields must be present and non-blank. All problems come back together:

```json
{ "title": "Entity failed schema validation", "status": 400,
  "errors": ["Interface 'Customer' requires field 'accountNumber' (Account Number)."] }
```
