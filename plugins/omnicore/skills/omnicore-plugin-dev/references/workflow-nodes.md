# Workflow nodes

Custom steps for the workflow designer, written in C#. A node is a method marked `[WorkflowNode]`: its parameters are
its inputs, and what it returns is its outputs. Reference **`OmniCore.Workflows`** (namespace `OmniCore.Workflows`)
instead of `OmniCore.PlugIn`: it brings the plugin build step, so `dotnet build` makes the `.opl` the same way. One
package can hold plugins and nodes together.

```powershell
occtl plugin new Acme.Finance --workflow-nodes
```

That compiles the template's two example nodes in `WorkflowNodes/` (`<plugin id lower-cased>.triage` and
`.close-ticket`). In an existing `occtl plugin new` project, set `<OmniCoreWorkflowNodes>true</OmniCoreWorkflowNodes>`
in the `.csproj` instead. `OmniCore.Workflows` is on nuget.org, at the same version as `OmniCore.PlugIn`; keep the two
on the same version if you pin them (`<OmniCorePlugInVersion>`, `<OmniCoreWorkflowsVersion>`). The `.opl` leaves out
`OmniCore.Workflows.dll`, because the server provides it.

```csharp
using OmniCore.Workflows;

public static class Invoices
{
    public enum Band { Low, High }

    public sealed record Totals(decimal Net, decimal Vat, decimal Gross, Band Band);

    [WorkflowNode("acme.vat", "Add VAT", Description = "Works out VAT on a net amount.", Category = "Finance")]
    public static Totals AddVat(decimal net, [NodeInput(Description = "As a fraction: 0.15 is 15%.")] decimal rate = 0.15m)
        => new(net, net * rate, net * (1 + rate), net > 1000 ? Band.High : Band.Low);

    [WorkflowNode("acme.notify-buyer", "Notify buyer", Category = "Finance")]
    public static async Task NotifyBuyer(Guid supplier, [NodeInput(Multiline = true)] string message,
        INodeContext context, CancellationToken cancellationToken)
    {
        var entity = await context.GetAsync(supplier, cancellationToken);
        context.Log($"{entity?["name"]}: {message}");
    }
}
```

## Nodes

A public method of a public class: static, or on a class with a public parameterless constructor (one instance serves
every run). May be async.

| Attribute | On | Sets |
|---|---|---|
| `[WorkflowNode(id, name)]` | The method | `Id`: unique across everything installed, prefixed with your package (`acme.vat`). Workflows store it: **never change it**. `Name`, `Description`, `Category` (default `General`). |
| `[NodeInput]` | A parameter | `Label`, `Description`, `Multiline`. |
| `[NodeOutput(name)]` | A result property, or `[return: …]` | The output's name and description. |
| `[NodeIgnore]` | A result property | Leaves it out of the outputs. |

## Inputs

Every parameter except `INodeContext` and `CancellationToken`. Required unless it has a default or a nullable type.

| Parameter type | Designer type | Set as |
|---|---|---|
| `string` | Text | Text, with `{{…}}` placeholders |
| `bool` | Boolean | `true` / `false` |
| `int`, `long` | Integer | A number |
| `double`, `decimal` | Decimal | A number |
| `DateTimeOffset`, `DateTime` | DateTime | ISO text (UTC if no offset) |
| `Guid` | Reference | An entity id |
| An enum | Choice | One of its names |
| `JsonNode`, `JsonObject`, `JsonArray` | Json | Any JSON; text in it can use `{{…}}` |

Other types are **refused at upload**, naming the method.

## Outputs

- A class or record: its public readable properties (other types become JSON).
- A single value: one output, `result`, or the name in `[return: NodeOutput("…")]`.
- `void` / `Task`: none.

Later nodes use `{{nodeId.output}}` in text inputs, and connections use conditions such as `vat.gross > 1000`.

## INodeContext

Everything `IPluginContext` has (get, query, create, update, perspectives, delete, files, with full access), plus
`Workflow` (name), `RunId`, `NodeId`, `Inputs` (what the run started with), and `Log(message)`, which goes to the
step's log in the run history and the server log. Writes are attributed to `workflow:<name>`.

## Failing

Throw to fail the step and the run. `throw new NodeFailedException("No budget left")` shows that message in the run
history; other exceptions show their type and message. 60 seconds per step.

## Testing

Static nodes with no `INodeContext` are plain methods: call them directly in xUnit. For nodes that take a context,
write a fake `INodeContext` like the fake `IPluginContext` in testing.md.

## Versions

- One version of a package per server; uploading replaces its nodes.
- Keep node ids, input names and output names stable. Add new inputs **with default values**, so existing workflows
  still validate.
- Disabling or removing the package leaves workflows that use its nodes with problems; they don't run until it's back.
- A solution that includes a workflow carries the node packages it uses.

## Using it

After `occtl plugin install`, the nodes are in the maker site's workflow designer under their `Category`, marked
`<package id> <version>`. `GET /api/workflows/nodes` lists them with their inputs and outputs. The omnicore MCP
server's `get_building_blocks` lists workflow node types too.
