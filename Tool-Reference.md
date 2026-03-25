# Tool Reference

Monolith exposes 13 MCP tools instead of 443 individual tools. Call `monolith_discover()` to list available actions (with per-action param schemas), then use `{namespace}_query(action, params)` to invoke them. Per-action param schemas are also embedded in `tools/list` at session start, so your AI client sees full documentation immediately.

## Namespace Overview

| Namespace | Tool | Actions | Domain |
|-----------|------|---------|--------|
| `monolith` | `monolith_discover` | — | Discovery and introspection |
| `monolith` | `monolith_status` | — | Server health, version, index status |
| `monolith` | `monolith_reindex` | — | Trigger full project re-index |
| `monolith` | `monolith_update` | — | Check or install updates |
| `blueprint` | `blueprint_query` | 86 | Full Blueprint lifecycle — CRUD, node graphs, bulk ops, auto-layout, compile, validation |
| `material` | `material_query` | 57 | Materials, instances, functions, graph building, HLSL, texture import, previews, batch ops |
| `animation` | `animation_query` | 115 | Sequences, montages, blend spaces, ABP state machines, PoseSearch, IK Rigs, Control Rig, skeleton management |
| `niagara` | `niagara_query` | 96 | Particle systems, module stacks, dynamic inputs, HLSL modules, event handlers, sim stages, renderers, NPC support |
| `editor` | `editor_query` | 19 | Build/compile triggers, log ring buffer, crash context, scene capture, texture import |
| `config` | `config_query` | 6 | INI resolution with multi-layer breakdown, diff, search |
| `project` | `project_query` | 7 | FTS5 full-text search across all indexed assets including marketplace plugins |
| `source` | `source_query` | 11 | 1M+ C++ symbols — source reading, call graphs, class hierarchy, no Python required |
| `ui` | `ui_query` | 42 | UMG widget CRUD, pre-built templates, styling, animation, game scaffolding, accessibility |

---

## MonolithCore (4 actions)

| Action | Description |
|--------|-------------|
| `discover` | List all namespaces and their actions (with param schemas) |
| `discover(namespace)` | List actions for a specific namespace |
| `status` | Server health, version, action count, engine info |
| `update(check/install)` | Check for or install updates from GitHub Releases |
| `reindex` | Trigger full project re-index |

## MonolithBlueprint (86 actions)

Complete Blueprint lifecycle management. Create Blueprints from any parent class, then build them out entirely through MCP — add variables (including replicated with RepNotify), components with hierarchy, functions with full signatures, macros, event dispatchers. Wire up node graphs with typed pins, set defaults, connect execution flow. Bulk operations let you add dozens of nodes and wire them in a single call. Sugiyama auto-layout cleans up messy graphs. Interface scaffolding auto-generates stub event nodes for unimplemented interfaces. CDO property reading gives reflection-level access to any UPROPERTY default. Validation catches unused variables, disconnected nodes, duplicate events, and unimplemented interfaces without triggering a full compile.

### Read (17)

| Action | Description |
|--------|-------------|
| `list_graphs` | Event graphs, function graphs, macros |
| `get_graph_summary` | Lightweight graph overview — id/class/title + exec connections only (~10KB vs 172KB full) |
| `get_graph_data` | Full graph topology with pin serialization. Optional `node_class_filter` param |
| `get_variables` | Variables with types, containers, replication flags, CDO default values |
| `get_execution_flow` | Execution trace through branching nodes |
| `search_nodes` | Case-insensitive node search |
| `search_functions` | Search functions and events by name across a Blueprint |
| `get_components` | Component hierarchy — names, classes, parent-child tree |
| `get_component_details` | Full property reflection for a specific component |
| `get_functions` | Functions with inputs, outputs, metadata, local vars |
| `get_function_signature` | Return param list and return type for a Blueprint function |
| `get_event_dispatchers` | Event dispatchers with parameter signatures |
| `get_event_dispatcher_details` | Full detail for a single event dispatcher |
| `get_parent_class` | Parent class, blueprint type, status, capabilities |
| `get_interfaces` | Implemented interfaces (direct + inherited) |
| `get_construction_script` | Construction script graph data |
| `get_blueprint_info` | Comprehensive Blueprint summary (class, interfaces, components, variable count) |

