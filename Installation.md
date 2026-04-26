# Installation

## Prerequisites

- **Unreal Engine 5.7+** (Launcher or source build)
- **Windows, macOS, or Linux** (the prebuilt `monolith_proxy.exe` is Windows-only — macOS/Linux use the Python proxy fallback, same protocol and features)
- **Claude Code, Cursor, or another MCP client**
- **(Optional) Python 3.8+** — Only needed for the Python proxy fallback (Mac/Linux) or to index your own project's C++ source. Engine source indexing is built-in.

## Step 1: Download Monolith

Every UE project has a `Plugins/` folder at the same level as your `.uproject`. Create it if it doesn't exist.

**Option A: Git clone (recommended)**

```bash
cd YourProject/Plugins
git clone https://github.com/tumourlove/monolith.git Monolith
```

**Option B: Download ZIP**

Download from [GitHub Releases](https://github.com/tumourlove/monolith/releases), extract, and place at `YourProject/Plugins/Monolith/`.

> **Blueprint-only projects:** The release ZIP includes precompiled DLLs with `"Installed": true` — you can launch the editor immediately, no build step needed.
>
> **C++ projects:** Rebuild your project after installing (run UBT or build from your IDE).

## Step 2: Configure MCP Connection

**Option A: Let your AI do it**

If you're already in a Claude Code, Cursor, or Cline session, just tell your AI:

> *"Install Monolith for me — the plugin is in my Plugins folder."*

The AI will create `.mcp.json` and configure everything. After it finishes, **restart your AI session** so it picks up the new MCP server, then skip to [Step 3](#step-3-launch-unreal-editor).

**Option B: Manual setup**

Create `.mcp.json` in your **project root** (same directory as your `.uproject`):

### Claude Code (with auto-reconnect proxy — recommended)

The proxy keeps your MCP session alive when the Unreal Editor restarts. The standalone C++ proxy requires no Python.

```json
{
  "mcpServers": {
    "monolith": {
      "command": "Plugins/Monolith/Binaries/monolith_proxy.exe",
      "args": []
    }
  }
}
```

Or use the Python fallback if you prefer: `{"command": "Plugins/Monolith/Scripts/monolith_proxy.bat", "args": []}` (requires Python 3.8+).

> **No proxy?** Use the direct HTTP connection instead — you'll just need to restart Claude Code each time the editor restarts:
> ```json
> {
>   "mcpServers": {
>     "monolith": {
>       "type": "http",
>       "url": "http://localhost:9316/mcp"
>     }
>   }
> }
> ```

### Cursor / Cline

```json
{
  "mcpServers": {
    "monolith": {
      "type": "streamableHttp",
      "url": "http://localhost:9316/mcp"
    }
  }
}
```

> **Important:** Claude Code uses `"http"` as the transport type, while Cursor and Cline use `"streamableHttp"`. Using the wrong type will cause connection failures. The proxy sidesteps this entirely since it uses stdio.

## Step 3: Launch Unreal Editor

Open your `.uproject`. On first launch:

1. Monolith auto-indexes your project (30-60 seconds)
2. Check **Output Log** → filter for `LogMonolith`
3. You should see: `Monolith MCP server listening on port 9316`

## Step 4: Connect Your AI

1. Open Claude Code (or your MCP client) in the project directory
2. It auto-detects `.mcp.json` and connects
3. Verify: ask *"What Monolith tools do you have?"*

## Step 5: Verify

```bash
curl -X POST http://localhost:9316/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

You should get a JSON response listing all tools.
