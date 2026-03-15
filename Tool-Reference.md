# Tool Reference

Monolith exposes 12 MCP tools instead of 220 individual tools. Call `monolith_discover()` to list available actions (with per-action param schemas), then use `{namespace}_query(action, params)` to invoke them. Per-action param schemas are also embedded in `tools/list` at session start, so your AI client sees full documentation immediately.

## Namespace Overview

| Namespace | Tool | Actions | Description |
|-----------|------|---------|-------------|
| `monolith` | `monolith_discover` | — | List available actions per namespace (includes param schemas) |
| `monolith` | `monolith_status` | — | Server health, version, index status |
| `monolith` | `monolith_reindex` | — | Trigger full project re-index |
| `monolith` | `monolith_update` | — | Check or install updates |
| `blueprint` | `blueprint_query` | 47 | Full Blueprint CRUD — read/write graphs, variables, components, functions, nodes, compile, CDO properties |
| `material` | `material_query` | 25 | Inspection, editing, graph building, previews, validation, creation, instances |
| `animation` | `animation_query` | 62 | Montages, blend spaces, ABPs, skeletons, bone tracks, curves, sockets, notifies, PoseSearch |
| `niagara` | `niagara_query` | 47 | Systems, emitters, modules, parameters, renderers, HLSL module creation |
| `editor` | `editor_query` | 13 | Build triggers, error logs, compile output, crash context |
| `config` | `config_query` | 6 | INI resolution, explain, diff, search |
| `project` | `project_query` | 5 | Deep project search — FTS5 across all indexed assets including marketplace plugins |
| `source` | `source_query` | 11 | Native C++ engine source lookup, call graphs, class hierarchy, project reindex |

---

## MonolithCore (4 actions)

| Action | Description |
|--------|-------------|
| `discover` | List all namespaces and their actions (with param schemas) |
| `discover(namespace)` | List actions for a specific namespace |
| `status` | Server health, version, action count, engine info |
| `update(check/install)` | Check for or install updates from GitHub Releases |
| `reindex` | Trigger full project re-index |

## MonolithBlueprint (47 actions)

### Read (13)

| Action | Description |
|--------|-------------|
| `list_graphs` | Event graphs, function graphs, macros |
| `get_graph_summary` | Lightweight graph overview — id/class/title + exec connections only (~10KB vs 172KB full) |
| `get_graph_data` | Full graph topology with pin serialization. Optional `node_class_filter` param |
| `get_variables` | Variables with types, containers, replication flags, CDO default values |
| `get_execution_flow` | Execution trace through branching nodes |
| `search_nodes` | Case-insensitive node search |
| `get_components` | Component hierarchy — names, classes, parent-child tree |
| `get_component_details` | Full property reflection for a specific component |
| `get_functions` | Functions with inputs, outputs, metadata, local vars |
| `get_event_dispatchers` | Event dispatchers with parameter signatures |
| `get_parent_class` | Parent class, blueprint type, status, capabilities |
| `get_interfaces` | Implemented interfaces (direct + inherited) |
| `get_construction_script` | Construction script graph data |

### Variable CRUD (7)

| Action | Description |
|--------|-------------|
| `add_variable` | Add member variable with type, default, category, flags |
| `remove_variable` | Remove member variable |
| `rename_variable` | Rename variable (updates all references) |
| `set_variable_type` | Change variable type |
| `set_variable_defaults` | Update variable metadata and flags |
| `add_local_variable` | Add local variable to a function |
| `remove_local_variable` | Remove local variable from a function |

### Component CRUD (6)

| Action | Description |
|--------|-------------|
| `add_component` | Add SCS component with optional parent/socket |
| `remove_component` | Remove component (optional promote children) |
| `rename_component` | Rename component variable |
| `reparent_component` | Move component in hierarchy |
| `set_component_property` | Set property via reflection |
| `duplicate_component` | Duplicate a component |

### Graph Management (9)

