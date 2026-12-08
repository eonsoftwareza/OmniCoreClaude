# When a web part won't build, upload or render

## Upload refused (400)

The server lists every problem in `errors`, and installs nothing.

| Problem | Fix |
|---|---|
| Not an `.owp`, or no `webparts.json` at its root | Pack with `omnicore-webparts pack package`. Zipping the project folder puts the manifest one level down. |
| `id`, `version` (`major.minor.patch`) or `publisher` missing or malformed | Fix `webparts.json`. |
| An id or element doesn't start with the publisher, isn't a valid custom element name, or is used twice | Rename: `contoso.kpi-tile` / `contoso-kpi-tile`. |
| A `module`, `configSchema` or `icon` isn't in the package | Pack the file, or fix the path (relative to the manifest, with `/`). |
| The id is one of OmniCore's own packages | Use your own id. |
| A web part id is already provided by another package | Ids are unique across packages: rename, or remove the other package. |
| Over 32 MB, or more than 500 files | Leave out what the browser doesn't need. Pack the build output, not the project. |
| 403 Forbidden | Installing needs a System Admin. `occtl whoami` shows the roles. |

## Works in the harness, broken in the portal

| Symptom | Cause |
|---|---|
| The part never appears; the browser console has `Failed to resolve module specifier` | A bare import (`@eon.software/...`, any npm package) in the packed module. Bundle, or write it without imports. |
| No styles | Inline `<style>` or `style="…"`, refused by the Content Security Policy. Link the package's `.css`. |
| `customElements.define` error, or the element is defined twice | The module defines its own element. Remove the call: the host defines it. |
| An old version still shows | Dashboards keep the version they were placed with. Edit the dashboard to move it to the new version, and raise `version` for every change. |
| "… is not installed" on a dashboard | That version was removed, or never installed on this server. `occtl webpart list`. |
| Data missing for some users | Data sources run with each viewer's permissions. |
| "… is a form web part, so it goes on a form, not a dashboard" | The part's `kind` is `form` (or `view`). Place it in the form designer (or as a view's Type), or make it a dashboard part. |
| `context.entities` is undefined | The portal or maker was built with an SDK that predates it. Rebuild them with an SDK that has `EntitiesClient`. |
| `entities.update` rejects "aren't changed in the designer" | Expected in the form designer (`mode` is `edit`). Disable moves there. |
| `entities.update` rejects "use setValue" | It was called with the form's own entity id. Change the form's entity with `setValue`, so the user saves it. |
| `entities.update` rejects with 412 | Someone saved the entity after the part read it. Put the change back, tell the user, and read the entity again. |
| `entities.query` rejects with 400 | A bad `where`: check field system names, and quote values with `'…'`, doubling any `'` inside. |
| A form component reads its data on every keystroke | `entityChanged` fires on each change. Reload only when `entity.id` (or another field the query uses) changes. |

## Local problems

| Problem | Fix |
|---|---|
| `omnicore-webparts` not found | Run `npm install` in the project folder, and use `npm run …` or `npx omnicore-webparts …`. |
| `npm run harness` fails: port in use | `npx omnicore-webparts serve package --port 5176`. |
| The editor doesn't check `webparts.json` | Its `$schema` points into `node_modules`: run `npm install`. |
| `occtl webpart new` refuses the folder | It must be new or empty, unless `--force`. |
| A connection throws when providing | The endpoint isn't declared in `provides`, or the value isn't the kind's shape (see references/manifest.md). |
| Settings changes don't apply | Implement `configChanged`: unsubscribe, re-subscribe, render. |
| The harness throws "Cannot access 'components' before initialization" | An SDK build before that harness fix: form components and view types never show. Update the SDK. |
