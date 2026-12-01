# OmniCore.PlugIn API

Namespace `OmniCore.PlugIn`.

## Triggers

Put one or more on a public class that implements `IPlugin`. Each names a perspective by system name or id.

| Attribute | Fires when | `Operation` |
|---|---|---|
| `[FireOnAdd("Staff")]` | The perspective is added to an entity, including an entity created with it. | `Added` |
| `[FireOnUpdate("Staff")]` | Any field the perspective lists changes, on an entity that keeps it. | `Updated` |
| `[FireOnFieldUpdate("Staff", "department", "manager")]` | One of the named fields changes. | `FieldUpdated` |
| `[FireOnDeleted("Staff")]` | The perspective is removed, or the entity is deleted. | `Deleted` |

- **Only the named perspective counts.** A Staff plugin doesn't fire when only fields Staff doesn't have change.
- **Shared fields fire every perspective that has them.** A `firstName` change on a Contact that's also Staff fires
  both perspectives' triggers.
- One change matching several triggers of a class for the same perspective gives **one** event, picked in this order:
  `Added`, `Deleted`, `FieldUpdated`, `Updated`.
- Removing an entity's last perspective deletes it: `EntityDeleted = true` and an empty `After`.
- A trigger naming a perspective that doesn't exist is ignored (with a warning) until the perspective exists.

## IPlugin and PluginEvent

```csharp
public interface IPlugin
{
    Task ExecuteAsync(PluginEvent e, IPluginContext context, CancellationToken cancellationToken);
}

public sealed record PluginEvent(
    PluginOperation Operation,     // Added, Updated, FieldUpdated, Deleted
    Guid EntityId,
    string Perspective,
    Guid PerspectiveId,
    IReadOnlyDictionary<string, object?> Before,
    IReadOnlyDictionary<string, object?> After,
    IReadOnlyList<string> ChangedFields,
    bool EntityDeleted,
    string? ChangedBy,             // the caller's subject, or "plugin:<id>"
    DateTimeOffset ChangedAt,
    int Depth)                     // 0 for API changes, +1 per plugin in a chain
{
    public object? OldValue(string field);   // Before[field], or null
    public object? NewValue(string field);   // After[field], or null
}
```

`Before` and `After` hold only the perspective's fields, as `string`, `long`, `decimal`, `bool`, `DateTimeOffset`,
`Guid` or `JsonNode`. A File field is a `PluginFileValue` (`Name`, `ContentType`, `Size`, `Path`), not the bytes. An
Options field holds the option **key**. A Reference field holds the other entity's `Guid`.

## IPluginContext

Full access to the database: it isn't limited by any user's roles.

| Member | |
|---|---|
| `PluginId` | This plugin's id. |
| `GetAsync(id)` | A `PluginEntity` (`Id`, `Version`, `Perspectives`, `Fields`, `CreatedBy`, `ModifiedBy`, an indexer `entity["field"]`, `Has(perspective)`), or `null`. |
| `QueryAsync(perspective, where = null, take = 100)` | Entities with a perspective, optionally filtered with the query language (`"status = 'open'"`). |
| `CreateAsync(perspectives, fields)` | Creates an entity. |
| `UpdateAsync(id, fields)` | Sets fields; a `null` value removes the field. |
| `AddPerspectiveAsync(id, perspective, fields = null)` | Adds a perspective, with fields in the same change. |
| `RemovePerspectiveAsync(id, perspective)` | Removes one; `false` if that deleted the entity. |
| `DeleteAsync(id)` | Deletes an entity. |
| `Log(message)` | Server log, as `[plugin <id>] message`. |
| `UploadFileAsync(id, field, stream, fileName, contentType)` | Uploads into a File field, replacing any file. |
| `OpenFileAsync(id, field)` | A `PluginFile` (`Name`, `ContentType`, `Size`, `Content`, `ReadAllBytesAsync()`), or `null`. |
| `RemoveFileAsync(id, field)` | Removes a File field's file. |

