# Tool Reference

Monolith exposes ~14 namespace tools instead of 122 individual tools. Call `monolith.discover()` to list available actions (with per-action param schemas), then use `{namespace}.query(action, params)` to invoke them.

## Namespace Overview

| Namespace | Tool | Actions | Description |
|-----------|------|---------|-------------|
| `monolith` | `monolith_discover` | — | List available actions per namespace (includes param schemas) |
| `monolith` | `monolith_status` | — | Server health, version, index status |
| `monolith` | `monolith_reindex` | — | Trigger full project re-index |
| `monolith` | `monolith_update` | — | Check or install updates |
| `blueprint` | `blueprint.query` | 6 | Graph topology, variables, execution flow, node search |
| `material` | `material.query` | 14 | Inspection, editing, graph building, previews, validation |
| `animation` | `animation.query` | 23 | Montages, blend spaces, ABPs, skeletons, bone tracks |
| `niagara` | `niagara.query` | 41 | Systems, emitters, modules, parameters, renderers, HLSL |
| `editor` | `editor.query` | 13 | Build triggers, error logs, compile output, crash context |
| `config` | `config.query` | 6 | INI resolution, explain, diff, search |
| `project` | `project.query` | 5 | Deep project search — FTS5 across all indexed assets |
| `source` | `source.query` | 10 | Engine source lookup, call graphs, class hierarchy |

---

## MonolithCore (4 actions)

| Action | Description |
|--------|-------------|
| `discover` | List all namespaces and their actions (with param schemas) |
| `discover(namespace)` | List actions for a specific namespace |
| `status` | Server health, version, action count, engine info |
| `update(check/install)` | Check for or install updates from GitHub Releases |
| `reindex` | Trigger full project re-index |

## MonolithBlueprint (6 actions)

| Action | Description |
|--------|-------------|
| `list_graphs` | Event graphs, function graphs, macros |
| `get_graph_summary` | Lightweight graph overview — id/class/title + exec connections only (~10KB vs 172KB full) |
| `get_graph_data` | Full graph topology with pin serialization. Optional `node_class_filter` param |
| `get_variables` | Variables with types, containers, replication flags, CDO default values |
| `get_execution_flow` | Execution trace through branching nodes |
| `search_nodes` | Case-insensitive node search |

## MonolithMaterial (14 actions)

| Action | Description |
|--------|-------------|
| `get_all_expressions` | All expression nodes in a material |
| `get_expression_details` | Detailed info for a specific expression |
| `get_full_connection_graph` | All wire connections |
| `disconnect_expression` | Disconnect input or output |
| `build_material_graph` | Build a complete material from JSON spec |
| `begin_transaction` / `end_transaction` | Undo-friendly transactions |
| `export_material_graph` | JSON export. Optional `include_properties`, `include_positions` params |
| `import_material_graph` | JSON import with "overwrite" or "merge" modes |
| `validate_material` | Check for islands, broken refs, duplicate params |
| `render_preview` | PNG preview to disk |
| `get_thumbnail` | Base64 PNG or save to file (`save_to_file` param) |
| `create_custom_hlsl_node` | Custom HLSL expression with inputs/outputs |
| `get_layer_info` | Material Layer and Blend info |

## MonolithAnimation (23 actions)

| Action | Description |
|--------|-------------|
| `add/delete/set_section_*` | Montage section management |
| `add/edit/delete_blendspace_sample` | Blend space sample points |
| `get_state_machines` / `get_state_info` / `get_transitions` | ABP state machine inspection (conduit support, from_type/to_type) |
| `get_blend_nodes` / `get_linked_layers` / `get_graphs` / `get_nodes` | ABP graph reading. `get_nodes` accepts optional `graph_name` filter |
| `set_notify_time` / `set_notify_duration` | Animation notify editing |
| `add/remove_bone_track` / `set_bone_track_keys` | Bone track editing |
| `add/remove_virtual_bones` | Virtual bone management |
| `get_skeleton_info` / `get_skeletal_mesh_info` | Skeleton and mesh inspection |

## MonolithNiagara (41 actions)

| Action | Description |
|--------|-------------|
| `list_emitters` | List all emitters with name, index, enabled, sim_target, renderer_count |
| `list_renderers` | List renderers on an emitter with class, index, enabled, material |
| `add/remove/duplicate/reorder_emitter(s)` | Emitter management |
| `set_emitter_enabled` / `set_emitter_property` | Emitter configuration |
| `create_system` / `request_compile` | System creation and compilation |
| `get_ordered_modules` | Module stack. Usage filter with shorthands ("spawn", "update") |
| `add/remove/move_module` | Module stack operations |
| `get_module_inputs` / `get_module_graph` | Module inspection with real types (no more Vector4f) |
| `set_module_input_value` / `set_module_input_binding` / `set_module_input_di` | Module input configuration |
| `get_all_parameters` / `get_user_parameters` | Parameter listing with optional `emitter`/`scope` filters |
| `get_parameter_value` / `get_parameter_type` / `trace_parameter_binding` | Parameter inspection. `User.` prefix handled transparently |
| `add/remove_user_parameter` / `set_parameter_default` / `set_curve_value` | Parameter management |
| `get_renderer_bindings` / `set_renderer_binding` | Clean JSON binding inspection and editing |
| `add/remove_renderer` / `set_renderer_material` / `set_renderer_property` | Renderer configuration |
| `get_di_functions` | Data Interface function inspection |
| `get_compiled_gpu_hlsl` | Compiled GPU HLSL (auto-compiles if needed) |
| `batch_execute` | Multiple operations in one transaction |
| `create_system_from_spec` | Declarative system builder from JSON |

> All Niagara actions accept `asset_path` as the primary param (`system_path` still works for backward compatibility).

## MonolithEditor (13 actions)

| Action | Description |
|--------|-------------|
| `trigger_build` | Trigger full UBT build |
| `live_compile` | Trigger Live Coding compile |
| `get_build_errors` / `get_build_status` / `get_build_summary` | Build diagnostics |
| `search_build_output` | Pattern search in build output |
| `get_recent_logs` / `search_logs` / `tail_log` | Log ring buffer (10K entries) |
| `get_log_categories` / `get_log_stats` | Log metadata |
| `get_compile_output` | Structured compile report |
| `get_crash_context` | Recent errors and crash info |

## MonolithConfig (6 actions)

| Action | Description |
|--------|-------------|
| `resolve_setting` | Resolve a config key to its effective value |
| `explain_setting` | Multi-layer breakdown of how a value is determined |
| `diff_from_default` | Show what changed from engine defaults |
| `search_config` | Search across all config files |
| `get_section` | Read a full INI section |
| `get_config_files` | List all config files with hierarchy info |

## MonolithIndex / Project (5 actions)

| Action | Description |
|--------|-------------|
| `search` | FTS5 full-text search across all indexed assets |
| `find_references` | Bidirectional dependency tracing |
| `find_by_type` | Filter assets by type with pagination |
| `get_stats` | Index statistics (tables, counts) |
| `get_asset_details` | Deep asset data (nodes, vars, connections) |

## MonolithSource (10 actions)

| Action | Description |
|--------|-------------|
| `read_source` | Full source or members-only for any class |
| `find_references` | Type references across engine source |
| `find_callers` / `find_callees` | Call graph traversal |
| `search_source` | Full-text source search |
| `get_class_hierarchy` | Ancestors and descendants |
| `get_module_info` | Module path, type, file count, key classes |
| `get_symbol_context` | Definition with surrounding context |
| `read_file` | Raw source file by path |
| `trigger_reindex` | Re-run the source indexer |
