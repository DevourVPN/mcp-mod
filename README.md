# Devour Agent (MCP)

English · [Русский](README.ru.md)

The official Devour mod exposes the running desktop client's status and server
catalog to an MCP client.

## Install

1. In Devour 0.6.1 or later, open **Settings → Mods**.
2. Paste `https://github.com/DevourVPN/mcp-mod` and select **Install or update mod**.
3. Enable MCP on the **Devour Agent (MCP)** card and leave Devour open.
4. Configure your MCP client to launch the command below using the **stdio**
   transport. Run both applications as the same desktop user.

## Platform commands

| Platform | Command | Arguments |
|---|---|---|
| Windows | `C:\Program Files\Devour\bin\devour-cli.exe` | `mcp` |
| Linux | `devour-cli`, or its full path next to the Devour executable | `mcp` |
| macOS | `/Applications/Devour.app/Contents/MacOS/Devour` | `--mcp` |

Use the path where Devour is installed on your system. The same manifest is
used on all desktop platforms. The macOS command applies to desktop builds
with the MCP bridge. Android and iOS builds do not include this desktop bridge.

## Tools

| Tool | What it does |
|---|---|
| `status` | Reports VPN connection state, profile readiness, current entry and protocol. |
| `catalog` | Lists the entry and exit points offered to the device and the names of saved server groups. |
| `exit_check` | Reports where the exit list came from, how many options it contains and whether the user can choose an exit. |
| `open_catalog` | Opens the **Servers** tab in the current Devour window. |

Use `tools/list` to discover the full tool names for your MCP client. The
tools take an empty argument object. Disabling or removing the mod ends access
on the next request.

[Devour mod specification](https://github.com/DevourVPN/mod-spec) ·
[Devour application downloads](https://github.com/SkivHisink/devour/releases)
