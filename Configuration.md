# Configuration

Plugin settings are at **Editor Preferences > Plugins > Monolith**.

| Setting | Default | Description |
|---------|---------|-------------|
| MCP Server Port | `9316` | Port for the embedded HTTP server |
| Auto-Update | `Off` (as of v0.14.6) | Check GitHub Releases on editor startup. Opt-in. |
| Module Toggles | All enabled | Enable/disable individual domain modules |
| Database Path | Project-local | Override SQLite database storage location |
| Index Marketplace Plugins | `On` | Index content from installed marketplace/Fab plugins |
| Index Data Assets | `On` | Deep-index DataAsset subclasses (14 indexers) |
| Additional Content Paths | `[]` | Extra content paths to include in the project index |
| Enable Procedural Town Gen | `Off` | Experimental: 45 additional mesh actions for procedural town generation. Known geometry issues — disabled by default |
| Enable GAS | `On` | Gameplay Ability System integration (requires GameplayAbilities plugin) |
| Enable Logic Driver | `On` | Logic Driver Pro state machine integration (requires Logic Driver Pro marketplace plugin) |
| Enable ComboGraph | `On` | ComboGraph combo tree integration (requires ComboGraph marketplace plugin) |
| Enable Blueprint Assist | `On` | Enhanced auto_layout via Blueprint Assist (requires BA marketplace plugin) |

## Module Toggles

Each of the 16 domain modules can be independently enabled or disabled. When disabled, a module's actions are not registered with the MCP server and won't appear in `monolith_discover()`.

Optional modules (GAS, Logic Driver, ComboGraph, Blueprint Assist bridge, CommonUI features in MonolithUI, MetaSound features in MonolithAudio) are automatically disabled if their required third-party plugins aren't installed — no manual toggle needed. Detection happens at build time via `Build.cs` 3-location probes; the corresponding `WITH_*` macro gates the action registration.

## Port Conflicts

If port 9316 is already in use:

1. Change the port in Editor Preferences
2. Update `.mcp.json` to match the new port
3. Restart both the editor and your MCP client
