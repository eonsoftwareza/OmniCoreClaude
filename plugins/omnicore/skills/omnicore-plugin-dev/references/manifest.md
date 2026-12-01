# plugin.json, adding schema, versions and refused uploads

## The manifest

The `.opl` holds a `plugin.json`. Without one in the project, the build makes it from MSBuild properties:

| Property | Default |
|---|---|
| `OmniCorePluginId` | The assembly name. Uploading the same id again **replaces** the plugin. |
| `OmniCorePluginName` | The id |
| `OmniCorePluginVersion` | `$(Version)`, else `1.0.0` |
| `OmniCorePluginDescription` | `$(Description)` |
| `OmniCorePluginPackage` | `false` skips building the `.opl` (use it in test projects) |
| `OmniCorePluginManifest` | `plugin.json` next to the `.csproj` |

A built manifest looks like:

```json
{ "id": "Contoso.Onboarding", "name": "Onboarding", "version": "1.0.0", "description": "Gives new staff a department" }
```

## Adding schema

Write `plugin.json` by hand, next to the `.csproj`, when the plugin needs fields, perspectives or relationships that
may not exist. Keep its `id` equal to `OmniCorePluginId`, which names the `.opl`.

```json
{
  "id": "Acme.Suppliers",
  "name": "Supplier sync",
  "version": "2.1.0",
  "assemblies": ["Acme.Suppliers.dll"],
  "schema": {
    "fields": [
      { "systemName": "vatNumber", "displayName": "VAT Number", "type": "Text" },
      { "systemName": "buyer", "displayName": "Buyer", "type": "Reference" }
    ],
    "perspectives": [
      { "name": "Supplier", "displayName": "Supplier", "fields": [ { "field": "vatNumber", "required": true }, { "field": "buyer" } ] },
      { "name": "Contact", "fields": [ { "field": "vatNumber" } ] }
    ],
    "relationships": [
      { "name": "SupplierBuyer", "displayName": "Buyer",
        "from": { "perspective": "Supplier", "multiplicity": "Many", "field": "buyer" },
        "to": { "perspective": "Staff", "multiplicity": "One" } }
    ]
  }
}
```

- **Fields** are created if missing; an existing field must have the same type.
- **Perspectives** are created if missing; an existing one (here `Contact`) **gains** the fields it lacks.
- **Relationships** are created if missing; existing data must satisfy them, and an existing one must be identical.
- Installing is all or nothing. Removing the plugin **leaves** its schema.
- With a hand-written `plugin.json`, its `version` is the version. Keep it in step with `<Version>`.

Check the live schema first (`describe_schema`) so the manifest matches what's there: reuse existing fields rather
than adding near-duplicates, and remember a field's type can't change once it exists.

## Versions

- One version of each plugin per server. Uploading the same id replaces it; the new one starts with the next event.
- Raise the version for every upload, so `occtl plugin list` shows which one is running.
- `minimumOmniCoreVersion` refuses the upload on older servers.
- An `OmniCore.PlugIn` 1.x build loads on any 1.x server (the assembly version stays `1.0.0.0`).

## When an upload is refused

A **400** "Plugin cannot be installed", listing every problem. Nothing changes: no files, no schema.

| Problem | Fix |
|---|---|
| Not a zip, or no `plugin.json` | Upload the `.opl` the build made, not the DLL. |
| `id` or `version` missing, or the id has other characters | Letters, digits and `_`, separated by `.` or `-`. |
| A DLL or its types can't be loaded (a missing dependency) | Upload the built `.opl`: it includes NuGet dependencies. |
| A plugin class has no usable public constructor, or the constructor throws | Add one, and keep constructor work small. |
| `assemblies` lists a DLL that isn't in the package, or there are no DLLs | Fix `assemblies`, or leave it out. |
| `minimumOmniCoreVersion` is newer than the server | Upgrade the server, or lower the minimum. |
| Schema conflict: a field with another type, or a relationship that differs or the data breaks | Match the server's schema, or change the server first. |
| A workflow node id is taken, or a node signature can't be used | See workflow-nodes.md. |
| Larger than 64 MB | Leave out what the plugin doesn't need. |
| 403 Forbidden | Only System Admins can upload, list, change or remove plugins, or download the SDK. |

**Warnings**, not refusals (installed, but part of it won't run): a class with triggers that doesn't implement
`IPlugin`; an `IPlugin` with no trigger; a package with no plugin classes or workflow nodes; a trigger naming a
perspective that doesn't exist yet. They appear in the upload's answer, `occtl plugin get` and OmniCore Admin.

## When it doesn't fire

| Check | |
|---|---|
| `occtl plugin get <id>` | Is it enabled? Any warnings? Events run and failed, recent errors. |
| The trigger's perspective | System name, not display name. Does the changed entity have that perspective? |
| The changed field | `FireOnUpdate` only counts fields **that perspective** lists. `FireOnFieldUpdate` only the named fields. |
| `e.Depth` | A chain stops at five levels. |
| The server log | Exceptions, retries, and your `Log` lines, as `[plugin <id>]`. |
