# Form components and view types

A web part's manifest entry says where it goes with `kind`:

| `kind` | Goes on | Its context |
|---|---|---|
| `dashboard` (the default) | A dashboard tile | Data sources and connections ([context.md](context.md)). |
| `form` | A form, among its fields, placed in the form designer | The entity the form is editing, `setValue`, and `entities` for other entities. |
| `view` | A view, chosen as its **Type** instead of the built-in grid | The view's fields and entities, `page` and `open`. |

Form components and view types have **no data sources and no connections**: no `provides` or `consumes`, which
validation and the server refuse. Only a view type has `rows`. Each place takes only its own kind: a dashboard refuses
a form component, and the form designer lists a dashboard part on a form as a problem.

Every kind gets `instanceId`, `mode` (`edit` in a designer), `config`, `theme`, `locale`, `user`, `proxy`,
`navigate`, `notify` and `log`, as a dashboard part does. The rules in SKILL.md apply unchanged: no bare imports, no
inline styles, escape data, never `customElements.define`.

## Form components

```json
{ "id": "contoso.sprint-board", "kind": "form", "name": "Sprint board", "module": "sprint-board.js",
  "export": "SprintBoard", "element": "contoso-sprint-board", "configSchema": "sprint-board.config.schema.json" }
```

| Context member | |
|---|---|
| `entity` | `{ id, perspective, fields, values }`. `id` is `null` until a new entity is saved. `fields` are the perspective's (`{ name, label, type, fieldType?, required, optionSet? }`). `values` hold the form's values now, **unsaved changes included**. |
| `readOnly` | True when the form or the user's permissions don't allow changes. `setValue` then does nothing. |
| `setValue(field, value)` | Changes a field of the form's entity, as typing in its box would. The user still saves. Throws for a field the perspective doesn't have. |
| `entities` | Other entities, as the signed-in user: `query` and `update` (below). |

The host calls `entityChanged(entity)` on the element whenever the entity changes: a field typed in, a `setValue`, or
the entity saved (when a new entity is saved, `id` changes from `null`). Without that method the host re-creates the
element. It calls `configChanged(config)` when the settings change in the designer.

`entityChanged` fires on every keystroke in any field. If the part reads other entities, read them again only when
what they depend on changes (usually `entity.id`), not on every call.

In a settings schema, `"x-omnicore-widget": "field"` gives a picker of the form's perspective fields.

### Other entities: `context.entities`

A form component can read and change entities other than the form's own: a sprint's stories, a company's open
opportunities. The host runs the calls with the signed-in user's permissions (the portal and maker send them to the
database through `/proxy/db` with the user's session), so the part never holds a token and sees only what the user may.

| | |
|---|---|
| `query({ perspective, where?, order?, select?, skip?, take? })` | The query language of `GET /api/entities` (the omnicore-query skill covers it): `perspective` is `$impl`, `where` is `$where`, `order` is `$order`, `select` is `$select`. `take` is 1 to 1,000, default 100. Resolves with `{ entities, skip, take, hasMore }`; each entity has `_id`, `_version` and its fields. |
| `update(id, values, version?)` | Saves a merge patch to another entity **straight away** (`null` clears a field). Pass the `_version` you read: if someone saved the entity since, the change is refused (status 412) instead of overwriting theirs. Resolves with the entity as saved, with its new `_version`. |

Both reject with an `Error` whose message is the database's, and whose `status` is the HTTP status (400 bad query,
403 not allowed, 404 no such entity, 412 stale version). `update` also rejects:

- in the designer (`mode` is `edit`): entities are only read there;
- for the form's own entity: change that with `setValue`, so the user decides whether to save;
- for system fields (names starting with `_`).

```js
// The sprint's stories, then their tasks. Quote values, doubling quotes inside them.
const quote = (v) => `'${String(v).replace(/'/g, "''")}'`;
const { entities: stories } = await this.context.entities.query({
  perspective: "UserStory", where: `sprint = ${quote(this.context.entity.id)}`, order: "storyTitle", take: 1000,
});
const where = stories.map((s) => `userStory = ${quote(s._id)}`).join(" | ");
const { entities: tasks } = await this.context.entities.query({ perspective: "Task", where, take: 1000 });

