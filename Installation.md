# Installation

## Prerequisites

- **Unreal Engine 5.7+** (Launcher or source build)
- **Windows** (Mac/Linux coming soon)
- **Claude Code, Cursor, or another MCP client**
- **(Optional) Python 3.10+** — Only for engine source lookups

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

Create `.mcp.json` in your **project root** (same directory as your `.uproject`):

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

Or copy the template:

```bash
cp Plugins/Monolith/Templates/.mcp.json.example .mcp.json
```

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
