# OmniCore aggregation

`GET /api/entities/aggregate` (the `aggregate` tool) groups entities and totals each group. `$impl` and `$where` choose
the entities **before** grouping, exactly as for a query; the other parameters work on the grouped rows, by alias.

```text
GET /api/entities/aggregate?$impl=Payroll&$select=name=employeeName, count=cnt(), most=max(salary)&$group=employeeName&$having=most > 10000&$order=-most
→ [{ "name": "Grace Hopper", "count": 100, "most": 107000 }, { "name": "Alan Turing", "count": 50, "most": 35000 }]
```

## Parameters

| Parameter | Meaning | Example |
|---|---|---|
| `$select` | Required. Comma-separated `alias=expression`: a field in `$group`, or a function. A bare `field` is short for `field=field`. | `name=employeeName, count=cnt(), most=max(salary)` |
| `$group` | Fields to group by. Leave out to total every matching entity into one row. | `employeeName` |
| `$having` | A filter over the **aliases**, after grouping. | `most > 10000` |
| `$order` | Sort keys over the aliases. | `-most` |

## Functions

| Function | Result | Field types |
|---|---|---|
| `cnt()` | Entities in the group. | — |
| `cnt(field)` | How many of them have a value for the field. | Any |
| `sum(field)`, `avg(field)` | Total and mean of the values present. | Integer, Decimal |
| `min(field)`, `max(field)` | Smallest and largest value present (Text ignoring case). | Integer, Decimal, DateTime, Text |

## Rules

- **Without `$group`** the result is always one row, even when nothing matches: `cnt()` is `0` and the others `null`.
  **With `$group`**, nothing matching is `[]`.
- **Missing values** in a group field form their own group (`null`, sorted last). Functions ignore missing values.
- **Text groups ignore case**: `Leeds` and `LEEDS` are one group.
- **Types in `$having`:** `cnt` aliases are Integer, `sum`/`avg` Decimal, `min`/`max`/grouped fields their field's type.
- **Security:** only entities the caller can see are counted, and every field in `$where`, `$group` and `$select`
  must be readable (else 403).
- **400s:** a plain field that isn't grouped, an unknown function or field, a function on the wrong type
  (`sum(firstName)`), an alias used twice, an alias in `$having`/`$order` that isn't selected, metadata fields, and
  grouping on a Json field.
- **Cost:** every matching entity is loaded once; memory grows with the number of groups.

## Counting

```text
$impl=Customer&$where=creditLimit > 1000&$select=count=cnt()
```

Dashboards' aggregate data sources take the same `select`, `group`, `having`, `where` and `order`.
