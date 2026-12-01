# Unit-testing plugins

The SDK has no test host for plugins, but `IPluginContext` is an interface and `PluginEvent` is a record, so handlers
test well with a fake context. The members with default implementations (`UploadFileAsync`, `OpenFileAsync`,
`RemoveFileAsync`) don't need to be written unless the plugin uses files.

## The test project

```powershell
dotnet new xunit -f net10.0 -n Contoso.Onboarding.Tests -o Contoso.Onboarding.Tests
dotnet add Contoso.Onboarding.Tests reference Contoso.Onboarding
```

In `Contoso.Onboarding.Tests.csproj`:

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
  <!-- OmniCore.PlugIn's build step flows through the project reference; without this the tests build an .opl too. -->
  <OmniCorePluginPackage>false</OmniCorePluginPackage>
</PropertyGroup>
```

## FakePluginContext.cs

```csharp
using OmniCore.PlugIn;

namespace Contoso.Onboarding.Tests;

/// <summary>An in-memory IPluginContext: records updates and log lines, and serves entities you add.</summary>
public sealed class FakePluginContext(string pluginId = "Contoso.Onboarding") : IPluginContext
{
    public Dictionary<Guid, PluginEntity> Entities { get; } = [];
    public List<(Guid Id, IReadOnlyDictionary<string, object?> Fields)> Updates { get; } = [];
    public List<string> Logs { get; } = [];
    public string PluginId { get; } = pluginId;

    public Task<PluginEntity?> GetAsync(Guid id, CancellationToken cancellationToken = default) =>
        Task.FromResult(Entities.GetValueOrDefault(id));

    // Ignores `where`: give each test only the entities it should find.
    public Task<IReadOnlyList<PluginEntity>> QueryAsync(string perspective, string? where = null, int take = 100, CancellationToken cancellationToken = default) =>
        Task.FromResult<IReadOnlyList<PluginEntity>>(Entities.Values.Where(e => e.Has(perspective)).Take(take).ToList());

    public Task<PluginEntity> CreateAsync(IEnumerable<string> perspectives, IReadOnlyDictionary<string, object?> fields, CancellationToken cancellationToken = default)
    {
        var entity = new PluginEntity(Guid.NewGuid(), 1, perspectives.ToList(), fields);
        Entities[entity.Id] = entity;
        return Task.FromResult(entity);
    }

    public Task<PluginEntity> UpdateAsync(Guid id, IReadOnlyDictionary<string, object?> fields, CancellationToken cancellationToken = default)
    {
        Updates.Add((id, fields));
        var old = Entities.GetValueOrDefault(id) ?? new PluginEntity(id, 0, [], new Dictionary<string, object?>());
        var merged = new Dictionary<string, object?>(old.Fields);
        foreach (var (k, v) in fields) { if (v is null) merged.Remove(k); else merged[k] = v; }
        return Task.FromResult(Entities[id] = old with { Version = old.Version + 1, Fields = merged });
    }

    public Task<PluginEntity> AddPerspectiveAsync(Guid id, string perspective, IReadOnlyDictionary<string, object?>? fields = null, CancellationToken cancellationToken = default) =>
        throw new NotImplementedException();

    public Task<bool> RemovePerspectiveAsync(Guid id, string perspective, CancellationToken cancellationToken = default) =>
        throw new NotImplementedException();

    public Task<bool> DeleteAsync(Guid id, CancellationToken cancellationToken = default) => Task.FromResult(Entities.Remove(id));

    public void Log(string message) => Logs.Add(message);
}
```

Fill in `AddPerspectiveAsync` and `RemovePerspectiveAsync` when the plugin uses them.

## A test

```csharp
using OmniCore.PlugIn;

namespace Contoso.Onboarding.Tests;

public sealed class AssignDepartmentTests
{
    private static PluginEvent Added(Dictionary<string, object?> after) => new(
        PluginOperation.Added, Guid.NewGuid(), "Staff", Guid.NewGuid(),
        Before: new Dictionary<string, object?>(), After: after, ChangedFields: after.Keys.ToList(),
        EntityDeleted: false, ChangedBy: "test-user", ChangedAt: DateTimeOffset.UtcNow, Depth: 0);

    [Fact]
    public async Task Gives_new_staff_without_a_department_hr()
    {
        var context = new FakePluginContext();
        var e = Added(new() { ["firstName"] = "Ada" });

        await new AssignDepartment().ExecuteAsync(e, context, CancellationToken.None);

        var update = Assert.Single(context.Updates);
        Assert.Equal(e.EntityId, update.Id);
        Assert.Equal("hr", update.Fields["department"]);
        Assert.Contains("Ada joined", context.Logs);
    }

    [Fact]
    public async Task Leaves_a_department_that_is_set()
    {
        var context = new FakePluginContext();
        await new AssignDepartment().ExecuteAsync(Added(new() { ["firstName"] = "Grace", ["department"] = "products" }), context, CancellationToken.None);
        Assert.Empty(context.Updates);
    }
}
```

## What to test

- What the handler writes, for each case it handles.
- That it **doesn't** write when nothing needs changing. This is what stops a plugin re-firing itself in a loop.
- Missing fields: `After` leaves out fields with no value.
- `Updated` and `FieldUpdated` events: put the old values in `Before`, and only the changed field names in
  `ChangedFields`.
- Typed values as the server sends them: `long` for Integer, `decimal` for Decimal, `DateTimeOffset`, `Guid` for
  Reference, the option **key** for Options.

## What unit tests can't show

Schema checks, required fields, relationships, the five-level chain limit and the real query language only run on a
server. After installing on a development server, make a change that should fire the plugin and check
`occtl plugin get <id>` and the server log.
