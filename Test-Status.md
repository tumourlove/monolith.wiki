# Test Status

Last updated: 2026-03-10 | Version: 0.5.2

Legend: **PASS** = Verified working | **UNTESTED** = Not yet verified | **SKIP** = Stub/unimplemented

**36/36 read actions PASS. 79+ write actions UNTESTED.**

---

## MonolithCore

| Action | Status | Notes |
|--------|--------|-------|
| `discover` | **PASS** | All 9 namespaces, 122 actions. Per-action param schemas included |
| `discover(namespace)` | **PASS** | All 8 namespaces, correct action counts |
| `status` | **PASS** | Version 0.5.2, port 9316, 122 actions, engine 5.7, project Leviathan |
| `update(check)` | **PASS** | Detected v0.5.0 from GitHub, showed update dialog with release notes |
| `update(install)` | **PASS** | Full end-to-end: download, stage, swap on exit. Retry loop handled Defender file locks. |
| `reindex` | **PASS** | Triggers successfully |

## MonolithBlueprint (6 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `list_graphs` | **PASS** | 700 bytes, 14 graphs. Clean overview with asset class, parent class |
| `get_graph_summary` | **PASS** | NEW in 0.5.2. 29KB for EventGraph (5.7x smaller than get_graph_data). Returns all graphs when graph_name empty |
| `get_graph_data` | **PASS** | 164KB full, 8KB with node_class_filter. Filter works well |
| `get_variables` | **PASS** | 8KB, 40 vars. CDO defaults confirmed populated (37/40 non-trivial) |
| `get_execution_flow` | **PASS** | 0.7-2KB. Two-pass FindEntryNode: prefers events/functions, skips comments |
| `search_nodes` | **PASS** | 3.5KB. Case-insensitive across all graphs |

## MonolithMaterial (14 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `get_all_expressions` | **PASS** | 8.7K chars, 43 expressions with class, position, params |
| `get_expression_details` | **PASS** | Full property dump with inputs, outputs, UE properties |
| `get_full_connection_graph` | **PASS** | 10K chars, 60 connections |
| `disconnect_expression` | UNTESTED | Write action |
| `build_material_graph` | UNTESTED | Write action |
| `begin_transaction` | UNTESTED | Write action |
| `end_transaction` | UNTESTED | Write action |
| `export_material_graph` | **PASS** | 44K default, 13K with include_properties=false (71% reduction) |
| `import_material_graph` | UNTESTED | Write action |
| `validate_material` | **PASS** | 0 false positive islands. Added MP_MaterialAttributes + 6 properties, MaterialAttributeLayers BFS seed |
| `render_preview` | **PASS** | Saves PNG to Saved/Monolith/previews/, 68KB at 256x256 |
| `get_thumbnail` | **PASS** | save_to_file=true returns path (164 chars vs 91K base64). Both modes work |
| `create_custom_hlsl_node` | UNTESTED | Write action |
| `get_layer_info` | **PASS** | Correctly rejects non-layer materials with clear error |

## MonolithAnimation (23 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `add_montage_section` | UNTESTED | Write action |
| `delete_montage_section` | UNTESTED | Write action |
| `set_section_next` | UNTESTED | Write action |
| `set_section_time` | UNTESTED | Write action |
| `add_blendspace_sample` | UNTESTED | Write action |
| `edit_blendspace_sample` | UNTESTED | Write action |
| `delete_blendspace_sample` | UNTESTED | Write action |
| `get_state_machines` | **PASS** | Clean names (no \n). from_type/to_type on transitions |
| `get_state_info` | **PASS** | Validates required params — clear error on empty machine_name |
| `get_transitions` | **PASS** | All from/to resolved. from_type/to_type distinguishes state vs conduit |
| `get_blend_nodes` | **PASS** | 6KB. 27 nodes with pin connections |
| `get_linked_layers` | **PASS** | Found self-layer correctly |
| `get_graphs` | **PASS** | 7KB. 66 graphs, clean names, node/anim_node/SM counts |
| `get_nodes` | **PASS** | 21KB unfiltered, 8KB with graph_name, 450B with class filter |
| `set_notify_time` | UNTESTED | Write action |
| `set_notify_duration` | UNTESTED | Write action |
| `set_bone_track_keys` | UNTESTED | Write action |
| `add_bone_track` | UNTESTED | Write action |
| `remove_bone_track` | UNTESTED | Write action. Fixed: uses RemoveBoneCurve per bone |
| `add_virtual_bone` | UNTESTED | Write action |
| `remove_virtual_bones` | UNTESTED | Write action |
| `get_skeleton_info` | **PASS** | 27KB. 262 bones + 12 virtual bones with parent chains |
| `get_skeletal_mesh_info` | **PASS** | 8KB. Materials, 181 morph targets, sockets, LODs |

