# OmniCore query language

Used by `GET /api/entities` (the `query_entities` tool), view filters, dashboard data sources, plugin and workflow
queries, and (with the same operators) workflow conditions.

```text
GET /api/entities?$impl=Customer&$where=creditLimit > 1000 & city = 'Leeds'&$order=-creditLimit&$select=firstName,email&$take=20
```

## Parameters

| Parameter | Meaning | Example |
|---|---|---|
| `$impl` | Perspectives the entity must have: `,` = all of, `\|` = any of. Names or ids. | `Contact,Customer\|Supplier` (Contact and (Customer or Supplier)) |
| `$where` | A filter. Repeat it to AND several. | `city='Leeds' & creditLimit>1000` |
| `$order` | Sort keys: `field`, `field asc`, `field desc` or `-field`, comma-separated. | `-creditLimit,lastName` |
| `$select` | Fields to return. `_id` and `_version` always are; missing fields are `null`; `*` for all. `_created`, `_modified`, `_interfaces` can be selected. | `firstName,email,_interfaces` |
| `$skip`, `$take` | Paging, after filtering and sorting. `$take` is capped by the server's `MaxPageSize` (default 1,000); the MCP tools cap it lower. | `$skip=20&$take=20` |

Unknown parameters are a 400, so typos are caught. Values must be URL-encoded; `+` in a URL means a space, so send a
plus sign as `%2B`.

## Grammar

```text
expression := and ( '|' and )*          -- OR, lowest precedence
and        := term ( '&' term )*        -- AND
term       := '(' expression ')' | comparison
comparison := field op value
op         := =  !=  <  >  <=  >=  ~=   (also accepted: ==  <>)
value      := 'quoted' | "quoted" | bare-word | number | date | true | false | null
```

- **Fields** are system names, or the metadata fields `_id`, `_version`, `_created` and `_modified`.
- **Values are converted to the field's type** when the query is parsed: a wrong type is a 400.
- **Quotes:** double a quote inside a quoted string: `'O''Brien'`.
- **Text** comparisons ignore case. **`~=`** (contains) is Text only, ignores case, fails on a missing value, and never
  uses an index.
- **Missing values:** `field = null` matches entities without the field, `field != null` those with it. A missing
  value fails `=`, `<`, `>`, `<=`, `>=` and passes `!=`.
- **Limits:** 4,096 characters, parentheses 32 deep.
- **Errors** give the position: `'lots' is not a valid Decimal value for 'creditLimit' (at position 15)`.

## Types in filters

| Type | Write values as | Operators |
|---|---|---|
| Text | `'Leeds'` | all; `~=` contains |
| Integer, Decimal | `1000`, `12.5` | `= != < > <= >=` |
| Boolean | `true`, `false` | `=`, `!=` |
| DateTime | `2026-11-01` or `2026-11-01T09:00:00Z` | `= != < > <= >=` (as instants; no offset = UTC) |
| Reference | `'1e5a…'` (an entity id) | `=`, `!=` |
| Options | the option **key**: `'open'` | as Text |
| Json | — | can't be filtered usefully or indexed |

## Examples

| Filter | Finds |
|---|---|
| `creditLimit >= 1000 & creditLimit < 5000` | A range. |
| `city = 'Leeds' \| city = 'York'` | Either city. |
| `(status = 'open' \| status = 'held') & total > 100` | Grouping. |
| `email = null` | Entities without an email. |
| `lastName ~= 'smi'` | Smith, Smithers, Naismith. |
| `_modified >= 2026-11-01` | Changed since 1 November (UTC). |
| `manager = '1e5a…'` | Staff with a given manager. |

## Sorting

Numbers sort numerically, dates by instant, text by code point ignoring case. Entities without a value sort **last**
in both directions. Ties are broken by entity id, so paging is stable.

## Indexes and explain

Field indexes make `=`, `<`, `>`, `<=`, `>=` range scans (`&` intersects, `|` unions); every candidate is re-checked,
so results are the same with or without indexes. When the first sort key is indexed, results stream in order.
`explain_query` (`GET /api/entities/explain`) shows the plan: `candidates`, `fieldIndexesUsed`, `fullScan`,
`orderIndexUsed`.

## Security

Filtering, sorting or selecting on a field the caller can't read is a **403**, so a filter can't probe hidden values.
