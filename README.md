# OmniCoreClaude

Claude skills and MCP for OmniCore: a Claude Code plugin marketplace with the **omnicore** plugin, which bundles the
`omnicore-mcp` server and five skills.

| Skill | Teaches Claude |
|---|---|
| `omnicore-read-schema` | Reading perspectives, fields, option sets, relationships, views, forms and dashboards with occtl, and explaining them. |
| `omnicore-query` | Turning questions into queries and aggregates, the filter grammar, and reading results. |
| `omnicore-solutions` | Choosing what goes in a solution, exporting, importing and reading the outcomes. |
| `omnicore-webpart-dev` | Building a custom web part (a dashboard part, a form component or a view type): `occtl webpart new`, the SDK, settings and connections, form components' `context.entities` for related records, the harness, tests, packing and installing the `.owp`. |
| `omnicore-plugin-dev` | Building a custom plugin in C#: triggers, background processes, header transformers, workflow nodes, unit tests with a fake context, building and installing the `.opl`. |

The two `-dev` skills need Node.js (web parts) or the .NET 10 SDK (plugins) on the developer's machine.

OmniCore's Rocket agent has two skills of its own, for schema design and for views, forms and dashboards. They stage
changes in Rocket, which a Claude session can't reach, so they live only in the OmniCore repository, under `skills/`.

## Before you start

The plugin starts the MCP server by name, and the server signs in with occtl's saved sign-in. You need:

1. The .NET 10 runtime or SDK.
2. The MCP server, installed globally so it's on your PATH:

   ```powershell
   dotnet tool install --global OmniCore.Mcp
   ```

3. occtl, signed in to your OmniCore server. Check it with:

   ```powershell
   occtl whoami
   ```

## Install

In Claude Code:

```
/plugin marketplace add eonsoftwareza/OmniCoreClaude
/plugin install omnicore@omnicore
```

Restart Claude Code, then run `/mcp` to check the `omnicore` server is connected.

### Enable it for everyone on a project

Commit this to your project's `.claude/settings.json`. Claude Code then offers to add the marketplace and install the
plugin when someone opens the project:

```json
{
  "extraKnownMarketplaces": {
    "omnicore": {
      "source": { "source": "github", "repo": "eonsoftwareza/OmniCoreClaude" }
    }
  },
  "enabledPlugins": {
    "omnicore@omnicore": true
  }
}
```

## Updating

```
/plugin marketplace update omnicore
```

Update the server separately:

```powershell
dotnet tool update --global OmniCore.Mcp
```

## Layout

```
.claude-plugin/marketplace.json               the marketplace (lists the plugins)
plugins/omnicore/.claude-plugin/plugin.json   the plugin: version and MCP server
plugins/omnicore/skills/                      the skills, one folder each
```

Bump `version` in `plugin.json` with every change to the plugin. Claude Code only updates installed copies when the
version changes.