### Variable CRUD (9)

| Action | Description |
|--------|-------------|
| `add_variable` | Add member variable with type, default, category, flags |
| `remove_variable` | Remove member variable |
| `rename_variable` | Rename variable (updates all references) |
| `set_variable_type` | Change variable type |
| `set_variable_defaults` | Update variable metadata and flags |
| `add_local_variable` | Add local variable to a function |
| `remove_local_variable` | Remove local variable from a function |
| `add_replicated_variable` | Add a replicated variable with configurable RepNotify |
| `promote_pin_to_variable` | Promote a pin's value to a Blueprint variable |

### Component CRUD (6)

| Action | Description |
|--------|-------------|
| `add_component` | Add SCS component with optional parent/socket |
| `remove_component` | Remove component (optional promote children) |
| `rename_component` | Rename component variable |
| `reparent_component` | Move component in hierarchy |
| `set_component_property` | Set property via reflection |
| `duplicate_component` | Duplicate a component |

### Graph Management (12)

| Action | Description |
|--------|-------------|
| `add_function` | Create function graph with purity, const, static, access flags |
| `remove_function` | Remove function graph |
| `rename_function` | Rename function graph |
| `add_macro` | Create macro graph |
| `add_event_dispatcher` | Create event dispatcher |
| `remove_event_dispatcher` | Remove an event dispatcher from a Blueprint |
| `set_event_dispatcher_params` | Change the parameter signature of an event dispatcher |
| `set_function_params` | Set function input/output parameters |
| `implement_interface` | Add interface to Blueprint |
| `remove_interface` | Remove interface (optional preserve functions) |
| `scaffold_interface_implementation` | Auto-generate stub event nodes for an unimplemented interface |
| `reparent_blueprint` | Change Blueprint parent class |

### Node & Pin Operations (14)

| Action | Description |
|--------|-------------|
| `add_node` | Add node (CallFunction, VariableGet/Set, CustomEvent, Branch, Sequence, MacroInstance, SpawnActorFromClass, CastTo, Timeline, Event, Comment) |
| `remove_node` | Remove a node from graph |
| `connect_pins` | Wire two pins together |
| `disconnect_pins` | Break pin connections |
| `set_pin_default` | Set pin default value |
| `set_node_position` | Move node to [x, y] position |
| `get_node_details` | Full detail dump for a single node (pins, defaults, metadata) |
| `resolve_node` | Resolve a node reference to its target (function, variable, etc.) |
| `add_nodes_bulk` | Add multiple nodes to a graph in one call |
| `connect_pins_bulk` | Connect multiple pin pairs in one call |
| `set_pin_defaults_bulk` | Set multiple pin default values in one call |
| `add_timeline` | Add a Timeline node to a graph |
| `add_event_node` | Add a named event node to a graph |
| `add_comment_node` | Add a comment box to a graph |

### Compile & Create (5)

| Action | Description |
|--------|-------------|
| `compile_blueprint` | Full compile — returns errors, warnings, status |
| `validate_blueprint` | Lint without compiling — unused vars, disconnected nodes, unimplemented interfaces, duplicate events |
| `create_blueprint` | Create new Blueprint asset with parent class |
| `duplicate_blueprint` | Duplicate Blueprint to new path |
| `get_dependencies` | Asset dependencies (depends_on/referenced_by/both) |

### Inspection & Bulk (3)

| Action | Description |
|--------|-------------|
| `get_cdo_properties` | Read `UPROPERTY` defaults from any Blueprint CDO or `UObject` asset |
| `batch_execute` | Dispatch multiple Blueprint operations in a single call |
| `search_functions` | Search functions and events by name across a Blueprint |

