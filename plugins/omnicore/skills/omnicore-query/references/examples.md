# Questions → OmniCore queries

These use the sample schema (Contact: firstName, lastName, email, phone, city; Customer: accountNumber, firstName,
lastName, email, creditLimit; Staff: employeeId, firstName, lastName, department, startDate, manager, email, phone,
with the StaffManager relationship on `manager`). Check the real schema with `describe_schema` first.

| Question | Tool and arguments |
|---|---|
| How many customers are there? | `aggregate` `impl=Customer`, `select="customers=cnt()"` |
| How many customers in each city? | `aggregate` `impl=Customer,Contact`, `select="city=city, customers=cnt()"`, `group=city`, `order=-customers` (city is a Contact field, so the entity must be both) |
| Total and average credit limit | `aggregate` `impl=Customer`, `select="total=sum(creditLimit), average=avg(creditLimit)"` |
| Departments with more than 5 staff | `aggregate` `impl=Staff`, `select="department=department, people=cnt()"`, `group=department`, `having="people > 5"` |
| Top 10 customers by credit limit | `query_entities` `impl=Customer`, `order=-creditLimit`, `select="accountNumber,lastName,creditLimit"`, `take=10` |
| Contacts in Leeds or York without an email | `query_entities` `impl=Contact`, `where="(city = 'Leeds' \| city = 'York') & email = null"` |
| People called Smith-something | `query_entities` `where="lastName ~= 'smith'"` |
| Staff who started this year | `query_entities` `impl=Staff`, `where="startDate >= 2026-01-01"`, `order=startDate` |
| Who reports to Ann? | find Ann's `_id` (`query_entities` `impl=Staff`, `where="firstName = 'Ann'"`), then `where="manager = '<id>'"` |
| Changed in the last week | `query_entities` `where="_modified >= 2026-11-19"`, `order=-_modified`, `select="_modified,_interfaces,firstName"` |
| Customers who are also staff | `query_entities` `impl="Customer,Staff"` |
| Either a customer or a supplier | `query_entities` `impl="Customer\|Supplier"` |

## Tips

- A perspective's name and a field's system name are case-insensitive in queries, but write them as the schema does.
- To count matches of a filter, put the filter in `aggregate`'s `where` with `select="n=cnt()"` and no `group`.
- To find an entity "by name", use `~=` on a Text field, then confirm with `get_entity`.
- If a result is cut (`truncated`) ask for fewer fields, or page with `skip`; if `hasMore` is true there are more.
- For "what the users see", prefer the saved view (`view_rows`) the portal uses: it has the same columns and filter.
