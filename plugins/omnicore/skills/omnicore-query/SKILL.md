---
name: omnicore-query
description: Answer questions about the data in an OmniCore database - find, filter, sort, count and total entities with OmniCore's query language ($impl, $where, $order, $select, paging) and aggregates (cnt, sum, avg, min, max with $group and $having), through the omnicore MCP tools, occtl or the REST API. Use when someone asks what's in OmniCore, how many of something there are, for a list or report of entities, or to write or fix an OmniCore query or filter.
---

# Querying OmniCore

OmniCore stores **entities**: flat JSON documents with `_id`, `_version`, `_created`, `_modified`, `_interfaces` and
fields keyed by **system name** (`creditLimit`, not "Credit Limit"). An entity has one or more **perspectives** (the API
calls them *interfaces*: Contact, Customer, Staff…). Fields are shared: an entity that is both a Contact and a Customer
has one `firstName`.

Everything runs as the signed-in user: they see only the perspectives and fields their roles let them read.

## Workflow

1. **Learn the schema first.** Call `describe_schema` (or read the `omnicore://schema` resource). Note each field's
   system name and **type**: values in a filter are converted to the field's type, so `creditLimit > 'lots'` is a 400,
   not an empty result. Options fields store an option **key** (`open`), not its label (`Open`).
2. **Pick the tool:**
   - a list of entities → `query_entities` (`impl`, `where`, `order`, `select`, `skip`, `take`);
   - how many / totals / averages / "top N by" → `aggregate`. **Never count by paging through entities.**
   - "what does view X show" → `list_views`, then `view_rows`;
   - "the numbers on dashboard Y" → `list_dashboards`, then `run_dashboard_data`;
   - one entity → `get_entity` (with `perspective` to see it as its form shows it).
3. **Select only what's needed** (`select = "firstName,lastName,city"`). Results are capped (rows and characters);
   when `hasMore` is true or there's a `truncated` note, page with `skip` or narrow the query, and tell the user the
   answer is partial if you stop.
4. **Show your query.** Say which perspective and filter you used, so the user can check it or reuse it in a view.

## The filter in one screen

```text
expression := and ( '|' and )*      OR, lowest precedence
and        := term ( '&' term )*    AND
term       := '(' expression ')' | field op value
op         := =  !=  <  >  <=  >=  ~=        (== and <> also accepted)
value      := 'quoted' | "quoted" | bare-word | number | date | true | false | null
```

- Text comparisons **ignore case**; `~=` is "contains" (Text only, never uses an index).
- Quote text with single quotes; double a quote inside: `lastName = 'O''Brien'`.
- `field = null` finds entities **without** the field; `field != null` those with it. A missing value fails `=`, `<`,
  `>`, `<=`, `>=` and passes `!=`.
- Dates are ISO 8601, compared as instants (UTC if no offset): `_modified >= 2026-11-01`.
- Boolean and Reference fields take only `=` and `!=`. A Reference holds another entity's `_id`.
- `$impl`: `Contact,Customer` = both; `Customer|Supplier` = either; mix: `Contact,Customer|Supplier`.
- `$order`: `-creditLimit,lastName` (or `creditLimit desc`). Missing values sort last both ways; ties by id.
- Filtering, sorting or selecting a field the user can't read is a **403**: report it, don't work around it.

Full grammar, examples and indexes: [references/query-language.md](references/query-language.md).
Aggregates: [references/aggregation.md](references/aggregation.md).
Worked questions → queries: [references/examples.md](references/examples.md).

## Without the MCP server

- occtl: `occtl entity query --impl Customer --where "creditLimit > 1000" --order -creditLimit -o json`
- REST: `GET /api/entities?$impl=Customer&$where=...` (URL-encode; send `+` as `%2B`), `GET /api/entities/aggregate?...`,
  and `POST /api/entities/query` for queries too long for a URL.

## Errors

The server's message says what's wrong and where: `'lots' is not a valid Decimal value for 'creditLimit' (at position
15)`. Fix the query from it. 400 = the query is wrong; 403 = the user may not read that perspective or field; 404 = no
such entity, view or dashboard (or the user can't see it); 409 on a view = the view is out of date with the schema.