## MonolithMaterial (57 actions)

Full material authoring pipeline. Create materials, material instances, and material functions from scratch. Build complete material graphs from a declarative JSON spec — one call to define expressions, wire connections, and set properties. Or work incrementally: add expressions, connect them, set properties, recompile. Custom HLSL expression nodes with typed inputs/outputs. Material instances with full parameter override lifecycle — scalar, vector, texture, static switch. Import textures from disk directly into UE assets. Render material previews to PNG or base64. Validate graphs for islands, broken references, and duplicate parameters. Export/import graphs as JSON for templating, migration, or version control. Batch operations across multiple materials. Compilation stats give you shader instruction counts and sampler usage.

### Inspection (10)

| Action | Description |
|--------|-------------|
| `get_all_expressions` | All expression nodes in a material |
| `get_expression_details` | Detailed info for a specific expression |
| `get_expression_connections` | All connections into/out of a specific expression |
| `get_expression_pin_info` | Pin names, types, and connection state for an expression |
| `get_full_connection_graph` | All wire connections |
| `get_material_parameters` | List all parameters (scalar, vector, texture, static switch) |
| `get_material_properties` | Material-level properties (blend mode, shading model, two-sided, etc.) |
| `get_compilation_stats` | Vertex + pixel shader instruction counts, sampler usage, blend mode, compile status |
| `get_layer_info` | Material Layer and Blend info |
| `list_expression_classes` | List all available material expression class names |

### Editing (14)

| Action | Description |
|--------|-------------|
| `connect_expressions` | Wire expressions together or to material outputs |
| `disconnect_expression` | Disconnect input or output |
| `build_material_graph` | Build a complete material from JSON spec |
| `set_expression_property` | Set properties on expression nodes |
| `move_expression` | Move an expression node to a new graph position |
| `rename_expression` | Rename an expression node's parameter name |
| `duplicate_expression` | Duplicate an expression node in-place |
| `replace_expression` | Swap an expression node for a different type, preserving connections |
| `delete_expression` | Delete an expression node by name |
| `create_custom_hlsl_node` | Custom HLSL expression with inputs/outputs |
| `update_custom_hlsl_node` | Update the HLSL code or description on a CustomHLSL expression |
| `auto_layout` | Auto-arrange expression nodes in the material graph |
| `begin_transaction` / `end_transaction` | Undo-friendly transactions |
| `set_material_property` | Change material properties (blend mode, shading model, etc.) |

### Create, Import & Export (8)

| Action | Description |
|--------|-------------|
| `create_material` | Create new material at specified path |
| `duplicate_material` | Duplicate material to new asset path |
| `save_material` | Explicitly save a material asset (bypass auto-save) |
| `recompile_material` | Force material recompilation |
| `import_texture` | Import an image file as a UTexture2D asset |
| `export_material_graph` | JSON export. Optional `include_properties`, `include_positions` params |
| `import_material_graph` | JSON import with "overwrite" or "merge" modes |
| `validate_material` | Check for islands, broken refs, duplicate params |

### Material Instances (6)

| Action | Description |
|--------|-------------|
| `create_material_instance` | Create material instance with parent and parameter overrides |
| `get_instance_parameters` | List all parameter overrides on a material instance |
| `set_instance_parameter` | Set a single parameter value on a material instance |
| `set_instance_parameters` | Set multiple parameters on a material instance in one call |
| `set_instance_parent` | Reparent a material instance to a different material |
| `clear_instance_parameter` | Clear a parameter override (revert to parent value) |
| `list_material_instances` | Find all material instances derived from a material |

### Material Functions (3)

| Action | Description |
|--------|-------------|
| `create_material_function` | Create a new UMaterialFunction asset |
| `build_function_graph` | Build a material function's node graph from a declarative spec |
| `get_function_info` | Return inputs, outputs, and description of a material function |

### Previews (2)