// Move a task: show it at once, save, and put it back if the save is refused.
task.taskStatus = "done";
this.render();
try {
  Object.assign(task, await this.context.entities.update(task._id, { taskStatus: "done" }, task._version));
} catch (error) {
  task.taskStatus = before;
  this.context.notify(`Not moved: ${error.message}`, "error");
}
this.render();
```

- Page with `skip` while `hasMore` is true. Build long `|` filters in chunks (40 or so ids per query) to keep URLs
  short.
- Disable moving or editing when `context.readOnly` is true or `context.mode` is `edit`.
- A new entity (`entity.id === null`) has nothing related yet: say "Save the … first" instead of querying.
- Drop the answers of a load the part has since replaced (a counter checked after each `await`), so a slow answer
  doesn't overwrite a newer one.

`context.entities` is new in the SDK. Check that the project's SDK has it (`EntitiesClient` in
`node_modules/@eon.software/omnicore-webpart-sdk/dist/types.d.ts`) and that the server's portal was built with it;
otherwise `context.entities` is `undefined`. Until an npm release has it, point the project at a local OmniCore
checkout's SDK: `npm install --save-dev "@eon.software/omnicore-webpart-sdk@file:<path>/OmniCore/webparts/sdk"`, after
`npm run build` in that folder.

### Placing it

In the maker site's form designer, the installed form components are listed beside the fields. Drop one onto the
form and fill in its settings form. occtl only reads forms (`occtl form list`, `occtl form get <name>`), so placing a
component is done in the designer.

## View types

```json
{ "id": "contoso.card-view", "kind": "view", "rows": "paged", "name": "Cards", "module": "cards.js",
  "export": "Cards", "element": "contoso-cards" }
```

| Context member | |
|---|---|
| `view` | `{ name, displayName, perspective }`. |
| `fields` | The view's selected fields, in order: `{ field, heading, type, references?, optionSet?, sortable?, filterable? }`. |
| `data` | `{ entities, total, skip, take, order, where, loading }`. Each entity has `_id`, `_version`, the fields, and `_display` with the text for reference and Options fields. |
| `page({ skip, take, order, where })` | Asks for another page, sort or extra filter (ANDed with the view's own). The answer arrives through `entitiesChanged`. |
| `open(id)` | Opens an entity in the portal's editor, as clicking a grid row does. |

`rows` in the manifest says how entities come: `paged` (the default: the view's page size at a time) or `all` (every
entity at once, up to 10,000, for a map or a chart; `skip` and `take` are then ignored). The host calls
`entitiesChanged(data)` when new entities arrive. In the maker's view editor, **Type** offers the built-in grid and the
installed view types, each set up with its `configSchema`. If the type is later removed, the view falls back to the
grid with a warning.

## Testing

From `@eon.software/omnicore-webpart-sdk/testing`:

| | |
|---|---|
| `testFormComponent(Class, entry, { values, fields, id, perspective, readOnly, mode, config, entities })` | Mounts a form component on a pretend form. `entities` is a list of other entities, each with `_id` and `_interfaces` (its perspectives), or a store from `memoryEntities`. |
| `t.entity`, `t.changes` | The entity now, and every `setValue` the part made. |
| `t.setValue(field, value)`, `t.setReadOnly(flag)` | Change the entity or read-only state from outside, calling `entityChanged`. |
| `t.entities.entities`, `t.entities.calls` | The other entities as the part's updates left them, and every `query` and `update`. Change an entity's `_version` there to test a refused save. |
| `memoryEntities(list)` | The in-memory store: `$impl` (`,` all of, `\|` any of), `$where` (comparisons, `&`, `\|`, brackets), `$order`, `$select`, paging, and `_version` checks (412). Replace its `queryEntities` to test an error. |
| `testViewComponent(Class, entry, { entities, fields, view, rows, take, config })` | Mounts a view type. `t.data`, `t.pageRequests`, `t.opened`, `t.setEntities(list)`. |

`t.navigations`, `t.notifications`, `t.settle()` and `t.dispose()` work as for `testWebPart`. Call `await t.settle()`
after a click that starts a query or save.

## In the harness

`harness.json` takes `forms` and `views` besides the dashboard, plus `entities` for form components:

```json
{
  "entities": [
    { "_id": "us-2", "_interfaces": ["UserStory"], "storyTitle": "Reset password", "sprint": "sp-2" },
    { "_id": "t-3", "_interfaces": ["Task"], "taskTitle": "Token expiry", "taskStatus": "inProgress", "userStory": "us-2" }
  ],
  "forms": [
    { "instanceId": "board", "type": "contoso.sprint-board", "config": {},
      "entity": { "id": "sp-2", "perspective": "Sprint", "values": { "sprintName": "Sprint 2" } } }
  ],
  "views": [
    { "instanceId": "cards", "type": "contoso.card-view", "config": {}, "take": 25,
      "entities": [ { "name": "Ada" }, { "name": "Grace" } ] }
  ]
}
```

They're mounted below the dashboard, and the **Bus** panel logs `setValue`, `query`, `update`, `page` and `open`.
Updates to `entities` last until the page is reloaded. Read the test data from `harness.json` in the tests too, so
both show the same thing.
