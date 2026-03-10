# Connecting Your AI

Monolith works with any MCP-compatible client.

## Claude Code

Claude Code auto-detects `.mcp.json` in the working directory. Just `cd` into your project folder and launch Claude Code.

> **Transport type:** Claude Code uses `"http"` in `.mcp.json`. Cursor and Cline use `"streamableHttp"`. Using the wrong type will cause connection failures.

## Cursor

Add the MCP server in Cursor's settings. The endpoint is `http://localhost:9316/mcp`.

## Other MCP Clients

Any client supporting the Streamable HTTP transport can connect. Point it at:

```
http://localhost:9316/mcp
```

## How It Works

Monolith uses a **namespace dispatch pattern** — each domain exposes a single `{namespace}_query(action, params)` tool. Call `monolith_discover()` first to see what's available. This keeps the tool list small (~14 entries) while exposing 177 actions.

## Testing the Connection

```bash
curl -X POST http://localhost:9316/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```