| Action | Description |
|--------|-------------|
| `render_preview` | PNG preview to disk |
| `get_thumbnail` | Base64 PNG or save to file (`save_to_file` param) |

### Bulk Operations (2)

| Action | Description |
|--------|-------------|
| `batch_set_material_property` | Set a property on multiple materials in one call |
| `batch_recompile` | Recompile multiple materials in one call |

## MonolithAnimation (115 actions)

The most comprehensive animation tooling available through any MCP server. Covers the entire UE animation pipeline — from raw sequences and bone-level key editing through montages, blend spaces, and composites, all the way up to Animation Blueprint state machines with structural writes. PoseSearch integration for motion matching workflows. IK Rig and Retargeter configuration. Control Rig hierarchy manipulation. Skeleton management with socket CRUD, virtual bones, and curve editing. Notify systems with track management and duration control. This isn't read-only inspection — you can add states to ABP state machines, wire transitions, and set transition rule expressions programmatically.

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
| `get_abp_variables` | Variables defined in an Animation Blueprint (with types and defaults) |
| `get_abp_linked_assets` | Assets linked to an Animation Blueprint (skeletons, rigs, etc.) |
| `add_state_to_machine` | Add a new state to an AnimBP state machine |
| `add_transition` | Add a transition between two states in a state machine (accepts names or indices) |
| `set_transition_rule` | Set the condition expression on a state machine transition |

## MonolithPoseSearch (5 actions)

Motion matching support via Epic's PoseSearch plugin. Read schema configurations (channels, sample rates, cardinality), inspect databases (sequences, sampling data), and manage database contents — add or remove animation sequences and query stats like pose count and search mode. Useful for setting up and iterating on motion matching configurations without touching the editor UI.

| Action | Description |
|--------|-------------|
| `get_pose_search_schema` | Schema channels, sample rate, cardinality |
| `get_pose_search_database` | Sequences, schema ref, enabled/sampling data |
| `add_database_sequence` | Add sequence to PoseSearch database |
| `remove_database_sequence` | Remove sequence from PoseSearch database |
| `get_database_stats` | Pose count, search mode, validity |

## IKRig & Retargeter (4 actions)

Inspect and configure IK Rigs and IK Retargeters. Read chain definitions, goals, solvers, and retarget roots from IK Rigs. Add solvers (PBIK, TwoBone, etc.). Inspect Retargeter chain mappings between source and target rigs, including auto-map status per chain. Set or update chain mappings programmatically — essential for retargeting workflows where you need to map skeletons with different bone structures.

| Action | Description |
|--------|-------------|
| `get_ikrig_info` | IKRig asset info: chains, goals, solvers, retarget root, goal offsets and weights |
| `add_ik_solver` | Add a solver (PBIK, TwoBone, etc.) to an IKRig |
| `get_retargeter_info` | IK Retargeter info: source/target rigs, chain mappings, auto-map status per chain |
| `set_retarget_chain_mapping` | Set or update a chain mapping on an IK Retargeter |

## Control Rig (3 actions)

Read and modify Control Rig Blueprints. Inspect the full hierarchy — bones, controls, nulls, and curves. Read variables defined on the Control Rig. Add new elements (bones, controls, nulls) to the hierarchy with parent specification. Useful for procedural rig setup and bulk configuration.

| Action | Description |
|--------|-------------|
| `get_control_rig_info` | Control Rig hierarchy: bones, controls, nulls, curves |
| `get_control_rig_variables` | Variables on a Control Rig Blueprint |
| `add_control_rig_element` | Add a bone, control, or null to a Control Rig hierarchy |

## MonolithNiagara (96 actions)

