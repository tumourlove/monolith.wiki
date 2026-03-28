# FAQ / Troubleshooting

| Problem | Solution |
|---------|----------|
| **Plugin doesn't appear in editor** | Verify the folder is at `YourProject/Plugins/Monolith/` and contains `Monolith.uplugin`. Check you're on UE 5.7+. |
| **MCP connection refused** | Make sure the editor is open. Check Output Log for port conflicts. Verify `.mcp.json` is in your project root. |
| **MCP session dies when editor restarts** | Switch to the proxy config (see [[Connecting Your AI]]). The proxy keeps the stdio session alive and auto-detects when the editor comes back. |
| **Proxy says "Python 3 not found"** | Install Python 3.8+ from [python.org](https://python.org) and make sure `python` is on your PATH. Or use the direct HTTP config instead (no proxy, but requires restarting your AI session after editor restarts). |
| **Index shows 0 assets** | Run `monolith_reindex` or restart the editor. Check Output Log for indexing errors. |
| **Source tools return empty results** | Engine source indexing is built-in — no Python required. Run `monolith_reindex` and wait for completion. If results are still empty, check Output Log for `LogMonolith` errors. For project C++ source coverage, see [[Engine Source Index]]. |
| **Claude can't find any tools** | If using the proxy: check `monolith_proxy.bat` path is correct in `.mcp.json`. If using direct HTTP: check it has `"type": "http"` (Claude Code) or `"type": "streamableHttp"` (Cline/VS Code). Restart your AI tool after creating the file. |
| **Tools fail on first try** | If using direct HTTP, restart Claude Code to refresh the MCP connection. If using the proxy, the tools should auto-recover — wait a few seconds and try again. |
| **Port 9316 already in use** | Change the port in Editor Preferences > Plugins > Monolith, then update `.mcp.json` to match. If using the proxy, set `MONOLITH_URL=http://localhost:YOURPORT/mcp` as an environment variable. |
| **Mac/Linux not working** | Windows only for now. Mac and Linux support is planned. The proxy script itself is cross-platform — only the `.bat` launcher is Windows-specific. |
| **"The following modules are missing or built with a different engine version"** | The precompiled DLLs don't match your engine version. C++ projects: rebuild. Blueprint-only projects: make sure you downloaded the release matching your exact UE version. |
| **Auto-updater says "Access is denied"** | Something is locking files in the plugin folder. Close VS Code/IDEs, or add the folder to Windows Defender exclusions. See [[Auto-Updater]]. |
| **Auto-updater shows "Editor still running"** | The editor process hasn't fully exited yet. The updater polls automatically — just wait. If it persists past 120 seconds, force-close `UnrealEditor.exe` in Task Manager. |
