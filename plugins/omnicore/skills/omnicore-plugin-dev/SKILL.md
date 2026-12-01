---
name: omnicore-plugin-dev
description: Build a custom OmniCore plugin in C# from scratch - make the project with `occtl plugin new`, a .NET 10 solution on the OmniCore.PlugIn package with handlers that fire when entities change (FireOnAdd, FireOnUpdate, FireOnFieldUpdate, FireOnDeleted), background processes, proxy header transformers, or workflow nodes (OmniCore.Workflows) - plus unit tests with a fake IPluginContext, building the .opl, adding schema through plugin.json, and installing it with occtl. Use when someone wants server-side logic in OmniCore (react to a change, keep fields in sync, call another system, run on a schedule, add a workflow step), asks to bootstrap, scaffold or start a plugin project, or has a plugin that won't build, upload or fire.
---

# Building an OmniCore plugin

A **plugin** is a .NET class library that references **`OmniCore.PlugIn`**. Building it makes an **`.opl`** (a zip of
`plugin.json` and the plugin's DLLs) that a System Admin installs. The server loads it and runs its classes:

| You want | Write | Reference |
|---|---|---|
| React when entities change | A class implementing `IPlugin`, with trigger attributes | [references/api.md](references/api.md#triggers) |
| Something running all the time or on a schedule | `[BackgroundProcess]` on a `ScheduledProcess` or `BackgroundProcessBase` | [references/api.md](references/api.md#background-processes) |
| Sign or compute headers for a proxy route | `[HeaderTransformer("Name")]` on an `IHeaderTransformer` | [references/api.md](references/api.md#header-transformers) |
| A new step in the workflow designer | `[WorkflowNode]` methods, on `OmniCore.Workflows` | [references/workflow-nodes.md](references/workflow-nodes.md) |

One package can hold any mix of these.

The path, in order: **find the schema → make the project → write → test → build → install → check it runs**.

## 1. Find the schema it works on

Triggers and field names are **system names**, not display names. Before writing anything, read the schema: the
omnicore MCP server's `describe_schema` (or `occtl schema get`). Note each perspective's fields, their types, and the
option set keys (a picklist stores the key, such as `hr`, not the label `HR`). If the plugin needs fields or
perspectives that don't exist yet, it can add them on install: see
[references/manifest.md](references/manifest.md#adding-schema).

## 2. Make the project

Use occtl. It needs no server, and works offline (the template is built into occtl):

```powershell
occtl plugin new Contoso.Helpdesk
cd Contoso.Helpdesk
dotnet build
```

| Option | |
|---|---|
| `<name>` | The project, solution and assembly name, and by default the plugin id. |
| `--id` | The plugin id, if it differs. Letters, digits and `_`, separated by `.` or `-`. Uploading the same id again **replaces** the plugin, so choose it once. |
| `--output-dir` | Where to make it. Default `.\<name>`. Must be new or empty, unless `--force`. |
| `--sdk-version` | The `OmniCore.PlugIn` version. Default `1.*`, the newest 1.x. Any 1.x package loads on any 1.x server; pin one for repeatable builds. |
| `--source <folder or URL>` | Writes a `nuget.config` with this source and nuget.org. Use it with the folder `occtl plugin sdk --output-dir <folder>` saved the server's copy of the SDK into (System Admin): offline, or to build against the server's exact version. |
| `--workflow-nodes`, `--workflows-version` | Compile the workflow node examples, which need the `OmniCore.Workflows` package. |

What it makes:

| Path | |
|---|---|
| `<name>.slnx`, `README.md`, `.gitignore` | Open the `.slnx` in Visual Studio, or build from the folder. |
| `<name>/<name>.csproj` | net10.0, `OmniCore.PlugIn`, `<Version>`, `<OmniCorePluginId>`, and the switch `<OmniCoreWorkflowNodes>`. |
| `<name>/plugin.json` | The manifest, with a **schema**: `Ticket` and `TicketQueue` perspectives, their fields, and a relationship. Comments are allowed in it. |
| `<name>/Triggers/` | One example per trigger: `[FireOnAdd]`, `[FireOnUpdate]`, `[FireOnFieldUpdate]`, `[FireOnDeleted]`. |
| `<name>/Processes/` | A background process (`BackgroundProcessBase`) and a scheduled one (`ScheduledProcess`). |
| `<name>/HeaderTransformers/` | A header transformer for a proxy route. |
| `<name>/WorkflowNodes/` | Two workflow nodes, compiled only when `<OmniCoreWorkflowNodes>` is `true`. |

**Then make it the user's plugin before building anything to install:**

1. **Replace the example schema.** Installing adds whatever `plugin.json`'s `schema` holds, all or nothing, and
   removing the plugin **leaves it on the server**. Unchanged, the template adds `Ticket` and `TicketQueue` to the
   user's database. Point the triggers at the user's own perspectives (read them with `describe_schema` or
   `occtl schema get`) and delete `schema`, or change it to the fields and perspectives the plugin really needs.
2. **Keep only the examples you need.** Delete the other files: an unused background process still runs, and an
   unused header transformer still claims its name on the server.
3. **Rename** classes and namespaces to say what they do, and keep `plugin.json`'s `id` equal to `<OmniCorePluginId>`.

**Workflow nodes** come from the `OmniCore.Workflows` package on nuget.org, published with `OmniCore.PlugIn` at the
same version. `occtl plugin new <name> --workflow-nodes` compiles the template's two example nodes from the start; in
an existing project, set `<OmniCoreWorkflowNodes>true</OmniCoreWorkflowNodes>` in the `.csproj`. Node ids are
prefixed with the plugin id (`acme.finance.triage`): keep that prefix when renaming them. If you pin versions, pin
`<OmniCorePlugInVersion>` and `<OmniCoreWorkflowsVersion>` to the same one.

**An older occtl** has no `plugin new` (`occtl plugin --help` doesn't list it). Ask the user to update it with
`dotnet tool update --global OmniCore.Cli`. Until then, make a class library by hand:

```powershell
dotnet new classlib -f net10.0 -n Contoso.Onboarding -o Contoso.Onboarding
dotnet add Contoso.Onboarding package OmniCore.PlugIn
```

and set `<Version>`, `<OmniCorePluginName>` and `<OmniCorePluginDescription>` in its `.csproj`
(see [references/manifest.md](references/manifest.md#the-manifest)).

## 3. Write a handler

Start from the template's example for the trigger you need. A minimal one:

```csharp
using OmniCore.PlugIn;

namespace Contoso.Helpdesk;

[FireOnAdd("Staff")]
public sealed class AssignDepartment : IPlugin
{
    public async Task ExecuteAsync(PluginEvent e, IPluginContext context, CancellationToken cancellationToken)
    {
        if (e.NewValue("department") is null)
            await context.UpdateAsync(e.EntityId, new Dictionary<string, object?> { ["department"] = "hr" }, cancellationToken);
        context.Log($"{e.After["firstName"]} joined");
    }
}
```

Rules that matter:

- A plugin class is **public**, has a **public parameterless constructor** (or only `ILogger<T>`, `ILoggerFactory` or
  `IPluginContext` parameters), and has at least one trigger. **One instance handles every event**: keep no per-event
  state in fields.
- `Before` and `After` hold **only the named perspective's fields**, typed (`string`, `long`, `decimal`, `bool`,
  `DateTimeOffset`, `Guid`, `JsonNode`, `PluginFileValue`). A missing field is absent, not null.
- **Writes fire plugins again**, one level deeper (`e.Depth`), up to five levels. A handler that writes the fields it
  triggers on must check whether the value already matches, or it loops until the limit.
- Each event has **60 seconds**. Exceptions and timeouts are retried twice, then logged and shown as recent errors. The
  change that fired the plugin is saved whatever happens: a plugin can't veto a change.
- Writes are checked like any other: schema, required fields, relationships. A failed check throws.
- Pass the `CancellationToken` to every call.

All members of `PluginEvent` and `IPluginContext`, files, background processes and header transformers:
[references/api.md](references/api.md).

## 4. Test it

There's no plugin test host in the SDK, and the template has no tests, but `IPluginContext` is an interface, so a
small in-memory fake makes handlers unit-testable. From the solution folder, add an xUnit project to the solution:

```powershell
dotnet new xunit -f net10.0 -n Contoso.Helpdesk.Tests -o Contoso.Helpdesk.Tests
dotnet add Contoso.Helpdesk.Tests reference Contoso.Helpdesk\Contoso.Helpdesk.csproj
dotnet sln Contoso.Helpdesk.slnx add Contoso.Helpdesk.Tests\Contoso.Helpdesk.Tests.csproj
```

**Add `<OmniCorePluginPackage>false</OmniCorePluginPackage>` to the test project's `PropertyGroup`.** The SDK's build
step flows through the project reference, so without it the test project builds an `.opl` of its own.

The fake context and example tests are in [references/testing.md](references/testing.md). Test what the handler
writes, that it doesn't write when it shouldn't, and how it handles missing fields.

## 5. Build

```powershell
dotnet build
# Contoso.Helpdesk -> …\Contoso.Helpdesk\bin\Debug\net10.0\Contoso.Helpdesk.opl (OmniCore plugin)
```

Every build writes `<project>\bin\<configuration>\net10.0\<id>.opl`: `plugin.json` plus your DLLs and NuGet
dependencies.
`OmniCore.PlugIn.dll` and `OmniCore.Workflows.dll` are left out, because the server provides them. Use
`dotnet build -c Release` for an `.opl` to hand on.

**Raise `<Version>`** with every change you install. The server keeps one version per plugin, and the version is how
you tell which one is running.

## 6. Install

Installing changes a shared server, needs a **System Admin**, and can add schema. Before running it, check which server
occtl points at (`occtl config get-contexts`, `occtl whoami`) and **confirm with the user**, especially if it isn't a
development server.

```powershell
occtl plugin install .\Contoso.Helpdesk\bin\Debug\net10.0\Contoso.Helpdesk.opl
```

The answer lists the classes and triggers, workflow nodes, schema added, and **warnings** (an `IPlugin` with no
trigger, a trigger on a class that isn't an `IPlugin`, a trigger naming a perspective that doesn't exist). Read them: a
warning means part of the plugin won't run. A refused upload is a 400 that lists every problem and changes nothing:
see [references/manifest.md](references/manifest.md#when-an-upload-is-refused).

## 7. Check that it runs

Make a change that should fire it (through the omnicore MCP server with `--allow-writes`, the portal, or the API), then:

```powershell
occtl plugin get Contoso.Helpdesk       # classes, triggers, state, events run and failed, recent errors
```

`context.Log` and `ILogger` output is in the server log (OmniCore Admin → **Logs**). A Development server keeps Debug
and up; production keeps Warning and up.

| | occtl |
|---|---|
| List | `occtl plugin list` |
| Turn off and on | `occtl plugin disable <id>`, `occtl plugin enable <id>` |
| Remove (its schema stays) | `occtl plugin remove <id>` |

OmniCore Admin's **Plugins** tab and `/api/plugins` do the same.

## Working with the user

- Agree on the plugin **id** and what fires it before writing code. Say which perspective and fields it reads and
  writes, by system name.
- Keep handlers small and idempotent: an event can be retried, and a write can fire the plugin again.
- Never put secrets in code or `plugin.json`. External APIs called from the browser go through proxy routes; a header
  transformer can sign their requests.
- Finish with `dotnet test` passing and `dotnet build` printing the `.opl` path, and say where it is.
- Plugins with workflow nodes or header transformers travel in solutions (`.ocs`); plugins with only triggers or
  background processes must be installed on each server. The omnicore-solutions skill covers solutions.