Deep Niagara control — from system creation to individual module input configuration. Build complete particle systems from declarative JSON specs, or work incrementally through the module stack. Dynamic inputs get full lifecycle support: search available scripts, attach them to module inputs, configure their sub-inputs, read the tree, remove them. Event handler and simulation stage CRUD for advanced GPU particle workflows. Create custom Niagara modules and functions directly from HLSL source — define typed inputs/outputs, write the shader body, and it produces a proper `.niagaraFunction` asset that appears in the module stack with overridable pins. Renderer management with mesh, ribbon, and SubUV presets. Data interface configuration supports JSON arrays and structs. Export any system as a complete JSON spec for diffing, templating, or version control. System validation catches common issues like GPU+Light renderer conflicts. NPC particle system support with 5 dedicated actions. Override-preserving module reorder.

### Overview & Discovery

| Action | Description |
|--------|-------------|
| `get_system_summary` | High-level system overview (emitter count, renderer count, param count, compile status) |
| `get_emitter_summary` | High-level emitter overview (module count, renderer count, sim target, module names) |
| `list_emitters` | All emitters with name, index, enabled, sim_target, renderer_count, GUID |
| `list_renderers` | Renderers on an emitter with type (short class name), index, enabled, material |
| `list_emitter_properties` | All editable UPROPERTY fields on an emitter, grouped by category |
| `list_module_scripts` | Search available Niagara module scripts by keyword |
| `list_renderer_properties` | List editable properties on a renderer |

### System & Emitter Management

| Action | Description |
|--------|-------------|
| `create_system` / `request_compile` | System creation and compilation |
| `duplicate_system` | Duplicate a Niagara system asset to a new path |
| `create_emitter` | Create a standalone Niagara emitter asset from scratch |
| `add/remove/duplicate/reorder_emitter(s)` | Emitter management |
| `set_emitter_enabled` / `set_emitter_property` | Emitter configuration |
| `set_system_property` | Set system-level properties (WarmupTime, bDeterminism, bFixedTickDelta, RandomSeed, MaxPoolSize) |
| `set_fixed_bounds` | Set fixed world-space bounds on a Niagara system |
| `set_effect_type` | Assign an effect type asset to a Niagara system |
| `export_system_spec` | Export a system's full spec as JSON (reverse of `create_system_from_spec`) |
| `create_system_from_spec` | Declarative system builder from JSON |
| `validate_system` | Check for GPU+Light renderer conflicts, missing materials, bounds warnings |

### Module Stack

| Action | Description |
|--------|-------------|
| `get_ordered_modules` | Module stack. Usage filter with shorthands ("spawn", "update") |
| `add/remove/move_module` | Module stack operations. `move_module` warns about input override loss |
| `get_module_inputs` / `get_module_graph` | Module inspection with real types |
| `get_module_input_value` | Read the current value of a single module input |
| `set_module_input_value` / `set_module_input_binding` / `set_module_input_di` | Module input configuration. DI class names auto-resolve U prefix |
| `set_static_switch_value` | Set a static switch on a module (bool: true/false, enum: value name, int: number) |

### Dynamic Inputs

| Action | Description |
|--------|-------------|
| `add_dynamic_input` | Add a dynamic input module to a module's input slot |
| `set_dynamic_input_value` | Set an input value on a dynamic input module |
| `search_dynamic_inputs` | Search available dynamic input scripts by keyword (supports multi-word) |

### Event Handlers & Simulation Stages

| Action | Description |
|--------|-------------|
| `add_event_handler` | Add an event handler stage to an emitter, returns handler index |
| `add_simulation_stage` | Add a simulation stage to a GPU emitter |

### Parameters

| Action | Description |
|--------|-------------|
| `get_all_parameters` / `get_user_parameters` | Parameter listing with optional `emitter`/`scope` filters |
| `get_parameter_value` / `get_parameter_type` / `trace_parameter_binding` | Parameter inspection. `User.` prefix handled transparently |
| `add/remove_user_parameter` / `set_parameter_default` | Parameter management |
| `set_curve_value` / `configure_curve_keys` | Curve DI data management |
| `configure_data_interface` | Set multiple properties on a data interface in one call |

### Renderers

