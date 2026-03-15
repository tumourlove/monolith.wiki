# Test Status

Last updated: 2026-03-15 | Version: 0.8.0

Legend: **PASS** = Verified working | **UNTESTED** = Not yet verified | **SKIP** = Stub/unimplemented

**174/220 actions PASS. 40 new Blueprint write actions are UNTESTED (added in v0.7.3). 4 animation actions untested (no test assets). 1 Niagara action has known bug (`set_emitter_property`). 2 new source actions UNTESTED (v0.8.0). All other modules verified.**

---

## MonolithCore

| Action | Status | Notes |
|--------|--------|-------|
| `discover` | **PASS** | All 9 namespaces, 220 actions. Per-action param schemas included |
| `discover(namespace)` | **PASS** | All 9 namespaces, correct action counts |
| `status` | **PASS** | Version, port 9316, 220 actions, engine version, project name |
| `update(check)` | **PASS** | Detected v0.5.0 from GitHub, showed update dialog with release notes |
| `update(install)` | **PASS** | Full end-to-end: download, stage, swap on exit. Retry loop handled Defender file locks. |
| `reindex` | **PASS** | Triggers successfully |

## MonolithBlueprint (47 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `list_graphs` | **PASS** | 700 bytes, 14 graphs. Clean overview with asset class, parent class |
| `get_graph_summary` | **PASS** | NEW in 0.5.2. 29KB for EventGraph (5.7x smaller than get_graph_data). Returns all graphs when graph_name empty |
| `get_graph_data` | **PASS** | 164KB full, 8KB with node_class_filter. Filter works well |
| `get_variables` | **PASS** | 8KB, 40 vars. CDO defaults confirmed populated (37/40 non-trivial) |
| `get_execution_flow` | **PASS** | 0.7-2KB. Two-pass FindEntryNode: prefers events/functions, skips comments |
| `search_nodes` | **PASS** | 3.5KB. Case-insensitive across all graphs |
| `get_cdo_properties` | UNTESTED | New in v0.8.0 (NRG-Nad PR #5) |

## MonolithMaterial (25 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `get_all_expressions` | **PASS** | 8.7K chars, 43 expressions with class, position, params |
| `get_expression_details` | **PASS** | Full property dump with inputs, outputs, UE properties |
| `get_full_connection_graph` | **PASS** | 10K chars, 60 connections |
| `disconnect_expression` | **PASS** | Disconnects material output pins (expr→material property + expr→expr). Tested on Metallic output |
| `build_material_graph` | **PASS** | FindObject→FindFirstObject fix. Short class names work. Tested: 2 nodes + 2 outputs |
| `begin_transaction` | **PASS** | Returns transaction name + status "begun" |
| `end_transaction` | **PASS** | Returns status "ended". Closes transaction cleanly |
| `export_material_graph` | **PASS** | 44K default, 13K with include_properties=false (71% reduction) |
| `import_material_graph` | **PASS** | Both modes: "overwrite" (4 nodes, 3 connections round-trip) and "merge" (adds without clearing) |
| `validate_material` | **PASS** | 0 false positive islands. Added MP_MaterialAttributes + 6 properties, MaterialAttributeLayers BFS seed |
| `render_preview` | **PASS** | Saves PNG to Saved/Monolith/previews/, 68KB at 256x256 |
| `get_thumbnail` | **PASS** | save_to_file=true returns path (164 chars vs 91K base64). Both modes work |
| `create_custom_hlsl_node` | **PASS** | 2 inputs (Time, Speed), output_type Float1, HLSL code, position. Returns expression_name |
| `get_layer_info` | **PASS** | Correctly rejects non-layer materials with clear error |
| `create_material` | **PASS** | Created /Game/Test/M_MonolithTest with Opaque/DefaultLit/Surface defaults |
| `create_material_instance` | **PASS** | Created MIC from test material parent |
| `set_material_property` | **PASS** | Changed blend_mode to Masked |
| `delete_expression` | **PASS** | Deleted custom HLSL expression by name |
| `get_material_parameters` | **PASS** | Returns scalar/vector/texture/static_switch arrays with values |
| `set_instance_parameter` | **PASS** | Set scalar parameter on MIC. Supports scalar, vector, texture, static switch |
| `recompile_material` | **PASS** | Forced recompile via UMaterialEditingLibrary |
| `duplicate_material` | **PASS** | Duplicated material to new asset path |
| `get_compilation_stats` | **PASS** | Returns sampler count, texture estimates, expression count |
| `set_expression_property` | **PASS** | Set DefaultValue on scalar param, verified via get_expression_details |
| `connect_expressions` | **PASS** | Wired expr-to-expr and expr-to-material-property |

## MonolithAnimation (67 actions: 62 animation + 5 PoseSearch)

| Action | Status | Notes |
|--------|--------|-------|
| `add_montage_section` | **PASS** | Created "TestSection_Monolith" at index 1, time 0.5 |
| `delete_montage_section` | **PASS** | Deletes by index. Guards against deleting last section |
| `set_section_next` | **PASS** | Linked TestSection_Monolith → Default |
| `set_section_time` | **PASS** | Moved section time to 0.3 |
| `add_blendspace_sample` | **PASS** | Added sample at (99,99). Skeleton mismatch returns descriptive error |
| `edit_blendspace_sample` | **PASS** | Moved sample from (99,99) to (88,88) |
| `delete_blendspace_sample` | **PASS** | Invalid index returns descriptive error |
| `get_state_machines` | **PASS** | Clean names (no \n). from_type/to_type on transitions |
| `get_state_info` | **PASS** | Validates required params — clear error on empty machine_name |
| `get_transitions` | **PASS** | All from/to resolved. from_type/to_type distinguishes state vs conduit |
| `get_blend_nodes` | **PASS** | 6KB. 27 nodes with pin connections |
| `get_linked_layers` | **PASS** | Found self-layer correctly |
| `get_graphs` | **PASS** | 7KB. 66 graphs, clean names, node/anim_node/SM counts |
| `get_nodes` | **PASS** | 21KB unfiltered, 8KB with graph_name, 450B with class filter |
| `set_notify_time` | **PASS** | UAnimSequenceBase fix — montages now accepted. Tested on A_UE4_FP_Sprint |
| `set_notify_duration` | **PASS** | Same fix. Error message includes (total: N) |
| `set_bone_track_keys` | **PASS** | 2 keys written (position/rotation/scale arrays) |
| `add_bone_track` | **PASS** | Added "root" track successfully |
| `remove_bone_track` | **PASS** | Non-existent bone returns removed_count=0 gracefully |
| `add_virtual_bone` | **PASS** | Validates source/target bones exist. Previously crashed editor |
| `remove_virtual_bones` | **PASS** | Returns error for non-existent bone names |
| `get_skeleton_info` | **PASS** | 27KB. 262 bones + 12 virtual bones with parent chains |
| `get_skeletal_mesh_info` | **PASS** | 8KB. Materials, 181 morph targets, sockets, LODs |
| `get_sequence_info` | **PASS** | Duration, frames, sample rate, root motion, additive, compression |
| `get_sequence_notifies` | **PASS** | All notifies with name, time, duration, class, track |
| `get_bone_track_keys` | **PASS** | Position/rotation/scale key arrays |
| `get_sequence_curves` | **PASS** | Float/transform curves with key counts |
| `get_montage_info` | **PASS** | Sections, slots, blend in/out, rate scale |
| `get_blend_space_info` | **PASS** | Samples + axis config (min/max/name/grid) |
| `get_skeleton_sockets` | **PASS** | Socket name, bone, location/rotation/scale |
| `get_abp_info` | **PASS** | Skeleton, parent class, state machines, graphs, variables |
| `add_notify` | **PASS** | Added PlaySound at t=0.01s. Validates time range |
| `add_notify_state` | **PASS** | Creates state notify with duration |
| `remove_notify` | **PASS** | Removes by index, returns remaining count |
| `set_notify_track` | **PASS** | Moves notify to different track |
| `list_curves` | **PASS** | Full CRUD cycle verified |
| `add_curve` | **PASS** | Added float curve via IAnimationDataController |
| `remove_curve` | **PASS** | Removed test curve cleanly |
| `set_curve_keys` | **PASS** | Set 3 keys. Param is keys_json (string) |
| `get_curve_keys` | **PASS** | Returns time/value/interp_mode per key |
| `add_socket` | **PASS** | Created socket on hand_r. Full CRUD cycle verified |
| `remove_socket` | **PASS** | Removed test socket cleanly |
| `set_socket_transform` | **PASS** | Updated location and rotation |
| `get_skeleton_curves` | **PASS** | 15 curves on Manny skeleton |
| `set_blend_space_axis` | **PASS** | Changed X axis min/max, verified, restored |
| `set_root_motion_settings` | **PASS** | Toggled root motion on/off |
| `create_sequence` | **PASS** | Created asset with skeleton. Bad skeleton returns error |
| `duplicate_sequence` | **PASS** | Duplicated idle loop |
| `create_montage` | **PASS** | Created with Default section + DefaultSlot |
| `set_montage_blend` | **PASS** | Set blend_in=0.5, blend_out=0.3 |
| `add_montage_slot` | **PASS** | Added UpperBody slot. Duplicate name returns error |
| `set_montage_slot` | **PASS** | Renamed slot by index |
| `apply_anim_modifier` | **PASS** | Applied AnimationModifier base class |
| `list_anim_modifiers` | **PASS** | Found BP_CopyCurves_C on Idle_Loop |
| `get_composite_info` | **PASS** | Returns clear error on non-composite |
| `add_composite_segment` | UNTESTED | No AnimComposite assets in project |
| `remove_composite_segment` | UNTESTED | No AnimComposite assets in project |
| `get_pose_search_schema` | **PASS** | sample_rate 30, 2 channels, schema_cardinality 34 |
| `get_pose_search_database` | **PASS** | 2 sequences, schema ref, enabled/sampling data |
| `add_database_sequence` | UNTESTED | Would need safe test database |
| `remove_database_sequence` | UNTESTED | Would need safe test database |
| `get_database_stats` | **PASS** | 368 poses, PCAKDTree mode, is_valid=true |

## MonolithNiagara (47 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `add_emitter` | **PASS** | Requires valid NiagaraEmitter asset path. Returns handle_id |
| `remove_emitter` | **PASS** | Removes by handle ID or name |
| `duplicate_emitter` | **PASS** | Duplicates with all settings (sim_target, renderers) |
| `set_emitter_enabled` | **PASS** | Enable/disable/re-enable cycle verified |
| `reorder_emitters` | **PASS** | Param is `order`. Verified reorder + restore |
| `set_emitter_property` | **BUG** | Bare JSON primitives fail UE's `FJsonSerializer::Deserialize`. Workaround: use object-wrapped values |
| `request_compile` | **PASS** | Triggers system recompile |
| `create_system` | **PASS** | Creates empty system at `save_path` |
| `get_ordered_modules` | **PASS** | Usage filter + shorthands ("spawn", "update"). Invalid = error with valid list |
| `get_module_inputs` | **PASS** | All input types: floats, vectors, colors, DIs, enums, bools, positions, quaternions |
| `get_module_graph` | **PASS** | Full node graph with pins and links |
| `add_module` | **PASS** | Pre-call graph validation. Adds to specified stage |
| `remove_module` | **PASS** | Splice via ParameterMap pins |
| `move_module` | **PASS** | Remove+re-add strategy via ParameterMap pins |
| `set_module_enabled` | **PASS** | Enables/disables module in stack |
| `set_module_input_value` | **PASS** | Sets literal values. BreakAllPinLinks guard for bound inputs |
| `set_module_input_binding` | **PASS** | Binds inputs to parameters. Static switch guard. Accepts short names |
| `set_module_input_di` | **PASS** | Validates input exists and is DI type. Full input enumeration via engine API |
| `create_module_from_hlsl` | **PASS** | Creates .niagaraFunction asset. Inputs overridable via set_module_input_value. Dot validation rejects dotted I/O names with clear error |
| `create_function_from_hlsl` | **PASS** | Creates function-usage .niagaraFunction asset. Same param schema and HLSL body rules as create_module_from_hlsl |
| `get_all_parameters` | **PASS** | Filtering: scope, emitter, combined |
| `get_user_parameters` | **PASS** | Clean, compact output |
| `get_parameter_value` | **PASS** | Both User.X and X formats work |
| `get_parameter_type` | **PASS** | Returns size, primitiveness, is_di, is_enum |
| `trace_parameter_binding` | **PASS** | Both prefix formats work |
| `add_user_parameter` | **PASS** | Fallback param names + empty-name guard |
| `remove_user_parameter` | **PASS** | Case-insensitive comparison |
| `set_parameter_default` | **PASS** | Case-insensitive comparison |
| `set_curve_value` | **PASS** | All 3 DI curve types: float, color, vector2D |
| `add_renderer` | **PASS** | Rejects abstract base class |
| `remove_renderer` | **PASS** | Removes by index |
| `set_renderer_material` | **PASS** | Sets material on renderer |
| `set_renderer_property` | **PASS** | Sets property by name |
| `get_renderer_bindings` | **PASS** | Clean JSON: name/bound_to/type |
| `set_renderer_binding` | **PASS** | Binds renderer properties to parameters |
| `batch_execute` | **PASS** | All 23 write ops in dispatch table. Per-op results array |
| `create_system_from_spec` | **PASS** | Creates system with emitters from spec JSON. Validates emitter paths |
| `list_emitters` | **PASS** | Name, index, enabled, sim_target, renderer_count |
| `list_renderers` | **PASS** | Renderer class, index, enabled, material |
| `list_module_scripts` | **PASS** | Keyword search across available Niagara module scripts |
| `list_renderer_properties` | **PASS** | Editable properties on a renderer by emitter + renderer index |
| `set_system_property` | **PASS** | WarmupTime, bDeterminism, bFixedTickDelta, RandomSeed, MaxPoolSize. Snake_case aliases supported |
| `set_static_switch_value` | **PASS** | Bool, enum (by value name), or int static switch inputs on modules |
| `get_di_functions` | **PASS** | Simple name lookup works |
| `get_compiled_gpu_hlsl` | **PASS** | Auto-compiles if HLSL not cached |

## MonolithEditor (13 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `trigger_build` | **SKIP** | Not tested to avoid disruption |
| `live_compile` | **PASS** | Compiled 3 modules |
| `get_build_errors` | **PASS** | error_count + warning list |
| `get_build_status` | **PASS** | Live coding status fields |
| `get_build_summary` | **PASS** | Summary with counts |
| `search_build_output` | **PASS** | Pattern search works |
| `get_recent_logs` | **PASS** | Default 100, max/count params work |
| `search_logs` | **PASS** | Pattern, category, verbosity filters |
| `tail_log` | **PASS** | Returns 50 formatted lines |
| `get_log_categories` | **PASS** | 134 categories |
| `get_log_stats` | **PASS** | Total/fatal/error/warning/log/verbose counts |
| `get_compile_output` | **PASS** | Structured compile report |
| `get_crash_context` | **PASS** | Returns recent_errors |

## MonolithConfig (6 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `resolve_setting` | **PASS** | Engine/Game/Input categories |
| `explain_setting` | **PASS** | Convenience + explicit modes, layer breakdown |
| `diff_from_default` | **PASS** | Section filter, change_type |
| `search_config` | **PASS** | Category filter works |
| `get_section` | **PASS** | Category resolution works |
| `get_config_files` | **PASS** | 38 files, 3 hierarchy levels |

## MonolithIndex / Project (5 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `search` | **PASS** | FTS5 ranking, match highlighting, default limit 50 |
| `find_references` | **PASS** | Bidirectional deps/referencers |
| `find_by_type` | **PASS** | 5 types tested, pagination works |
| `get_stats` | **PASS** | 11 tables, 9,571 assets, 80,991 nodes |
| `get_asset_details` | **PASS** | Deep data: nodes, vars, refs |

## MonolithSource (11 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `read_source` | **PASS** | Full source, 137K chars for AActor |
| `read_source` (members_only) | **PASS** | Members with bodies omitted |
| `find_references` | **PASS** | 50+ type references |
| `find_callers` | **PASS** | 50+ callers with file/line info |
| `find_callees` | **PASS** | Call graph with function names |
| `search_source` | **PASS** | Symbol + source line matches |
| `get_class_hierarchy` | **PASS** | 62K definitions, 37K inheritance links |
| `get_module_info` | **PASS** | Path, type, file count, key classes |
| `get_symbol_context` | **PASS** | Implementation + 20 lines context |
| `read_file` | **PASS** | Relative path suffix matching |
| `trigger_project_reindex` | UNTESTED | New in v0.8.0 — incremental project C++ re-index |

---

## Integration Tests

| Test | Status | Notes |
|------|--------|-------|
| Plugin loads without errors | **PASS** | No LogMonolith errors on startup |
| MCP server starts on configured port | **PASS** | tools/list returns 12 tools |
| All 9 modules register actions | **PASS** | discover returns all 9 namespaces |
| Project auto-indexes on first launch | **PASS** | Fixed 0.5.1: deferred to OnFilesLoaded, indexes 9,560+ assets |
| Stateless server | **PASS** | No session tracking |
| Cross-platform update extraction | **PASS** | Windows verified, macOS/Linux untested |
| Hot-swap plugin on editor exit | **PASS** | v0.4.0→v0.5.0 full cycle |
| editor.live_compile | **PASS** | Compiled 3 modules via MCP |
| Per-action param schemas | **PASS** | All 220 actions self-documenting via discover() |

---

## Summary

| Module | Total | PASS | UNTESTED | BUG | SKIP |
|--------|-------|------|----------|-----|------|
| Core | 6 | 6 | 0 | 0 | 0 |
| Blueprint | 47 | 6 | 41 | 0 | 0 |
| Material | 25 | 25 | 0 | 0 | 0 |
| Animation | 67 | 63 | 4 | 0 | 0 |
| Niagara | 47 | 46 | 0 | 1 | 0 |
| Editor | 13 | 12 | 0 | 0 | 1 |
| Config | 6 | 6 | 0 | 0 | 0 |
| Project | 5 | 5 | 0 | 0 | 0 |
| Source | 11 | 10 | 1 | 0 | 0 |
| **Total** | **220** | **179** | **46** | **1** | **1** |

> **Note:** 41 UNTESTED Blueprint write/inspect actions (40 write from v0.7.3 + `get_cdo_properties` from v0.8.0). 4 UNTESTED animation actions are composite/PoseSearch write actions (no safe test assets). 1 UNTESTED source action (`trigger_project_reindex`, new in v0.8.0). 1 Niagara BUG (`set_emitter_property` — bare JSON primitive parsing). 1 Editor SKIP (`trigger_build`).