| Action | Description |
|--------|-------------|
| `add_function` | Create function graph with purity, const, static, access flags |
| `remove_function` | Remove function graph |
| `rename_function` | Rename function graph |
| `add_macro` | Create macro graph |
| `add_event_dispatcher` | Create event dispatcher |
| `set_function_params` | Set function input/output parameters |
| `implement_interface` | Add interface to Blueprint |
| `remove_interface` | Remove interface (optional preserve functions) |
| `reparent_blueprint` | Change Blueprint parent class |

### Node & Pin Operations (6)

| Action | Description |
|--------|-------------|
| `add_node` | Add node (CallFunction, VariableGet/Set, CustomEvent, Branch, Sequence, MacroInstance, SpawnActorFromClass) |
| `remove_node` | Remove a node from graph |
| `connect_pins` | Wire two pins together |
| `disconnect_pins` | Break pin connections |
| `set_pin_default` | Set pin default value |
| `set_node_position` | Move node to [x, y] position |

### Compile & Create (5)

| Action | Description |
|--------|-------------|
| `compile_blueprint` | Full compile — returns errors, warnings, status |
| `validate_blueprint` | Lint without compiling — unused vars, disconnected nodes |
| `create_blueprint` | Create new Blueprint asset with parent class |
| `duplicate_blueprint` | Duplicate Blueprint to new path |
| `get_dependencies` | Asset dependencies (depends_on/referenced_by/both) |

### Inspection (1)

| Action | Description |
|--------|-------------|
| `get_cdo_properties` | Read `UPROPERTY` defaults from any Blueprint CDO or `UObject` asset |

## MonolithMaterial (25 actions)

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
| `create_material` | Create new material at specified path |
| `create_material_instance` | Create material instance with parent and parameter overrides |
| `set_material_property` | Change material properties (blend mode, shading model, etc.) |
| `delete_expression` | Delete an expression node by name |
| `get_material_parameters` | List all parameters (scalar, vector, texture, static switch) |
| `set_instance_parameter` | Set parameter values on material instances |
| `recompile_material` | Force material recompilation |
| `duplicate_material` | Duplicate material to new asset path |
| `get_compilation_stats` | Vertex + pixel shader instruction counts, sampler usage, blend mode, compile status |
| `set_expression_property` | Set properties on expression nodes |
| `connect_expressions` | Wire expressions together or to material outputs |

## MonolithAnimation (62 actions)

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
| `get_sequence_info` | Duration, frames, sample rate, root motion, additive, compression |
| `get_sequence_notifies` | All notifies with name, time, duration, class, track |
| `get_bone_track_keys` | Position/rotation/scale key arrays for a bone |
| `get_sequence_curves` | Float/transform curves with key counts |
| `get_montage_info` | Sections, slots, blend in/out, rate scale |
| `get_blend_space_info` | Samples + axis config (min/max/name/grid) |
| `get_skeleton_sockets` | Socket name, bone, location/rotation/scale |
| `get_abp_info` | Skeleton, parent class, state machines, graphs, variables |
| `add/remove_notify` / `add_notify_state` / `set_notify_track` | Notify CRUD operations |
| `list_curves` / `add/remove_curve` / `set_curve_keys` / `get_curve_keys` | Animation curve CRUD |
| `add/remove_socket` / `set_socket_transform` | Skeleton socket management |
| `get_skeleton_curves` | Curves on a skeleton asset |
| `set_blend_space_axis` | Modify blend space axis min/max |
| `set_root_motion_settings` | Toggle root motion on/off |
| `create_sequence` / `duplicate_sequence` | Sequence creation and duplication |
| `create_montage` / `set_montage_blend` / `add/set_montage_slot` | Montage creation and configuration |
| `apply_anim_modifier` / `list_anim_modifiers` | Animation modifier management |
| `get_composite_info` / `add/remove_composite_segment` | AnimComposite inspection and editing |

## MonolithPoseSearch (5 actions)

