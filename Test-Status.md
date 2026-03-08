# Test Status

Last updated: 2026-03-08

Legend: **PASS** = Verified working | **IN PROGRESS** = Not yet verified | **SKIP** = Stub/unimplemented

---

## MonolithCore

| Action | Status | Notes |
|--------|--------|-------|
| `discover` | **PASS** | All 9 namespaces, 119 actions |
| `discover(namespace)` | **PASS** | All 8 namespaces, correct action counts |
| `status` | **PASS** | Version, port, action count, engine info |
| `update(check)` | **PASS** | Detected v0.5.0 from GitHub, showed update dialog with release notes |
| `update(install)` | **PASS** | Full end-to-end: download, stage, swap on exit. Retry loop handled Defender file locks. |
| `reindex` | **PASS** | Triggers successfully |

## MonolithBlueprint

| Action | Status | Notes |
|--------|--------|-------|
| `list_graphs` | IN PROGRESS | |
| `get_graph_data` | IN PROGRESS | |
| `get_variables` | IN PROGRESS | |
| `get_execution_flow` | IN PROGRESS | |
| `search_nodes` | IN PROGRESS | |

## MonolithMaterial

| Action | Status | Notes |
|--------|--------|-------|
| `get_all_expressions` | IN PROGRESS | |
| `get_expression_details` | IN PROGRESS | |
| `get_full_connection_graph` | IN PROGRESS | |
| `disconnect_expression` | IN PROGRESS | |
| `build_material_graph` | IN PROGRESS | |
| `begin_transaction` | IN PROGRESS | |
| `end_transaction` | IN PROGRESS | |
| `export_material_graph` | IN PROGRESS | |
| `import_material_graph` | IN PROGRESS | |
| `validate_material` | IN PROGRESS | |
| `render_preview` | IN PROGRESS | |
| `get_thumbnail` | IN PROGRESS | |
| `create_custom_hlsl_node` | IN PROGRESS | |
| `get_layer_info` | IN PROGRESS | |

## MonolithAnimation

| Action | Status | Notes |
|--------|--------|-------|
| `add_montage_section` | IN PROGRESS | |
| `delete_montage_section` | IN PROGRESS | |
| `set_section_next` | IN PROGRESS | |
| `set_section_time` | IN PROGRESS | |
| `add_blendspace_sample` | IN PROGRESS | |
| `edit_blendspace_sample` | IN PROGRESS | |
| `delete_blendspace_sample` | IN PROGRESS | |
| `get_state_machines` | IN PROGRESS | |
| `get_state_info` | IN PROGRESS | |
| `get_transitions` | IN PROGRESS | |
| `get_blend_nodes` | IN PROGRESS | |
| `get_linked_layers` | IN PROGRESS | |
| `get_graphs` | IN PROGRESS | |
| `get_nodes` | IN PROGRESS | |
| `set_notify_time` | IN PROGRESS | |
| `set_notify_duration` | IN PROGRESS | |
| `set_bone_track_keys` | IN PROGRESS | |
| `add_bone_track` | IN PROGRESS | |
| `remove_bone_track` | IN PROGRESS | Fixed: uses RemoveBoneCurve per bone |
| `add_virtual_bone` | IN PROGRESS | |
| `remove_virtual_bones` | IN PROGRESS | |
| `get_skeleton_info` | IN PROGRESS | |
| `get_skeletal_mesh_info` | IN PROGRESS | |

## MonolithNiagara

