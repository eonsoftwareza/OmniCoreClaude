# Installing the OmniCore Claude plugin: install log

A record of installing the **omnicore** Claude Code plugin (the `omnicore-mcp` server and four skills) from
[eonsoftwareza/OmniCoreClaude](https://github.com/eonsoftwareza/OmniCoreClaude) into this repository, as an extension
developer would. Each step lists what was run and what happened. Friction is collected in
[Problems found](#problems-found).

- **Date:** 2026-12-01
- **Machine:** Windows 10 Pro, Claude Code 2.1.330 in the Claude desktop app (Code tab)
- **Marketplace commit:** `e4c0edb` (plugin version 1.0.0)
- **Result:** installed and enabled; the MCP server connects. Tools need `occtl login` before they return data.

## 1. Prerequisites

| Check | Command | Result |
|---|---|---|
| .NET 10 runtime | `dotnet --list-runtimes` | Microsoft.NETCore.App 10.0.15 installed. The SDK is 11.0.100. |
| `omnicore-mcp` on PATH | `Get-Command omnicore-mcp` | **Not found.** No global .NET tools installed. |
| `occtl` on PATH | `Get-Command occtl` | Found: `%LOCALAPPDATA%\Programs\occtl\occtl.exe`, version 1.15.0. |
| `occtl` signed in | `occtl whoami` | **Not signed in:** `error: Not signed in to any server. Run: occtl login <server-url>` |
| `claude` CLI on PATH | `Get-Command claude` | **Not found.** The desktop app doesn't put a `claude` command on PATH. |

## 2. Install the MCP server

```powershell
dotnet tool install --global OmniCore.Mcp
```

```
Tool 'omnicore.mcp' (version '1.10.0') was successfully installed.
```

- Installed to `%USERPROFILE%\.dotnet\tools\omnicore-mcp.exe`. That folder was already on the user PATH, so Claude
  Code can start the server by name.
- `omnicore-mcp --version` prints `1.10.0`.

## 3. Find a `claude` command

The README's install steps are `/plugin` slash commands typed into Claude Code. To script them, the `claude` CLI is
needed. The desktop app ships its own copy, but not on PATH. It was found from the running processes:

```powershell
Get-Process claude | Select-Object Path
```

```
%LOCALAPPDATA%\Claude-Data\claude_pzs8sxrjxfjjc\claude-code\2.1.330\9424831ad51c\claude.exe
```

The folder name includes the version, so this path changes whenever the desktop app updates. The commands below call
it as `claude`.

## 4. Validate the marketplace (optional)

Validated against the local clone before installing:

```powershell
claude plugin validate D:\Work\eOn\OmniCoreClaude
claude plugin validate D:\Work\eOn\OmniCoreClaude\plugins\omnicore
```

Both passed. The plugin check listed one MCP server (`omnicore`, stdio, `omnicore-mcp`) and four skills, and gave one
warning: **no icon** (`ICON_MISSING`). The icon only matters for a listing in the plugin directory.

## 5. Add the marketplace and install the plugin

```powershell
claude plugin marketplace add eonsoftwareza/OmniCoreClaude
claude plugin install omnicore@omnicore --scope project
```

```
SSH not configured, cloning via HTTPS: https://github.com/eonsoftwareza/OmniCoreClaude.git
...
√ Successfully added marketplace: omnicore (declared in user settings)
√ Successfully installed plugin: omnicore@omnicore (scope: project)
```

- The marketplace is recorded in **user** settings, so other projects on this machine know about it too.
- `--scope project` writes the plugin to this repo's [.claude/settings.json](../.claude/settings.json), which already
  listed it. The install only reordered the keys.

In Claude Code itself, the same thing is:

```
/plugin marketplace add eonsoftwareza/OmniCoreClaude
/plugin install omnicore@omnicore
```

Someone cloning this repo doesn't need either step: `.claude/settings.json` declares the marketplace and enables the
plugin, so Claude Code offers to install it when they open the folder.

## 6. Verify

```powershell
claude plugin list
```

```
omnicore@omnicore   Version: 1.0.0   Scope: project   Status: √ enabled
```

```powershell
claude plugin details omnicore@omnicore
```

- Skills (4): `omnicore-query`, `omnicore-schema-design`, `omnicore-solutions`, `omnicore-views-forms-dashboards`
- MCP servers (1): `omnicore`
- Always-on cost: about **483 tokens** per session (the skill descriptions). Each skill costs roughly 1,000 to 1,200
  tokens more when it's used.

```powershell
claude mcp list
```

```
plugin:omnicore:omnicore: omnicore-mcp  - √ Connected
```

### What the server offers

Calling the server directly over stdio (`initialize`, then `tools/list`) returned server `omnicore` 1.10.0 with 16
read tools: `who_am_i`, `describe_schema`, `query_entities`, `explain_query`, `aggregate`, `get_entity`,
`read_entity_file`, `list_views`, `view_rows`, `list_dashboards`, `run_dashboard_data`, `list_workflows`,
`solution_catalog`, `list_definitions`, `get_definition`, `get_building_blocks`. The write tools need
`--allow-writes`, which the plugin doesn't pass.

### Without an occtl sign-in

`who_am_i` returned an error result that Claude can read and act on:

```
An error occurred invoking 'who_am_i': Not signed in to any server. Run: occtl login <server-url>
```

## 7. Still to do

1. Sign in: `occtl login <server-url>`, then check with `occtl whoami`.
2. Start a new Claude Code session in this folder (plugins load when a session starts), run `/mcp`, and ask:
   *Which OmniCore server am I connected to, and what perspectives can I see?*

## Problems found

1. **The desktop app has no `claude` command on PATH.** The README's install steps are slash commands that must be
   typed into Claude Code. To script them, the CLI had to be found under a versioned folder in
   `%LOCALAPPDATA%\Claude-Data`, which changes with every app update. The README could note that the slash commands
   are the way in from the desktop app.
2. **"Connected" doesn't mean usable.** `claude mcp list` shows the server as Connected even though occtl isn't signed
   in. Every tool then fails. A prerequisite check, such as running `occtl whoami` before installing, would show this
   earlier.
3. **An expected error is logged as a crash.** When not signed in, the server writes `"who_am_i" threw an unhandled
   exception` and a full .NET stack trace to stderr. The message Claude receives is clear, but the log reads like a
   bug. The server could catch the not-signed-in case and return the error without logging a stack trace.
4. **No plugin icon.** `claude plugin validate` warns `ICON_MISSING`. Add `.claude-plugin/icon.png` (square, 512 to
   2048 px) before any directory submission.
5. **No way to install write access from the plugin.** The plugin starts `omnicore-mcp` with no arguments, so the
   schema-design and solutions skills can plan changes but can't apply them through MCP. A developer has to edit the
   server config to add `--allow-writes`, or the plugin could declare a user option for it.
