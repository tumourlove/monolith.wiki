# Configuration

Plugin settings are at **Editor Preferences > Plugins > Monolith**.

| Setting | Default | Description |
|---------|---------|-------------|
| MCP Server Port | `9316` | Port for the embedded HTTP server |
| Auto-Update | `On` | Check GitHub Releases on editor startup |
| Module Toggles | All enabled | Enable/disable individual domain modules |
| Database Path | Project-local | Override SQLite database storage location |

## Module Toggles

Each of the 9 domain modules can be independently enabled or disabled. When disabled, a module's actions are not registered with the MCP server and won't appear in `monolith_discover()`.

## Port Conflicts

If port 9316 is already in use:

1. Change the port in Editor Preferences
2. Update `.mcp.json` to match the new port
3. Restart both the editor and your MCP client
