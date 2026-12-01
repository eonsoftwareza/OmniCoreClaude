---
name: omnicore-read-schema
description: Read what's defined in an OmniCore database with occtl - perspectives (entity types), fields and their types, option sets, relationships, views, forms, dashboards and workflows - and explain them. Covers the occtl read commands, their table, YAML and JSON output (definitions exactly as the server's API sends them), and finding what depends on what with the solution catalog. Use when someone asks what perspectives, fields, picklists, relationships, views, forms, dashboards or workflows exist, what one contains or is built from, which perspective something belongs to, whether anything is broken, or needs the system names before writing a query, plugin or web part.
---

# Reading an OmniCore schema and its designs with occtl

OmniCore stores **entities**: flat JSON documents. Their shape is defined by the schema, and how people see and use
them by designs:

| Object | What it is |
|---|---|
| **Field** | A named, typed value (`creditLimit`, Decimal). Fields are shared: one `firstName` serves every perspective that lists it. |
| **Option set** | A picklist: keys (stored) and labels (shown). An Options field names one. |
| **Perspective** | An entity type (also called an interface): which fields an entity has, and which are required. An entity can have several. |
| **Relationship** | A link between perspectives through a Reference field: `Company (One) → Contact.company (Many)`. |
| **View** | A sortable, searchable table of one perspective: columns, filter, order. |
| **Form** | A capture form for one perspective: a layout whose zones hold fields and web parts. |
| **Dashboard** | A page of web parts (charts, grids, cards) over data sources, with connections between them. |
| **Workflow** | A trigger (an entity change, a schedule, or manual) and a graph of nodes joined by edges. |

Everything is named by a **system name** (`opportunityStage`), with a separate display name (`Opportunity stage`).
Queries, plugins, web parts and the API always use the system name.

**This skill only reads.** Don't run `set`, `delete`, `remove`, `import` or `export` commands from it: they change a
shared server. Schema and design changes belong to Rocket or to the person.

## Before you start

```powershell
occtl config current-context     # which server
occtl whoami                     # who, roles, and which perspectives they can read
occtl form --help                # if this doesn't list "get", occtl is too old: see below
```

If occtl says `Not signed in to any server`, ask the user to run `occtl login <server-url>`. Don't sign in for them.
What occtl shows is limited by the user's roles. Workflows and the solution catalog need a **System Admin**.

**An older occtl** has no `form`, `dashboard` or `workflow` commands. Ask the user to update it
(`dotnet tool update --global OmniCore.Cli`). Until then, the solution catalog lists forms and dashboards by name, and
the omnicore MCP server's `get_definition` reads one, if it's connected. Don't use `occtl solution export` to read
them: every export is kept on the server for good.

## Output formats

Every command takes `-o table|yaml|json`.

- `list` commands print a summary table by default.
- `schema … get` prints YAML. `view get` prints a summary. `form`, `dashboard` and `workflow` `get` print indented
  JSON.
- **Use `-o json` whenever you'll process the result.** For views, forms, dashboards and workflows it's the Database
  API's JSON **exactly as the server sent it**: the same properties in the same order, only reindented.
- `--raw` prints that JSON byte for byte, and `--out <file>` writes it to a file instead (both on `view`, `form`,
  `dashboard` and `workflow` `list` and `get`).
- A name that doesn't exist, or that the user can't see, is `error: 404: …` with exit code 1.

## Commands

| To read | Run | Shows |
|---|---|---|
| The whole schema at once | `occtl schema get -o json` | `{ fields, interfaces, relationships, optionSets }`. Perspectives are under `interfaces`. |
| Perspectives | `occtl schema perspective list` | Name, display name, fields (`!` marks required), id. |
| One perspective | `occtl schema perspective get <name or id>` | Fields with `required`, description, id, and `groups`. |
| Fields | `occtl schema field list` | Name, display name, type (`Options (setName)` for picklists), description. |
| Option sets | `occtl schema optionset list` | Name, display name, number of options, fields that use it. |
| One option set | `occtl schema optionset get <name>` | Each option's `key` (stored) and `value` (label), and the fields that use it. |
| Relationships | `occtl schema relationship list` | Kind, `From` side, `To` side as `Perspective.field (Many)`, display name. |
| Views | `occtl view list [--perspective <name>]` | Name, display name, perspective, columns, order, **problems**. |
| One view | `occtl view get <name>` | Description, perspective, filter, order, page size, last change, each column's heading and type. |
| A view's rows | `occtl view show <name> [--take n] [--search …] [--where …] [--order …] [--skip n]` | The rows as the portal shows them, with a count and the next `--skip`. |
| Forms | `occtl form list [--perspective <name>]` | Name, display name, perspective, layout, number of components, last change. |
| One form | `occtl form get <name>` | Its definition: layout and each zone's fields and web parts. |
| Dashboards | `occtl dashboard list` | Name, display name, layout, parts, data sources, **problems**, last change. |
| One dashboard | `occtl dashboard get <name>` | Its definition: data sources, parts by zone, connections. |
| Workflows | `occtl workflow list` | Name, display name, enabled, trigger, nodes, **problems**, last run. System Admin. |
| One workflow | `occtl workflow get <name>` | Its definition: trigger, inputs, nodes, edges. System Admin. |
| What depends on what | `occtl solution catalog -o json` | Every object as `{ kind, key, title, detail, requires }`. System Admin. |

What the JSON of each kind contains: [references/definitions.md](references/definitions.md).

## Answering common questions

| Question | How |
|---|---|
| *What kinds of thing are in here?* | `occtl schema perspective list`. |
| *What's on a Customer?* | `occtl schema perspective get Customer`, then `occtl schema field list` for the types. |
| *What are the allowed stages?* | `occtl schema optionset get opportunityStage`. Queries and data use the **key** (`closed-won`), not the label. |
| *How are companies and contacts linked?* | `occtl schema relationship list`. The Many side names the Reference field that holds the link (`Contact.company`). |
| *What screens are there for Staff?* | `occtl view list --perspective Staff` and `occtl form list --perspective Staff`. |
| *What's on the CRM overview dashboard?* | `occtl dashboard get crm-overview -o json`: its data sources, its parts and what each shows, its connections. |
| *What happens when a Staff member is added?* | `occtl workflow list`, then `occtl workflow get <name>` for each one with an `entity Staff (added…)` trigger. Plugins can react too: `occtl plugin list`. |
| *Is anything broken?* | The `PROBLEMS` columns of `view list`, `dashboard list` and `workflow list`, and `problems` in each definition's JSON. A design that names a removed field or view has problems. |
| *What uses this field or view?* | `occtl solution catalog -o json`, and look for `fields:<name>` or `views:<name>` in other objects' `requires`. |
| *Which perspectives does a field appear on?* | `occtl schema get -o json`, then check each interface's `fields`. |

To filter in PowerShell, read the JSON:

```powershell
occtl form list -o json | ConvertFrom-Json | Where-Object perspective -eq Customer
```

## Explaining what you find

- Lead with display names, then give the system name in code: *Opportunity stage (`opportunityStage`)*.
- Say which fields are required, and which are shared with other perspectives.
- For picklists, show key and label: the key is what's stored and queried.
- For a form, walk its layout zone by zone.
- For a dashboard, list its data sources (what each reads), then the parts and which data source each shows, then the
  connections.
- For a workflow, say what starts it, then follow the edges from the start, with their conditions.
- Report the problems the server lists as they are. Don't guess at causes the output doesn't show.
