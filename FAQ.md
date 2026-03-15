# FAQ / Troubleshooting

| Problem | Solution |
|---------|----------|
| **Plugin doesn't appear in editor** | Verify the folder is at `YourProject/Plugins/Monolith/` and contains `Monolith.uplugin`. Check you're on UE 5.7+. |
| **MCP connection refused** | Make sure the editor is open. Check Output Log for port conflicts. Verify `.mcp.json` is in your project root. |
| **Index shows 0 assets** | Run `monolith_reindex` or restart the editor. Check Output Log for indexing errors. |
| **Source tools return empty results** | Engine source indexing is built-in — no Python required. Run `monolith_reindex` and wait for completion. If results are still empty, check Output Log for `LogMonolith` errors. For project C++ source coverage, see [[Engine Source Index]]. |
| **Claude can't find any tools** | Check `.mcp.json` has `"type": "http"` (Claude Code) or `"type": "streamableHttp"` (Cline/VS Code). Restart your AI tool after creating the file. |
| **Tools fail on first try** | Restart Claude Code to refresh the MCP connection. |
| **Port 9316 already in use** | Change the port in Editor Preferences > Plugins > Monolith, then update `.mcp.json` to match. |
| **Mac/Linux not working** | Windows only for now. Mac and Linux support is planned. |
| **"The following modules are missing or built with a different engine version"** | The precompiled DLLs don't match your engine version. C++ projects: rebuild. Blueprint-only projects: make sure you downloaded the release matching your exact UE version. |
| **Auto-updater says "Access is denied"** | Something is locking files in the plugin folder. Close VS Code/IDEs, or add the folder to Windows Defender exclusions. See [[Auto-Updater]]. |
| **Auto-updater shows "Editor still running"** | The editor process hasn't fully exited yet. The updater polls automatically — just wait. If it persists past 120 seconds, force-close `UnrealEditor.exe` in Task Manager. |
