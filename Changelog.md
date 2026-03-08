# Changelog

## [0.5.0] - 2026-03-08

Auto-updater rewrite — fixes all swap script failures on Windows.

### Fixed

- Swap script now polls `tasklist` for `UnrealEditor.exe` instead of a cosmetic 10-second countdown
- `errorlevel` check after retry rename was unreachable due to cmd.exe resetting `%ERRORLEVEL%`
- Launcher script now uses outer-double-quote trick for `cmd /c` paths with spaces
- Switched from `ren` to `move` for full path support
- Retry now cleans stale backup before re-attempting rename
- Rollback on failed xcopy now removes partial destination before restoring backup
- Added `/h` flag to primary xcopy to include hidden-attribute files
- Enabled `DelayedExpansion` for correct variable expansion inside `if` blocks

### Added

- `Scripts/make_release.ps1` — release zip builder that sets `"Installed": true` for Blueprint-only compatibility
- Conditional post-update message for C++ vs Blueprint-only users

---

## [0.2.0] - 2026-03-08

Source indexer overhaul and auto-updater improvements.

### Fixed

- UE macros (UCLASS, ENGINE_API, GENERATED_BODY) now stripped before tree-sitter parsing
- Class definitions increased from ~0 to 62,059; inheritance links from ~0 to 37,010
- `read_source members_only` now returns class members correctly
- `get_class_hierarchy` ancestor traversal now works
- `get_class_hierarchy` accepts both `symbol` and `class_name` params

### Added

- UE macro preprocessor with balanced-paren stripping
- `--clean` flag for source indexer
- Release notes in update notification and Output Log

---

## [0.1.0] - 2026-03-07

Initial beta release. One plugin, 9 domains, 119 actions.

### Added

- Embedded Streamable HTTP MCP server with JSON-RPC 2.0
- Namespace dispatch pattern (~14 tools instead of ~119)
- 9 domain modules: Core, Blueprint, Material, Animation, Niagara, Editor, Config, Index, Source
- SQLite FTS5 project indexer with 14 asset indexers
- Python tree-sitter engine source indexer
- Auto-updater via GitHub Releases
- 9 Claude Code skills
- Plugin settings via UDeveloperSettings

### Fixed (post-release)

- HTTP body null-termination, Niagara graph traversal crash, emitter lookup failures
- Source DB WAL lock contention, SQL schema creation, asset loading crash
- 8 additional bug fixes across animation, editor, config, and source modules
- Session tracking removed (fully stateless), first-call failures fixed