| Action | Description |
|--------|-------------|
| `get_pose_search_schema` | Schema channels, sample rate, cardinality |
| `get_pose_search_database` | Sequences, schema ref, enabled/sampling data |
| `add_database_sequence` | Add sequence to PoseSearch database |
| `remove_database_sequence` | Remove sequence from PoseSearch database |
| `get_database_stats` | Pose count, search mode, validity |

## MonolithNiagara (47 actions)

| Action | Description |
|--------|-------------|
| `list_emitters` | List all emitters with name, index, enabled, sim_target, renderer_count, GUID |
| `list_renderers` | List renderers on an emitter with `type` (short class name), index, enabled, material |
| `list_module_scripts` | Search available Niagara module scripts by keyword |
| `list_renderer_properties` | List editable properties on a renderer |
| `add/remove/duplicate/reorder_emitter(s)` | Emitter management |
| `set_emitter_enabled` / `set_emitter_property` | Emitter configuration |
| `set_system_property` | Set system-level properties (WarmupTime, bDeterminism, bFixedTickDelta, RandomSeed, MaxPoolSize). Snake_case aliases supported |
| `create_system` / `request_compile` | System creation and compilation |
| `get_ordered_modules` | Module stack. Usage filter with shorthands ("spawn", "update") |
| `add/remove/move_module` | Module stack operations. `move_module` warns about input override loss |
| `get_module_inputs` / `get_module_graph` | Module inspection with real types (no more Vector4f) |
| `set_module_input_value` / `set_module_input_binding` / `set_module_input_di` | Module input configuration. DI class names auto-resolve U prefix |
| `set_static_switch_value` | Set a static switch on a module (bool: true/false, enum: value name, int: number) |
| `get_all_parameters` / `get_user_parameters` | Parameter listing with optional `emitter`/`scope` filters |
| `get_parameter_value` / `get_parameter_type` / `trace_parameter_binding` | Parameter inspection. `User.` prefix handled transparently |
| `add/remove_user_parameter` / `set_parameter_default` / `set_curve_value` | Parameter management |
| `get_renderer_bindings` / `set_renderer_binding` | Clean JSON binding inspection and editing |
| `add/remove_renderer` / `set_renderer_material` / `set_renderer_property` | Renderer configuration |
| `get_di_functions` | Data Interface function inspection |
| `get_compiled_gpu_hlsl` | Compiled GPU HLSL (auto-compiles if needed) |
| `create_module_from_hlsl` | Create a reusable Niagara module script (.niagaraFunction) from HLSL source |
| `create_function_from_hlsl` | Create a Niagara function script (.niagaraFunction) from HLSL source |
| `batch_execute` | Multiple operations in one transaction |
| `create_system_from_spec` | Declarative system builder from JSON |

> All Niagara actions accept `asset_path` as the primary param (`system_path` still works for backward compatibility).

---

### HLSL Module Creation

Two actions let you create reusable Niagara scripts directly from HLSL source without touching the editor. Both work on CPU and GPU sim targets.

#### `create_module_from_hlsl`

Creates a Niagara module script (usage: `Module`) and saves it as a `.niagaraFunction` asset. Module scripts run in the emitter stack — they read and write particle attributes.

**Params:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Script asset name (no extension) |
| `save_path` | string | yes | Content path, e.g. `/Game/VFX/Niagara/Modules/MyModule` |
| `hlsl` | string | yes | HLSL function body |
| `inputs` | array | no | Input pin definitions — `[{"name": "InValue", "type": "float"}]` |
| `outputs` | array | no | Output pin definitions — `[{"name": "OutValue", "type": "float"}]` |
| `description` | string | no | Tooltip shown in the module stack |

**Supported types:** `float`, `int`, `bool`, `vec2`, `vec3`, `vec4`, `color`, `position`, `quat`, `matrix`

**Example — scale particle color by speed:**

