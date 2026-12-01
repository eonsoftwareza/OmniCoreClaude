---
name: omnicore-webpart-dev
description: Build a custom OmniCore web part (a dashboard building block) from scratch - make the project with `occtl webpart new`, write the part as a custom element against the web part SDK (@eon.software/omnicore-webpart-sdk), describe its settings with a JSON Schema, declare its connections, run it in the harness, test it with vitest, then validate, pack it as an .owp and install it. Use when someone wants a new kind of chart, tile, list or widget on an OmniCore dashboard, asks to bootstrap, scaffold or start a web part project, or has a web part that won't validate, pack, upload or render.
---

# Building an OmniCore web part

A **web part** is a custom element that a dashboard places in a zone. A **package** is a folder with a manifest,
`webparts.json`, and the files it names. Packed, it's an `.owp` (a zip) that a System Admin installs. Its parts then
appear in the dashboard designer's palette. OmniCore's own charts are built the same way.

The path, in order: **make → write → describe settings → harness → test → validate and pack → install → place**.

## 1. Make the project

Use occtl. It needs no server and no sign-in:

```powershell
occtl webpart new .\sales-charts --publisher contoso --part kpi-tile --name "KPI tile"
cd sales-charts
npm install
```

| Option | |
|---|---|
| `--publisher` | **Required.** Lower-case letters and digits. Every web part id starts with `<publisher>.` and every element with `<publisher>-`. Choose it once. |
| `--id` | The package id. Default `<publisher>.<folder name>`. The server keys the package by it, so keep it stable. |
| `--part`, `--name` | The first part's short name (its file names, id and element come from it) and display name. |
| `--visual-studio` | Also writes a `.csproj` whose build zips `package\` into `bin\<config>\net10.0\<id>-<version>.owp`, without npm. Use it when the part sits in a .NET solution. |
| `--sdk-version` | npm range for the SDK. Default `0.x`, the newest preview. |
| `--force` | Write into a folder that isn't empty. |

What it makes:

| Path | |
|---|---|
| `package/webparts.json` | The manifest. `$schema` points into `node_modules`, so the editor checks it after `npm install`. |
| `package/<part>.js`, `.css` | A working part: lists one column of a data source and provides the clicked row as `selectedRow`. Plain JavaScript with **no imports**. |
| `package/<part>.config.schema.json` | Its settings form, with data source and column pickers. |
| `package/harness.json` | A mock dashboard for the harness. Not packed. |
| `test/<part>.test.js`, `vitest.config.js` | Three tests through the SDK's test host. |
| `package.json` | Scripts: `validate`, `harness`, `test`, `pack`. |

**The package is the `package/` folder.** Every SDK command takes it as the folder: `npm run …` already does.

Run `npm test` and `npm run validate` straight away: both pass on a fresh project, so any failure later is from your
change.

To add a second part to the package, add its `.js`, `.css` and `.config.schema.json` to `package/` and a second entry
to `webParts` in the manifest. occtl makes one part per project.

## 2. Write the part

The module exports a class per part. The host defines the element under the manifest's `element`, sets `context` once,
then adds it to the page. **Never call `customElements.define`.**

Hard rules. Each one breaks the part in the portal while it still works in the harness or tests:

- **No bare imports in what you pack.** The portal loads the module as it is from
  `/webparts/<id>/<version>/<module>`. `import … from "@eon.software/omnicore-webpart-sdk"` works in tests and the
  harness but fails in the browser. Either write plain JavaScript, as the scaffold does, or bundle (esbuild, Rollup,
  Vite library mode) into a folder with only relative imports, and pack that folder.
- **No inline styles.** The Content Security Policy refuses `<style>` and `style="…"`. Link the package's stylesheet in
  the shadow root (`new URL("./kpi-tile.css", import.meta.url).href`), or use `element.style.setProperty` for custom
  properties.
- **Stay in your shadow root.** Don't read or change the page DOM, globals or storage.
- **Escape data** before it goes into HTML. The scaffold has `escapeText`; the SDK's `OmniWebPart` users have `escapeHtml`.
- **Use theme tokens** (`var(--omni-accent)`, `var(--omni-text)`) instead of fixed colours.
- **No secrets in config.** Anyone who can open the dashboard can read it. Call external APIs through a proxy route
  (see [references/context.md](references/context.md#calling-an-external-api)).

The scaffold's part shows the lifecycle to keep: subscribe to data in `connectedCallback`, unsubscribe in
`disconnectedCallback`, re-subscribe in `configChanged`, re-render on new data. The host may also call
`resized({ width, height })` and `static migrateConfig(config, fromVersion)`.

What the context offers (data sources, `provide`, `consume`, `emit`, `navigate`, `notify`, `proxy`…) is in
[references/context.md](references/context.md).

## 3. Settings, connections and the manifest

- The part's settings form comes from its `configSchema` (JSON Schema). `"x-omnicore-widget": "datasource"` gives a
  data source picker; `"column"` with `"x-omnicore-dependsOn": "datasource"` gives a column picker.
- Connections are declared in the manifest as `provides` and `consumes` endpoints of kind `table`, `row`, `field` or
  `event`. Parts never refer to each other: the dashboard connects them.
- Ids: web part ids start with `<publisher>.`, element names with `<publisher>-`, and both must be unique.

Full manifest, schema hints and endpoint shapes: [references/manifest.md](references/manifest.md).

## 4. Run it in the harness

```powershell
npm run harness           # http://localhost:5175
```

It lays out `package/harness.json`: static data sources, instances with their config, and connections. It shows view
and edit modes, and a **Bus** panel with every provided value and event. Files are served uncached: edit and reload.
Update `harness.json` whenever you add a setting or an endpoint, so the harness exercises it. Add `--port <n>` to
`omnicore-webparts serve` if 5175 is taken.

## 5. Test it

`npm test` runs vitest under happy-dom with the SDK's test host:

```js
import { staticDataSource, testWebPart } from "@eon.software/omnicore-webpart-sdk/testing";

