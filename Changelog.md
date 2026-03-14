# Changelog

## [0.7.3] - 2026-03-15

Niagara HLSL module creation fully implemented, input exposure for CustomHlsl modules, dot validation, and numeric emitter index fallback. Total: 218 actions (Niagara: 47).

### Added

- **`create_module_from_hlsl`** — Create a reusable Niagara module script from HLSL source. Inputs defined in the signature are exposed as overridable pins and are settable via `set_module_input_value` after adding to a system. Works on CPU and GPU sim targets.
- **`create_function_from_hlsl`** — Create a Niagara function script from HLSL source. Same param schema; produces a Function-usage script (pure utility, no implicit particle attribute access).
- **Dot validation** — Both HLSL creation actions now reject input/output names containing dots with a clear error message. Dotted names break the HLSL tokenizer and produce misleading compiler errors.
- **Numeric emitter index fallback** — All actions that accept `emitter_name` now also accept a numeric string (e.g. `"0"`) as a fallback when no emitter matches by name.

### Fixed

- `create_module_from_hlsl` and `create_function_from_hlsl` were previously stubs returning a not-implemented error. Both are now fully functional using a custom graph-construction path that avoids the unexported Epic factory APIs.
- Module inputs defined in a CustomHlsl script's signature are now correctly exposed as overridable FunctionCall pins — `set_module_input_value` works on CustomHlsl modules the same as built-in modules.

---

## [0.7.1] - 2026-03-11

Niagara write testing: all 41 actions verified. 12 bugs found and fixed (4 crashes, 8 logic bugs), plus a major improvement to `get_module_inputs`.

### Fixed

- **CRASH:** `create_system_from_spec` — `GetAssetPath` infinite recursion (stack overflow)
- **CRASH:** `create_system` — raw `NewObject` without `InitializeSystem()` caused array OOB on `AddEmitterHandle`
- **CRASH:** `add_emitter` — emitter with no versions caused array OOB
- **CRASH:** `set_module_input_di` — assertion failure when pin already had links
- `set_module_input_di` — accepted nonexistent input names, non-DI types, and parsed config as string instead of JSON object
- `get_module_inputs` — only returned static switches. Now returns ALL input types via engine's `GetStackFunctionInputs` API
- `GetStackFunctionInputOverridePin` — now walks upstream to ParameterMapSet node for data input overrides
- `get_module_inputs` — stripped `Module.` prefix for consistency with write actions
- `batch_execute` — added 8 missing write ops to dispatch table
- `FindEmitterHandleIndex` — no longer auto-selects when a non-matching name is passed
- `set_module_input_value` / `set_curve_value` — added `BreakAllPinLinks()` guard for overriding bindings

---

## [0.7.0] - 2026-03-10

Animation Wave 2: 44 new actions across animation and PoseSearch, bringing the module from 23 to 67 actions and the plugin total to 177.

### Added

- **Curve Operations (7):** `get_curves`, `add_curve`, `remove_curve`, `set_curve_keys`, `get_curve_keys`, `rename_curve`, `get_curve_data`
- **Bone Track Inspection (3):** `get_bone_tracks`, `get_bone_track_data`, `get_animation_statistics`
- **Sync Markers (3):** `get_sync_markers`, `add_sync_marker`, `remove_sync_marker`
- **Root Motion (2):** `get_root_motion_info`, `extract_root_motion`
- **Compression (2):** `get_compression_settings`, `apply_compression`
- **BlendSpace Operations (5):** `get_blendspace_info`, `add_blendspace_sample`, `remove_blendspace_sample`, `set_blendspace_axis`, `get_blendspace_samples`
- **AnimBP Inspection (5):** `get_anim_blueprint_info`, `get_state_machines`, `get_state_info`, `get_transitions`, `get_anim_graph_nodes`
- **Montage Operations (5):** `get_montage_info`, `add_montage_section`, `delete_montage_section`, `set_montage_section_link`, `get_montage_slots`
- **Skeleton Operations (5):** `get_skeleton_info`, `add_virtual_bone`, `remove_virtual_bones`, `get_socket_info`, `add_socket`
- **Batch & Modifiers (2):** `batch_get_animation_info`, `run_animation_modifier`
- **PoseSearch (5):** `get_pose_search_schema`, `get_pose_search_database`, `add_database_sequence`, `remove_database_sequence`, `get_database_stats`

### Fixed

- `add_virtual_bone` — crash on non-existent source bone (array OOB)
- `set_notify_time/duration` — now works on AnimMontage (was AnimSequence-only)
- `delete_montage_section` — guard against deleting last remaining section
- `add_blendspace_sample` — descriptive error on skeleton mismatch
- `remove_virtual_bones` — no longer reports false success for missing bones

---

## [0.6.1] - 2026-03-10

MCP tool discovery fix — tools now register natively in Claude Code's ToolSearch.

### Fixed

- Tool names changed from dot notation to underscore (`material_query` not `material.query`)
- Protocol version negotiation echoes client's requested version

---

## [0.6.0] - 2026-03-10

Material Wave 2: 11 new write actions for full material CRUD coverage.

### Added

- `create_material`, `create_material_instance`, `set_material_property`, `delete_expression`
- `get_material_parameters`, `set_instance_parameter`, `recompile_material`, `duplicate_material`
- `get_compilation_stats`, `set_expression_property`, `connect_expressions`
- Material actions 14 → 25, total 122 → 133

### Fixed

- Auto-updater hot-swap no longer deletes Saved/ directory
- `build_material_graph` FindObject → FindFirstObject
- `disconnect_expression` missing material output pins

---

## [0.5.2] - 2026-03-10

36/36 read actions verified PASS. Per-action param schemas, new actions, major fixes.

### Added

- **Blueprint `get_graph_summary`** — lightweight graph overview (~10KB vs 172KB). Blueprint 5→6 actions
- **Niagara `list_emitters`** — emitter name, index, enabled, sim_target, renderer_count
- **Niagara `list_renderers`** — renderer class, index, enabled, material. Niagara 39→41 actions
- Per-action param schemas in `monolith_discover()` output — all actions are now self-documenting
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