```json
{
  "action": "create_module_from_hlsl",
  "params": {
    "name": "M_ScaleColorBySpeed",
    "save_path": "/Game/VFX/Niagara/Modules/M_ScaleColorBySpeed",
    "description": "Tints particle color based on velocity magnitude",
    "inputs": [
      {"name": "InSpeedScale", "type": "float"},
      {"name": "InTintColor", "type": "color"}
    ],
    "hlsl": "float Speed = length(float3(Particles.Velocity.x, Particles.Velocity.y, Particles.Velocity.z));\nfloat4 C = Particles.Color;\nfloat4 Tint = InTintColor;\nParticles.Color = float4(C.rgb * Tint.rgb * (1.0 + Speed * InSpeedScale), C.a);"
  }
}
```

After creating the module, add it to a system and set its inputs:

```json
{"action": "add_module", "params": {"asset_path": "/Game/VFX/NS_Fire", "emitter_name": "Emitter", "module_path": "/Game/VFX/Niagara/Modules/M_ScaleColorBySpeed", "stage": "update"}}
```

```json
{"action": "set_module_input_value", "params": {"asset_path": "/Game/VFX/NS_Fire", "emitter_name": "Emitter", "module_name": "M_ScaleColorBySpeed", "input_name": "InSpeedScale", "value": "0.05", "type": "float"}}
```

#### `create_function_from_hlsl`

Creates a Niagara function script (usage: `Function`) — a pure utility that takes typed inputs and returns typed outputs. Functions have no implicit access to particle attributes; all data flows through their explicit signature.

**Params:** Same as `create_module_from_hlsl`.

**Example — remap a float from one range to another:**

```json
{
  "action": "create_function_from_hlsl",
  "params": {
    "name": "F_Remap",
    "save_path": "/Game/VFX/Niagara/Functions/F_Remap",
    "description": "Remaps InValue from [InMin, InMax] to [OutMin, OutMax]",
    "inputs": [
      {"name": "InValue", "type": "float"},
      {"name": "InMin",   "type": "float"},
      {"name": "InMax",   "type": "float"},
      {"name": "OutMin",  "type": "float"},
      {"name": "OutMax",  "type": "float"}
    ],
    "hlsl": "float T = saturate((InValue - InMin) / (InMax - InMin));\nfloat Result = lerp(OutMin, OutMax, T);"
  }
}
```

#### HLSL body rules

A few things will burn you if you're not expecting them:

- **Use bare input names** — write `InValue`, not `Module.InValue`. The compiler auto-qualifies with the module namespace. A dot in the name makes it a struct member access and you'll get an undeclared identifier.
- **Same rule for outputs** — bare names only, or skip the output signature entirely and write directly to particle attributes.
- **Write to particle attributes directly in the body** via ParameterMap tokens (`Particles.Color`, `Particles.Velocity`, etc.) — this is the right way for module scripts.
- **Can't swizzle ParameterMap variables directly** — `Particles.Color.xyz` is parsed as one token (the dot is not a separator in Niagara's HLSL tokenizer). Assign to a local first: `float4 C = Particles.Color; float3 RGB = float3(C.x, C.y, C.z);`
- **Inputs are overridable after the fact** — `set_module_input_value` and `set_module_input_binding` work on CustomHlsl modules the same as any other module. The inputs appear in the stack's details panel and as overridable pins.

#### Numeric emitter lookup

All Niagara actions that take `emitter_name` also accept a numeric string index (e.g. `"0"`, `"1"`) as a fallback when no emitter matches the name exactly. Useful for inspecting emitters with auto-generated or non-obvious names.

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

## MonolithSource (11 actions)

The source indexer runs natively in C++ — no Python required. Engine source is indexed automatically on startup. Project C++ source can be indexed separately with `Scripts/index_project.py`.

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
| `trigger_reindex` | Re-run the engine source indexer |
| `trigger_project_reindex` | Incremental re-index of project C++ source (runs `index_project.py` pipeline) |