const t = await testWebPart(KpiTile, part, { config, datasources: [people()] });
expect(t.element.shadowRoot.querySelector("button").textContent).toBe("Ada");
t.element.shadowRoot.querySelectorAll("button")[1].click();
expect(t.provided("selectedRow")?.values).toEqual({ name: "Grace", city: "New York" });
t.dispose();
```

`feed` drives consumer endpoints. `provided` and `events` read what the part shared. `setConfig` and `setParameter`
act as the designer would. A `proxy` option answers proxied calls and `proxyCalls` records them. Add a test for every
setting, endpoint and empty or error state you add.

## 6. Validate and pack

```powershell
npm run validate          # the manifest, its rules, and the files it names
npm run pack              # validates, then writes package\<id>-<version>.owp
```

`pack` leaves out `node_modules`, `src`, `test`, `bin`, `obj`, `package.json`, lock files, `harness.json`, dotfiles,
`.ts`, `.map`, `.md`, `*.test.js` and earlier `.owp` files. Check what went in by listing the zip. With
`--visual-studio`, `dotnet build` makes the same `.owp` under `bin\`.

**Raise `version` in `webparts.json`** whenever behaviour or settings change. Re-uploading the same version replaces
its files on the server, and dashboards keep whichever version they were placed with.

## 7. Install it

Installing changes a shared server, and needs a **System Admin**. Before running it, check which server occtl points
at (`occtl config get-contexts`, `occtl whoami`) and **confirm with the user**, especially if it isn't a development
server.

```powershell
occtl webpart install .\package\contoso.sales-charts-1.0.0.owp
occtl webpart list
occtl webpart remove contoso.sales-charts 1.0.0    # dashboards using it then show "… is not installed"
```

The maker site (**Dashboards → Upload web part package…**) and `POST /api/dashboards/webparts` do the same. A refused
upload is a 400 that lists every problem: see [references/troubleshooting.md](references/troubleshooting.md).

## 8. Put it on a dashboard

In the maker site's dashboard designer the parts are in the **Web parts** palette under the package's name: drop one
in, fill in its settings form, connect its endpoints, and save. Through the API (or the omnicore MCP server's
`save_definition`), a dashboard part names its type and version:

```json
{ "id": "kpi", "webPart": "contoso.kpi-tile", "version": "1.0.0",
  "config": { "title": "Customers", "datasource": "customers", "column": "name" } }
```

Read an existing dashboard with the omnicore MCP server's `list_definitions` and `get_definition` to see its data
sources and connections before adding a part to it. A solution (`.ocs`) carries custom web part packages to other
servers: the omnicore-solutions skill covers that.

## Working with the user

- Ask for, or propose, the **publisher** and the **package id** before making the project. They're hard to change once
  dashboards use the package.
- Start from the scaffold and change it. Don't hand-write a package from nothing unless asked.
- Use the omnicore MCP tools (`describe_schema`, `list_dashboards`, `run_dashboard_data`) to see the real data a part
  will get, and put rows of the same shape in `harness.json` and the tests.
- Finish with `npm test`, `npm run validate` and `npm run pack` all passing, and say where the `.owp` is.