| Action | Description |
|--------|-------------|
| `get_renderer_bindings` / `set_renderer_binding` | Clean JSON binding inspection and editing |
| `add/remove_renderer` / `set_renderer_material` / `set_renderer_property` | Renderer configuration |

### HLSL & Advanced

| Action | Description |
|--------|-------------|
| `get_di_functions` | Data Interface function inspection |
| `get_compiled_gpu_hlsl` | Compiled GPU HLSL (auto-compiles if needed) |
| `create_module_from_hlsl` | Create a reusable Niagara module script from HLSL source |
| `create_function_from_hlsl` | Create a Niagara function script from HLSL source |
| `batch_execute` | Multiple operations in one transaction |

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

## MonolithEditor (19 actions)

Build and diagnostic tools. Trigger UBT builds or Live Coding compiles directly from your AI assistant. Read structured build errors, compile output, and crash context — no need to scroll through Output Log manually. The log system maintains a 10,000-entry ring buffer with full-text search, category filtering, and verbosity-level control. Scene capture saves viewport screenshots to disk. Texture import brings image files into UE as UTexture2D assets. Flipbook stitching combines sprite sheets into flipbook textures.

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

INI config resolution and debugging. UE's config system stacks multiple INI files (Base, Default, Saved, platform overrides) and it's not always obvious which layer wins. These actions resolve any setting to its effective value, show a multi-layer breakdown of where the value comes from, diff your project against engine defaults, and search across all config files. Essential for debugging "why isn't this setting taking effect" situations.

| Action | Description |
|--------|-------------|
| `resolve_setting` | Resolve a config key to its effective value |
| `explain_setting` | Multi-layer breakdown of how a value is determined |
| `diff_from_default` | Show what changed from engine defaults |
| `search_config` | Search across all config files |
| `get_section` | Read a full INI section |
| `get_config_files` | List all config files with hierarchy info |

## MonolithIndex / Project (7 actions)

Deep project search powered by SQLite FTS5. The plugin automatically indexes every asset in your project on editor startup — including marketplace plugins — into a searchable database. Full-text search with ranking and match highlighting. Bidirectional dependency tracing (what does this asset depend on, what references it). Filter by asset type with pagination. Deep asset details pull nodes, variables, and connections. Covers 9,500+ assets out of the box with zero configuration.

| Action | Description |
|--------|-------------|
| `search` | FTS5 full-text search across all indexed assets |
| `find_references` | Bidirectional dependency tracing |
| `find_by_type` | Filter assets by type with pagination |
| `get_stats` | Index statistics (tables, counts) |
| `get_asset_details` | Deep asset data (nodes, vars, connections) |

## MonolithSource (11 actions)

1M+ C++ symbols indexed natively in C++ — no Python, no external tools, no network access required. The engine source indexer runs automatically on startup and builds a local SQLite database of every class, function, enum, struct, and macro in UE. Read full class source or just the member list. Traverse call graphs in both directions (callers and callees). Walk class hierarchies with configurable depth. Search symbols by name across the entire engine codebase. Read raw source files by relative path. Optional project C++ indexing (via `Scripts/index_project.py`) adds your own source code alongside engine symbols, enabling `find_callers`/`find_callees`/`get_class_hierarchy` results that span both engine and project code.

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

## MonolithUI (42 actions)

Full UMG widget lifecycle — from creation to runtime configuration, with a template system that generates complete, functional UI from a single call. Widget Blueprint CRUD with hierarchy management. The template system is the headline feature: call one action and get a fully wired-up HUD, main menu, settings screen, dialog box, loading screen, inventory grid, save/load menu, or toast notification system. These aren't empty shells — they come with proper widget hierarchy, data bindings, event handling, and navigation. Styling system for consistent theming across your UI. Widget animation support. Game-level scaffolding actions generate settings systems, save games, audio managers, input rebinding, and accessibility configurations. Built-in accessibility audit checks your UI against common accessibility standards.

For the full action list with parameter schemas, call `monolith_discover("ui")` or check `Docs/API_REFERENCE.md`.