## MonolithNiagara (41 actions)

| Action | Status | Notes |
|--------|--------|-------|
| `add_emitter` | UNTESTED | Write action |
| `remove_emitter` | UNTESTED | Write action |
| `duplicate_emitter` | UNTESTED | Write action |
| `set_emitter_enabled` | UNTESTED | Write action |
| `reorder_emitters` | UNTESTED | Write action. Fixed: PostEditChange + MarkPackageDirty |
| `set_emitter_property` | UNTESTED | Write action |
| `request_compile` | UNTESTED | Write action |
| `create_system` | UNTESTED | Write action |
| `get_ordered_modules` | **PASS** | Usage filter + shorthands ("spawn", "update"). No usage = all stages. Invalid = error with valid list |
| `get_module_inputs` | **PASS** | Real types (NiagaraBool, ENiagara_VelocityMode). No more Vector4f |
| `get_module_graph` | **PASS** | Full node graph with pins and links |
| `add_module` | UNTESTED | Write action |
| `remove_module` | UNTESTED | Write action |
| `move_module` | UNTESTED | Write action. Fixed: rewires stack-flow pins only |
| `set_module_enabled` | UNTESTED | Write action |
| `set_module_input_value` | UNTESTED | Write action |
| `set_module_input_binding` | UNTESTED | Write action |
| `set_module_input_di` | UNTESTED | Write action |
| `create_module_from_hlsl` | **SKIP** | Stub — Epic APIs not exported |
| `create_function_from_hlsl` | **SKIP** | Stub — Epic APIs not exported |
| `get_all_parameters` | **PASS** | Filtering: scope="User" (4 params), emitter="Sparks", combined |
| `get_user_parameters` | **PASS** | Clean, compact. 4 params |
| `get_parameter_value` | **PASS** | Both User.X and X formats work |
| `get_parameter_type` | **PASS** | Returns size, primitiveness, is_di, is_enum |
| `trace_parameter_binding` | **PASS** | Both User. prefix formats work |
| `add_user_parameter` | UNTESTED | Write action |
| `remove_user_parameter` | UNTESTED | Write action |
| `set_parameter_default` | UNTESTED | Write action |
| `set_curve_value` | UNTESTED | Write action |
| `add_renderer` | UNTESTED | Write action |
| `remove_renderer` | UNTESTED | Write action |
| `set_renderer_material` | UNTESTED | Write action |
| `set_renderer_property` | UNTESTED | Write action |
| `get_renderer_bindings` | **PASS** | Clean JSON: name/bound_to/type. No more raw struct dumps |
| `set_renderer_binding` | UNTESTED | Write action |
| `batch_execute` | UNTESTED | Write action |
| `create_system_from_spec` | UNTESTED | Write action |
| `list_emitters` | **PASS** | NEW in 0.5.1. 4 emitters with name, index, enabled, sim_target, renderer_count |
| `list_renderers` | **PASS** | NEW in 0.5.1. Renderer class, index, enabled, material |
| `get_di_functions` | **PASS** | Simple name "CurlNoise" works |
| `get_compiled_gpu_hlsl` | **PASS** | Auto-compiles system if HLSL not cached |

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

## MonolithSource (10 actions)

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
| Per-action param schemas | **PASS** | All 122 actions self-documenting via discover() |

---

## Summary

| Module | Total | PASS | UNTESTED | SKIP |
|--------|-------|------|----------|------|
| Core | 6 | 6 | 0 | 0 |
| Blueprint | 6 | 6 | 0 | 0 |
| Material | 14 | 7 | 7 | 0 |
| Animation | 23 | 10 | 13 | 0 |
| Niagara | 41 | 15 | 24 | 2 |
| Editor | 13 | 12 | 0 | 1 |
| Config | 6 | 6 | 0 | 0 |
| Project | 5 | 5 | 0 | 0 |
| Source | 10 | 10 | 0 | 0 |
| **Total** | **124** | **77** | **44** | **3** |

> **Note:** Read actions are 36/36 PASS. The 44 UNTESTED items are all write actions.
