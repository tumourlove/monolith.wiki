# Changelog

## [0.5.2] - 2026-03-10

36/36 read actions verified PASS. Per-action param schemas, new actions, major fixes.

### Added

- **Blueprint `get_graph_summary`** — lightweight graph overview (~10KB vs 172KB). Blueprint 5→6 actions
- **Niagara `list_emitters`** — emitter name, index, enabled, sim_target, renderer_count
- **Niagara `list_renderers`** — renderer class, index, enabled, material. Niagara 39→41 actions
- Per-action param schemas in `monolith.discover()` output — all 122 actions are now self-documenting
- Blueprint `get_graph_data` accepts optional `node_class_filter` param
- Blueprint `get_execution_flow` two-pass entry node search (events before comments)
- Material `export_material_graph` accepts `include_properties` and `include_positions` params
- Material `get_thumbnail` accepts `save_to_file` param
- Niagara `get_all_parameters` accepts optional `emitter` and `scope` filters
- Animation `get_nodes` accepts optional `graph_name` filter
- Animation `get_transitions` includes `from_type`/`to_type` fields (state vs conduit)

### Fixed

- **Project Indexer** — auto-index deferred to `OnFilesLoaded()` (was only indexing 193/9560 assets)
- **Material `validate_material`** — added 7 missing material properties + MaterialAttributeLayers BFS seed (0 false positive islands, was 43)
- **Blueprint `get_variables`** — CDO default values now populated (was always empty)
- **Niagara `get_module_inputs`** — real types via PinToTypeDefinition (no more Vector4f)
- **Niagara `get_renderer_bindings`** — clean JSON output instead of raw UE struct dumps
- **Niagara `get_ordered_modules`** — usage filter with shorthands, error on invalid values
- **Niagara `trace_parameter_binding`** — User. prefix OR fallback
- **Niagara `get_di_functions`** — reversed class name pattern
- **Niagara `batch_execute`** — 3 op name mismatches fixed, old names kept as aliases
- **Animation `get_transitions`** — conduit nodes resolved via UAnimStateNodeBase cast
- **Animation state machines** — `\n` stripped from names, exact matching instead of fuzzy
- **Animation `get_state_info`** — validates required params
- All Niagara actions accept `asset_path` (with `system_path` backward compat)
- Niagara `User.` prefix stripped transparently in 4 param actions
- Niagara `get_compiled_gpu_hlsl` auto-compiles system if HLSL not cached
- Indexer `bIsIndexing` reset in Deinitialize, sanity check <500 assets skips last_full_index
- Index DB changed from WAL to DELETE journal mode

---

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