| Action | Status | Notes |
|--------|--------|-------|
| `add_emitter` | IN PROGRESS | |
| `remove_emitter` | IN PROGRESS | |
| `duplicate_emitter` | IN PROGRESS | |
| `set_emitter_enabled` | IN PROGRESS | |
| `reorder_emitters` | IN PROGRESS | Fixed: PostEditChange + MarkPackageDirty |
| `set_emitter_property` | IN PROGRESS | |
| `request_compile` | IN PROGRESS | |
| `create_system` | IN PROGRESS | |
| `get_ordered_modules` | IN PROGRESS | |
| `get_module_inputs` | IN PROGRESS | |
| `get_module_graph` | IN PROGRESS | |
| `add_module` | IN PROGRESS | |
| `remove_module` | IN PROGRESS | |
| `move_module` | IN PROGRESS | Fixed: rewires stack-flow pins only |
| `set_module_enabled` | IN PROGRESS | |
| `set_module_input_value` | IN PROGRESS | |
| `set_module_input_binding` | IN PROGRESS | |
| `set_module_input_di` | IN PROGRESS | |
| `create_module_from_hlsl` | **SKIP** | Stub |
| `create_function_from_hlsl` | **SKIP** | Stub |
| `get_all_parameters` | IN PROGRESS | |
| `get_user_parameters` | IN PROGRESS | |
| `get_parameter_value` | IN PROGRESS | |
| `get_parameter_type` | IN PROGRESS | |
| `trace_parameter_binding` | IN PROGRESS | |
| `add_user_parameter` | IN PROGRESS | |
| `remove_user_parameter` | IN PROGRESS | |
| `set_parameter_default` | IN PROGRESS | |
| `set_curve_value` | IN PROGRESS | |
| `add_renderer` | IN PROGRESS | |
| `remove_renderer` | IN PROGRESS | |
| `set_renderer_material` | IN PROGRESS | |
| `set_renderer_property` | IN PROGRESS | |
| `get_renderer_bindings` | IN PROGRESS | |
| `set_renderer_binding` | IN PROGRESS | |
| `batch_execute` | IN PROGRESS | |
| `create_system_from_spec` | IN PROGRESS | |
| `get_di_functions` | IN PROGRESS | |
| `get_compiled_gpu_hlsl` | IN PROGRESS | |

## MonolithEditor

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

## MonolithConfig

| Action | Status | Notes |
|--------|--------|-------|
| `resolve_setting` | **PASS** | Engine/Game/Input categories |
| `explain_setting` | **PASS** | Convenience + explicit modes, layer breakdown |
| `diff_from_default` | **PASS** | Section filter, change_type |
| `search_config` | **PASS** | Category filter works |
| `get_section` | **PASS** | Category resolution works |
| `get_config_files` | **PASS** | 38 files, 3 hierarchy levels |

## MonolithIndex / Project

| Action | Status | Notes |
|--------|--------|-------|
| `search` | **PASS** | FTS5 ranking, match highlighting |
| `find_references` | **PASS** | Bidirectional deps/referencers |
| `find_by_type` | **PASS** | 5 types tested, pagination works |
| `get_stats` | **PASS** | 11 tables, ~211K data points |
| `get_asset_details` | **PASS** | Deep data: nodes, vars, refs |

## MonolithSource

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
| Stateless server | **PASS** | No session tracking |
| Cross-platform update extraction | **PASS** | Windows verified, macOS/Linux untested |
| Hot-swap plugin on editor exit | **PASS** | v0.4.0→v0.5.0 full cycle |
| editor.live_compile | **PASS** | Compiled 3 modules via MCP |
| Project auto-indexes on first launch | IN PROGRESS | |
| CORS headers present | IN PROGRESS | |
| Batch JSON-RPC requests | IN PROGRESS | |
| Invalid JSON handling | IN PROGRESS | |
| Unknown method handling | IN PROGRESS | |
| Undo/redo after write operations | IN PROGRESS | |
| Module enable toggles functional | IN PROGRESS | |
| Incremental indexing | IN PROGRESS | |
| Deep asset indexing (game-thread) | IN PROGRESS | |
| 10 new indexers register | IN PROGRESS | |

---

## Summary

| Module | Total | PASS | IN PROGRESS | SKIP |
|--------|-------|------|-------------|------|
| Core | 6 | 6 | 0 | 0 |
| Blueprint | 5 | 0 | 5 | 0 |
| Material | 14 | 0 | 14 | 0 |
| Animation | 23 | 0 | 23 | 0 |
| Niagara | 39 | 0 | 37 | 2 |
| Editor | 13 | 12 | 0 | 1 |
| Config | 6 | 6 | 0 | 0 |
| Project | 5 | 5 | 0 | 0 |
| Source | 10 | 10 | 0 | 0 |
| **Total** | **121** | **39** | **79** | **3** |
