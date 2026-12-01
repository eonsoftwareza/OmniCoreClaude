# The web part context, data sources and the SDK

## The context

The host sets `element.context` once, before adding the element to the page.

| Member | |
|---|---|
| `instanceId`, `mode` | This instance's id. `mode` is `edit` in the designer, else view. |
| `config` | This instance's saved settings. |
| `data(name)` | A data source on the dashboard (below). |
| `provide(endpoint, value)` | Share a table, row or field through a provider endpoint. `null` clears it. |
| `emit(endpoint, payload)` | Raise an event. |
| `consume(endpoint, handler)` | Receive values for a consumer endpoint. |
| `isConnected(endpoint)` | Whether anything is connected to it. Use it to hide click affordances nobody listens to. |
| `theme`, `locale`, `user` | Theme tokens, the user's locale, and who is signed in. **Parts never get the user's token.** |
| `navigate`, `notify`, `log` | Open an entity, view or URL; show a message; write to the log. |
| `proxy(name)` | An external API through the portal: `fetch(path, init)` and `url(path)`. |

Host callbacks a part may implement: `configChanged(config)`, `resized({ width, height })`, and
`static migrateConfig(config, fromVersion)`.

## Data sources

```js
const sales = this.context.data(this.config.datasource);
sales.columns;                                                        // known without running it
const page = await sales.query({ order: "-total", take: 10 });
const stop = sales.subscribe((table) => this.draw(table), { take: 10 }); // re-runs when parameters change
```

- A table is `{ columns: [{ name, type, label? }], rows: [{ <column>: value, _id? }], total? }`.
- Queries run with the **viewer's** permissions. Parts that read the same data source with the same options share one
  query.
- Unsubscribe in `disconnectedCallback`, and re-subscribe in `configChanged`.

## Calling an external API

A part never holds an API key. A System Admin sets up a **proxy route** (OmniCore Admin → **Proxy**) with the API's
address and key; the part calls it on the portal's own origin, so there's no CORS.

1. Declare it on the part: `"proxies": ["billing"]`.
2. Call it:

   ```js
   const response = await this.context.proxy("billing").fetch("invoices/42");
   if (response.ok) this.show(await response.json());
   ```

   `url("invoices/42")` gives `/proxy/billing/invoices/42`. A name the manifest doesn't list throws.
3. Handle **401** (not signed in), **403** (role), **404** (path not allowed or no such route), **405** (method),
   **502**/**504** (API unreachable or slow, or the route's header transformer failed).

In the harness:

```powershell
$env:BILLING_KEY = "<sandbox key>"
npx omnicore-webparts serve package --proxy billing=https://billing-sandbox.example.com/api/v2 --header billing:x-api-key=env:BILLING_KEY
```

A route that needs signed or computed headers uses a **header transformer**, written as a plugin (see the
omnicore-plugin-dev skill).

## Using the SDK in the module

The scaffold's part is plain JavaScript. To use the SDK's `OmniWebPart` base class (an open shadow root as `this.root`,
subscriptions removed on disconnect via `this.track(...)`, re-render on config change) you must **bundle**:

```ts
import { OmniWebPart, escapeHtml, type Table } from "@eon.software/omnicore-webpart-sdk";

interface Config { datasource: string; title?: string }

export class CountryList extends OmniWebPart<Config> {
  #table: Table | null = null;
  protected override connected() {
    this.track(this.context.data(this.config.datasource!).subscribe((table) => { this.#table = table; this.render(); }));
  }
  protected render() {
    const rows = this.#table?.rows ?? [];
    this.root.innerHTML = `<h3>${escapeHtml(this.config.title ?? "Countries")}</h3>
      <ul>${rows.map((r) => `<li>${escapeHtml(r.country)}</li>`).join("")}</ul>`;
  }
}
```

Put the source in `src/`, bundle it into `package/` (esbuild: `esbuild src/countries.ts --bundle --format=esm
--outfile=package/countries.js`), and point `module` at the bundled file. `pack` leaves out `src/` and `.ts` files.

## The test host

From `@eon.software/omnicore-webpart-sdk/testing`:

| | |
|---|---|
| `testWebPart(Class, manifestEntry, { config, datasources, proxy })` | Mounts the part. Returns a handle. |
| `staticDataSource({ name, columns, rows })` | A data source with fixed rows. |
| `t.element` | The element. Query `t.element.shadowRoot`. |
| `t.provided(endpoint)`, `t.events` | What the part has provided and emitted. |
| `t.feed(endpoint, value)` | Drive a consumer endpoint. |
| `t.setConfig(config)`, `t.setParameter(name, value)` | Change settings or a data source parameter. |
| `t.proxyCalls` | Calls made through `proxy(...)`. |
| `t.dispose()` | Unmount. |
| `testConfigElement(...)` | Test a custom set-up element. |

Read the manifest entry from `package/webparts.json` in the test, as the scaffold does, so the test checks the real
endpoints.
