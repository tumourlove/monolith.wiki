# Connecting Your AI

Monolith works with any MCP-compatible client.

## Claude Code (recommended: proxy mode)

Claude Code has a known issue where HTTP MCP sessions die permanently when the Unreal Editor restarts. Monolith ships with a **stdio-to-HTTP proxy** that solves this — it keeps the MCP session alive across editor restarts, no manual reconnection needed.

The proxy is available as a **standalone C++ executable** (zero dependencies, recommended) or a Python script (fallback).

**Option A: Native C++ proxy (recommended — no Python required)**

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

**Option B: Use the Python launcher**

Requires Python 3.8+ ([python.org](https://python.org)).

```json
{
  "mcpServers": {
    "monolith": {
      "command": "Plugins/Monolith/Scripts/monolith_proxy.bat",
      "args": []
    }
  }
}
```

**Option C: Call Python directly (if you need a specific Python)**

```json
{
  "mcpServers": {
    "monolith": {
      "command": "python",
      "args": ["Plugins/Monolith/Scripts/monolith_proxy.py"]
    }
  }
}
```

Or copy the template:

```bash
cp Plugins/Monolith/Templates/.mcp.json.proxy.example .mcp.json
```

> **How it works:** The proxy handles `initialize` locally so Claude Code always sees a live MCP server. It forwards tool calls to Monolith's HTTP endpoint (`localhost:9316`). A background health poll detects when the editor comes up or goes down and sends `notifications/tools/list_changed` — Claude Code auto-refreshes its tool list. When the editor is down, tool calls return graceful errors instead of killing the session.

**Option D: Direct HTTP (no proxy, no auto-reconnect)**

If you prefer a simpler setup, you can connect directly. You'll need to restart Claude Code each time the editor restarts.

```json
{
  "mcpServers": {
    "monolith": {
      "type": "http",
      "url": "http://localhost:9316/mcp"
    }
  }
}
```

## Cursor

Add the MCP server in Cursor's settings. The endpoint is `http://localhost:9316/mcp`.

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

> Cursor and Cline handle server restarts natively — the proxy isn't needed.

## Other MCP Clients

Any client supporting the Streamable HTTP transport can connect. Point it at:

```
http://localhost:9316/mcp
```

## How It Works

Monolith uses a **namespace dispatch pattern** — each domain exposes a single `{namespace}_query(action, params)` tool. Call `monolith_discover()` first to see what's available, or `monolith_guide()` to have your AI self-onboard. This keeps the tool list small while exposing **1,400+ actions across 25+ in-tree namespaces** (counts are approximate — query `monolith_discover()` for the live figure).

## Testing the Connection

```bash
curl -X POST http://localhost:9316/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```
