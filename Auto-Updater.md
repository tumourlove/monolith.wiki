# Auto-Updater

Monolith includes a built-in auto-updater that checks GitHub Releases for new versions. **Off by default as of v0.14.6** — opt in via Editor Preferences > Plugins > Monolith > Auto Update Enabled.

## How It Works

1. **On editor startup** (5-second delay, only if opted in) — queries the GitHub API for the latest release
2. **Shows update dialog** — if a newer version is found, shows release notes and an Install button
3. **Downloads and verifies** — downloads the zip to `Saved/Monolith/Staging/` and verifies the SHA256 hash against the `Monolith-SHA256:` marker in the release notes. Mismatch aborts the install. Releases without a SHA256 marker log a warning and proceed without integrity check (legacy release fallback)
4. **Swaps on editor exit** — a detached batch script runs after the editor closes:
   - Polls `tasklist` until `UnrealEditor.exe` is gone
   - Asks for confirmation (Y/N)
   - Renames the old plugin folder to `Monolith_Backup`
   - Copies the new version into place
   - Preserves `.git/`, `.gitignore`, `.github/` for developer workflows
   - Cleans up backup and staging folders

## After Updating

- **C++ projects:** Rebuild your project before launching the editor (run UBT or build from your IDE)
- **Blueprint-only projects:** Launch the editor immediately — precompiled DLLs are included

## Windows File Lock Handling

The updater retries the folder rename up to 10 times with 3-second gaps. This handles transient file locks from Windows Defender, Search Indexer, and shell extensions that can briefly hold DLL handles after the editor exits.

If all retries fail, the script reports the error and suggests checking for processes locking the folder. Adding the plugin folder to Windows Defender exclusions eliminates this issue permanently:

```powershell
Add-MpPreference -ExclusionPath "D:\YourProject\Plugins\Monolith"
```

## Manual Check

Use the `monolith_update` MCP tool:
- `action: "check"` — compare local version against latest release
- `action: "install"` — download and stage an update

## Disabling

Toggle off in **Editor Preferences > Plugins > Monolith > Auto-Update**.

## Rollback

If the copy step fails, the updater automatically restores from the backup. Your original plugin folder is never deleted until the new version is fully copied and verified.