Every member takes an optional `CancellationToken` last. Writes are recorded as made by `plugin:<id>`, are checked like
any other, throw when refused, and fire plugins one level deeper, up to five levels.

### Files in writes

In `CreateAsync`, `UpdateAsync` and `AddPerspectiveAsync`, a File field's value can be:

| Value | Effect |
|---|---|
| `PluginFileContent` | Uploads with the change: `new PluginFileContent(name, stream, contentType)`, `PluginFileContent.FromBytes(...)`, `FromText(...)`. A required File field can be filled this way. |
| `PluginFileValue` | Copies another entity's (or field's) file here. |
| `null` | Removes and deletes the file. |

The file is stored before the entity is written, and deleted again if the write is refused. Resource size limits and
quotas apply.

## Running

- One instance of each class handles every event: no per-event state in fields.
- 60 seconds per event. Exceptions and timeouts are retried twice, then logged as an error and kept as a recent error.
- The change that fired the plugin is saved whatever happens.
- Events waiting to run are lost if the server stops. Don't rely on a plugin for something that must happen exactly
  once; a background process can sweep for missed work.

## Background processes

Runs for as long as the plugin is loaded: a queue listener, a self-refreshing cache, a scheduled tidy-up.

```csharp
[BackgroundProcess("Close stale orders")]
public sealed class CloseStaleOrders(IPluginContext db, ILogger<CloseStaleOrders> logger) : ScheduledProcess(logger)
{
    protected override TimeSpan Interval => TimeSpan.FromHours(1);

    protected override async Task RunAsync(CancellationToken cancellationToken)
    {
        foreach (var order in await db.QueryAsync("Order", "status = 'open'", cancellationToken: cancellationToken))
            await db.UpdateAsync(order.Id, new Dictionary<string, object?> { ["status"] = "closed" }, cancellationToken);
    }
}
```

- Implement `IBackgroundProcess` (`StartAsync`, `StopAsync`) directly, or derive from `BackgroundProcessBase` (runs your
  `ExecuteAsync` on its own task, like .NET's `BackgroundService`) or `ScheduledProcess` (runs `RunAsync` every
  `Interval`, one run at a time, carrying on after a failure).
- Started when the plugin is uploaded or enabled and when the server starts; stopped before it's disabled, replaced or
  removed. Each start or stop call has 30 seconds, so `StartAsync` must return quickly.
- Failures are logged and shown on OmniCore Admin's Plugins tab with the process's state and last error.
- Its writes fire other plugins, like any plugin write.

## Header transformers

Changes the headers a **proxy route** sends to its external API: signing each request, adding a short-lived token.
A System Admin picks it by name for a route on OmniCore Admin's **Proxy** tab.

```csharp
[HeaderTransformer("BillingSigner")]
public sealed class BillingSigner : IHeaderTransformer
{
    public Task<Dictionary<string, string>> TransformAsync(Dictionary<string, string> headers, HeaderTransformContext context, CancellationToken cancellationToken)
    {
        var key = headers["x-api-key"];          // the route's static header (its secret)
        headers.Remove("x-api-key");
        headers["x-signature"] = Sign(key, $"{context.Method} {context.Url.PathAndQuery}");
        return Task.FromResult(headers);
    }
}
```

- It gets the headers that would be sent (with the route's static headers added) and returns the ones to send, so it
  can remove headers. `context` has the route, method, full URL and caller.
- One instance serves every request, concurrently: keep it **thread-safe**.
- Throwing, or taking more than 10 seconds, answers the call **502** without calling the API.
- The name is unique across installed plugins. Disabling or removing the plugin makes routes that use it answer 502.

## Logging

A plugin class, background process or header transformer can take `ILogger<T>`, `ILoggerFactory` or `IPluginContext`
in its constructor. Output goes to the server log (OmniCore Admin → **Logs**). Development servers keep Debug and up;
production keeps Warning and up.
