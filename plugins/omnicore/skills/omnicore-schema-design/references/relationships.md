# OmniCore relationships

A relationship links two perspectives; the database keeps it consistent on every add, update and delete. It has a
name, a display name and two **ends**, each a perspective and a multiplicity:

| End | Needs |
|---|---|
| **One** | Only the perspective. |
| **Many** | The perspective **and a field**: a `Reference` field of that perspective, holding the id of the entity at the One end. |

| Kind | Ends | Example | Where the reference lives |
|---|---|---|---|
| One-to-many | One → Many | Customer → Order | `Order.customer` holds the customer's id |
| Many-to-one | Many → One | Staff → Staff (manager) | `Staff.manager` holds the manager's id |
| One-to-one | One → One | Badge → Staff | Exactly one end names a field (`Badge.holder`); no two badges may refer to the same staff member |

**Many-to-many isn't supported.** Model it with a link perspective holding two references (e.g. `Enrolment` with
`student` and `course`, two one-to-many relationships).

## What's enforced

| Operation | Check |
|---|---|
| Add or update an entity with the referencing perspective | A set reference must be the id of an existing entity with the referenced perspective (self-reference is allowed if it has both). In one-to-one, no other entity may already refer to the same target. |
| Remove the referenced perspective from an entity | Refused while others still refer to it. |
| Delete an entity | Refused while others refer to it (**restrict**; no cascades). Delete or re-point them first. |

Violations are **409 Conflict** with an `errors` list. A refused delete confirms that *some* entity refers to the
target, even one the caller can't see (no ids or counts are given).

- **Optional or mandatory** is up to the referencing perspective: mark the reference field required to make it
  mandatory.
- **Defining (or redefining) a relationship checks stored data**, refusing with up to 20 problems.
- The reference field is **indexed automatically**; the index can't be dropped while the relationship exists, and the
  perspective can't drop the field.
- Defining or deleting a relationship needs **Manage** on both perspectives. Deleting keeps the data and the index.

## In the tools

- Views show a relationship column as the referred-to entity's **name** (its first three Text fields with a value).
- Forms offer a **sub-grid** on the One side (a customer's orders) and a **lookup** on the side holding the reference
  (an order's customer). Both need a view of the perspective at the other end.

## Defining one

```http
PUT /api/schema/relationships/CustomerOrders
Content-Type: application/json

{
  "displayName": "Orders",
  "from": { "interface": "Customer", "multiplicity": "One" },
  "to": { "interface": "Order", "multiplicity": "Many", "field": "customer" }
}
```

occtl: `occtl schema relationship set CustomerOrders --from Order:Many:customer --to Customer:One`.

| You want | From | To |
|---|---|---|
| A customer's orders | Customer, One | Order, Many, field `customer` |
| A staff member's manager | Staff, Many, field `manager` | Staff, One |
| A badge for one staff member | Badge, One, field `holder` | Staff, One |
