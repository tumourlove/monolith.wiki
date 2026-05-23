# Changelog

## [0.15.0] - 2026-05-23

This release rolls up everything since v0.14.10 (20 commits). Headline work: the **MCP ergonomics framework** (`bulk_fill_query` + `describe_query` routing to 12 per-namespace adapters), a **dataset read/edit ergonomics pack** (17 new `blueprint` actions for round-tripping DataTables / CurveTables / StringTables + `seed_data_asset`), the **UI/Blueprint MCP gap-closure** sweep (9 new actions across 4 phases + the 0516 UI gap-audit Tier 1–4), the new **`monolith_guide`** editorial action, and two community PRs (#58, #60). Two reflection/enum correctness fixes, plus a sibling-plugin-reference scrub in shipping comments.

Public in-tree action count: **~1344 actions across 19 in-tree namespaces.** Per the Action Count Discipline this EXCLUDES sibling-plugin actions — `MonolithISX`, `MonolithSteamBridge`, `MonolithSubstance`, and `MonolithClaudeDesignBridge` are not in the public release zip, so their actions are not counted here. With the experimental town-gen registration (`bEnableProceduralTownGen=true`) the in-tree total rises by +45. Authoritative per-namespace breakdown lives in [`Docs/SPEC_CORE.md` §12](Docs/SPEC_CORE.md#12-action-count-summary).

### Added

- **MCP ergonomics framework — `bulk_fill_query` + `describe_query` + 12 per-namespace adapters.** Two new top-level Monolith MCP namespaces land in `MonolithCore`: `bulk_fill_query` (2 actions: `apply`, `list_namespaces`) and `describe_query` (2 actions: `schema`, `list_targets`). Framework primitives ship as `BlueprintType` USTRUCTs in `MonolithCore`: `FBulkFillSpec` (input shape — `target_namespace`, `target`, nested JSON `tree`, `dry_run`, `strict`), `FDryRunReport` (per-field `FieldWrites` / `SilentDrops` / `Clamps` / `Errors`), `FSchemaDescriptor` (recursive descriptor tree — type names, ImportText sample forms, `range_min` / `range_max`, `enum_values`, `conditional_on` discriminators). `FMonolithReflectionWalker` is the single source of truth for UE 5.7 `FProperty` / `FStructProperty` / `FArrayProperty` / `FMapProperty` / `FSetProperty` / `FObjectProperty` / `FSoftObjectProperty` / `FEnumProperty` recursive descent — `InspectTree(...)` returns a dry-run report without mutation, `ApplyTree(...)` performs writes under a caller-owned transaction. `FMonolithBulkFillRegistry` is the string-keyed singleton dispatcher; **zero compile-time linkage from `MonolithCore` into adapter modules** (per-namespace adapters self-register from their owning module's `StartupModule`) preserves the Issue #30 / #32 hard-import hazard class. `FMonolithDryRunGuard` is the RAII helper that opts an adapter into the framework's `dry_run:true` preview-without-persist semantics. 12 per-namespace adapters ship in this release: **blueprint** (`set_cdo_properties`, `describe_cdo_schema` aliases registered for symmetry with the existing `set_cdo_property` / `get_cdo_properties` reads), **gas** (`AttributeInitDataTable` `fill_kind`, `#if WITH_GBA` stub-pattern — `Register()` runs unconditionally, body switches on the gate), **inventory** (sibling-plugin `MonolithISX`, `#if WITH_INVENTORYSYSTEMX`), **ui** (Input-action DataTable as single transaction, slot-property scoped describe), **ai** (`EQSTests`, `BlackboardKeys`, `SmartObjectSlots` fill_kinds), **niagara**, **material**, **audio** (MetaSound paths `#if WITH_METASOUND`), **mesh**, **animation**, **logicdriver** (`#if WITH_LOGICDRIVER` stub-pattern), **combograph** (`#if WITH_COMBOGRAPH` stub-pattern). H5 stub-adapter pattern uniform across all conditional-gate adapters: `RegisterAdapter` always runs; adapter body conditionally compiled; release-build `#else` returns a clean typed error rather than silently no-op'ing. Net surface: ~50 new C++ files, ~8276 LOC, **zero new module dependencies**. Per-namespace `fill_kind` catalogues live in each per-module SPEC's new "Bulk Fill & Describe Surface (2026-05-11)" section.

- **MonolithUI Tier 2 close-the-loop primitives — 8 new `ui_query` actions.** `rename_widget` (rename a widget tree entry by path), `add_widget_variable` (author a new variable on a Widget Blueprint), `audit_focus_chain` (walks the navigation graph and reports orphans / dead-ends / cycles), `apply_token_binding` (Tokenforge → widget property binding — MVP-STUB; issue [#2-10b](https://github.com/tumourlove/monolith/issues/2) tracks full BP-graph node-write completion), `list_widget_property_enums` (returns the legal enum value list for a UMG property — feeds the property-allowlist authoring loop), `convert_textblock_to_common` (in-place `UTextBlock` → `UCommonTextBlock` upgrade preserving text/font/color), `set_action_bar_button_class` (re-targets a `UCommonBoundActionBar`'s button class without rebuilding the bar), `dump_blueprint_compile_log` (returns the structured compile-log warnings/errors for a Widget Blueprint by path — closes the gap where `compile_widget` returned only success/failure boolean). `MonolithUI.Build.cs` gains `BlueprintGraph` + `Projects` dependencies to support the graph-walk and project-file paths.

- **MonolithUI Tier 3 headline scaffolders — 4 new `ui_query` actions.** `scaffold_main_menu` (full main-menu Widget BP: title, vertical button stack, focus chain wired, reduce-motion gate, hardware-visibility border), `scaffold_settings_panel_with_tabs` (TabList + ActivatableSwitcher with one tab per Settings DataTable row, focus return on close), `scaffold_pause_menu` (push-to-stack ActivatableWidget with Resume/Settings/Quit, input mode swap, blur backdrop), `build_menu_from_spec` (data-driven menu builder from a JSON spec — MVP; issue [#3-18b](https://github.com/tumourlove/monolith/issues/3) tracks multi-screen aggregation). All four return the saved asset path + a verification structure listing the widgets / animations / styles created. New file `Source/MonolithUI/Private/CommonUI/MonolithCommonUITemplateActions.cpp` (993 lines).

- **MonolithUI Tier 4 polish + docs.** `convert_button_to_common` gains Tokenforge auto-detect (when a project has the Tokenforge plugin installed, `convert_button_to_common` will auto-apply the matching design token to the new `UCommonButtonBase` if a binding can be inferred from the source button's style). `parent_class` lookup-by-name doc improvements (clarifies which fallback resolution paths are tried). `set_initial_focus_target` UPROPERTY contract documented (the action authors a `UPROPERTY` reference on the widget, not a transient binding — survives BP recompile). `compile_widget` `errors[]` surface documented (the array is always present, empty on success, populated with structured warning + error entries on failure). New "CommonUI Property Allowlist Coverage" section in `SPEC_MonolithUI.md`. `-32011 ErrTokenforgeProviderAbsence` error contract confirmed parity with `-32010 ErrOptionalDepUnavailable` — the two codes share semantics (optional sibling-plugin runtime absent) but distinct discriminators so AI clients can route token-related failures separately from EffectSurface failures.

- **`mesh.import_mesh` skeletal mesh + animation import support** — PR [#58](https://github.com/tumourlove/monolith/pull/58) by **@4698to**. The action gains two optional parameters that widen the import surface without breaking existing static-mesh callers: `import_as_skeletal: bool=false` (when true, the FBX importer is configured to produce a `USkeletalMesh` instead of a `UStaticMesh` — auto-resolves rig + skeleton hierarchy from the FBX), and `import_animations: bool=false` (when true and the source FBX contains animation tracks, additionally imports the bundled `UAnimSequence` assets alongside the mesh). Schema-only widening — no new action registered, the existing single `mesh.import_mesh` handler dispatches on the new params. Silent-promote behaviour: if `import_animations=true` is requested but the FBX carries no anim tracks, the action succeeds and reports `animations_imported: 0` rather than erroring — callers needing strict animation presence must inspect the count post-call. Full per-param semantic table lives in [`specs/SPEC_MonolithMesh.md`](Docs/specs/SPEC_MonolithMesh.md) §Import. Closes the prior workaround of authoring a transient FBX import factory via `editor.run_python` for cross-skeleton retarget flows.

- **`niagara.{get_system_summary,get_emitter_summary}` semantic-detail surface + `niagara.validate_system` event-chain reasoning** — PR [#60](https://github.com/tumourlove/monolith/pull/60) by **@middle233**. Both summary actions gain an optional `detail_level: "compact" | "full"` parameter (default `"compact"`). Compact returns the existing terse payload plus per-emitter `role_hint`, `spawn_location_mode`, `requires_persistent_ids`, `consumed_events[]` / `generated_events[]` summary fields; full additionally emits per-emitter `incoming_events[]`, `outgoing_links[]`, `event_generators[]`, `location_modules[]`, `semantic_notes[]`, plus system-level `inter_emitter_link_count` + `independent_burst_emitters[]` + `inter_emitter_topology[]`. `validate_system` now reasons about inter-emitter event chains: walks the system topology once via `CollectTopologyEdges`, classifies each emitter's role from a name-substring + module-graph topology heuristic (`event_source` / `event_receiver` / `burst_receiver` / `independent_burst` / `shell_event_source` / `trail_follower` / `trail_or_ribbon` / `independent_emitter`), surfaces unresolved `SourceEmitterID` warnings, warns when a receiver consumes an event its named source does not generate (`GenerateDeathEvent` / `GenerateLocationEvent` / `GenerateCollisionEvent` module-name probes), and emits `requires_persistent_ids` guidance for any emitter participating in an event chain. Schema-only changes for all three actions — no count delta (niagara stays 109). Maintainer hardening on top of the PR: (1) **O(N) `AnalyzeEmitterSemantic` cache** in `HandleValidateSystem` — the PR called `AnalyzeEmitterSemantic` once per emitter in the outer validation loop AND once per source-emitter in the inner event-chain lookup, producing O(N^2) graph walks on event-heavy many-emitter systems. Replaced with a single pre-pass that populates a `TMap<FGuid, FMonolithNiagaraEmitterSemantic>` keyed by emitter handle GUID (same key used by the serialised `incoming_events[].source_emitter_id` field, so the lookup matches the payload contract exactly); inner loop is now `SemanticCache.Find(SourceGuid)`. (2) **Dead-branch drop** in the new `GetGraphForHandleUsage` anon-ns helper — the PR included a `SystemSpawnScript / SystemUpdateScript` switch case that fell through to `GetSystemSpawnScript()` (never returning the Update graph), but the only caller `CollectEmitterModules` iterates emitter-stage usages only — removed the dead branch to keep the helper honest. Design-notes block landed in [`SPEC_CORE.md` §14](Docs/SPEC_CORE.md#14-niagara-summary--validation-semantics).

- **`monolith_guide` MCP action — section-keyed editorial cross-namespace guide for AI agents.** New `guide` action in the `monolith` meta-namespace (`monolith` namespace 4 → 5: `discover`, `status`, `update`, `reindex`, `guide`), backed by a new `FMonolithGuideTool` static class in `MonolithCore`. Serves a hybrid payload: hand-authored `Docs/MONOLITH_GUIDE.md` (loaded via `FFileHelper`, cached behind a session-lived `FCriticalSection`-guarded `TOptional<FString>`, split on `^## ` H2 headers) plus a **live registry overlay** — per-namespace action counts from the running `FMonolithToolRegistry` and the plugin version, so counts always match the live build. Six sections: `onboarding`, `recipes`, `decisions`, `errors`, `skills_map`, `gotchas`. Call `monolith_guide()` for the full index + all sections, or `monolith_guide(section="recipes")` to return a single section and bound context cost; an unknown section returns a validation error listing the valid keys. Audience is **external public-Monolith users** with no project `CLAUDE.md`, private skills, or agent registry. Deliberately omits a pipelines section (cross-linked to [`SPEC_CORE.md` §13](Docs/SPEC_CORE.md#pipelines), not re-authored) and a per-namespace action table (that is `SPEC_CORE.md` §12 + `Docs/references/MCP.md`); `skills_map` points at `Skills/<topic>/SKILL.md` rather than inlining bodies. **Pull-only, zero per-success-call cost** — no success response carries guide content; the only breadcrumb is a single `guide_hint` string on the no-filter `monolith_discover()` response. Offline parity via `monolith_query.exe monolith guide`. The markdown cache refreshes on editor restart (no live file-watcher).

- **Dataset read/edit ergonomics — 17 new `blueprint` actions for round-trip authoring of DataTables, CurveTables, and StringTables.** LLM-friendly read → edit → write loop for the three table asset types, all engine-generic (reflection + string class/struct resolution), zero sibling-plugin coupling, zero new module deps. Reuses the MonolithCore reflection framework (`DescribeStruct` for inline schema, the `FDryRunReport` shape for write previews). **DataTable (8):** `read_data_table` (rows plus the `RowStruct` schema inline), `describe_data_table_schema` (schema only), `set_data_table_rows` (bulk upsert/add/update with `dry_run` + `strict`, per-field `{path, current, proposed, ok, reason}` reporting, one `BroadcastPostChange` per call), `remove_data_table_row` / `rename_data_table_row` / `duplicate_data_table_row` (row CRUD via `FDataTableEditorUtils`), `export_data_table` (JSON or CSV via `GetTableAsJSON` / `GetTableAsCSV`), `import_data_table` (JSON or CSV via `CreateTableFromJSONString` / `CreateTableFromCSVString`, REPLACE semantics with a `RowStruct` guard). **CurveTable (5):** `read_curve_table` (rich or simple key dump — time/value/interp/tangents), `set_curve_table_keys` (replace or merge keys, respects the empty-table rich/simple mode lock), `add_curve_table_row` / `remove_curve_table_row` / `rename_curve_table_row`. **StringTable (3):** `read_string_table` (namespace + key/source enumeration), `set_string_table_entries` (upsert/replace + namespace), `remove_string_table_entry`. **DataAsset (1):** `seed_data_asset` (create + `bulk_fill` populate in one atomic call). DataAssets otherwise round-trip through the existing `bulk_fill_query` (`apply`) + `describe_query` (`schema`) — no extra read/write action needed, documented in the per-module SPEC. New files: `MonolithBlueprintDataTableActions.{h,cpp}`, `MonolithBlueprintCurveTableActions.{h,cpp}`, `MonolithBlueprintStringTableActions.{h,cpp}`; `seed_data_asset` in `MonolithBlueprintStructActions`.

- **UI/Blueprint MCP gap-closure — 9 new actions across four phases.** Engine-generic; foreign classes resolve by string/reflection, zero sibling-plugin coupling. **`ui` (5):** `set_widget_navigation_bulk` (apply N navigation-rule writes then compile once, vs the per-call compile of `set_widget_navigation`; per-entry failures non-fatal), `dump_widget_navigation` (read-only dump of per-direction `UWidget::Navigation` rules including Wrap/Stop/Escape that the Explicit-edge-only `audit_focus_chain` can't see), `convert_border_to_common` (in-place `UBorder` → `UCommonBorder` preserving variable identity, parent slot, and content child), `reparent_widget_root` (replace a Widget Blueprint root with a new `UPanelWidget`-derived class resolved by string, migrating children), `set_widget_is_variable` (first-class flip of `UWidget::bIsVariable` to mark/unmark a tree widget as an exposed Blueprint variable). The four CommonUI-surface actions are `#if WITH_COMMONUI`-gated. **`blueprint` (3):** `add_property_access` (author a `UK2Node_VariableGet/Set` reading/writing a UPROPERTY on an arbitrary foreign class resolved by string via `FMemberReference::SetExternalMember` + `AllocateDefaultPins`, so the value pin resolves to the property's real type instead of a wildcard — closes the cross-class variable get/set gap), `override_parent_function` (author a Blueprint override of an overridable parent function — including ones that RETURN a value, e.g. `UCommonActivatableWidget::BP_GetDesiredFocusTarget` → `UWidget*`, which `add_function` and the event-node form can't do), `save_dirty_assets` (save all currently-dirty Blueprint + Widget Blueprint packages in one sweep with a `path_prefix` filter — closes the data-loss window after a batch of dirtying edits). **`describe` (1):** `action_schema` (return a registered action's full param schema — names, types, required, defaults, aliases, descriptions — by `target_namespace` + `action`, so callers stop trial-and-erroring param names). Plus ergonomics that don't change the count: `get_variables include_bind_widgets` now enumerates BOTH C++ `BindWidget`/`BindWidgetOptional` refs AND pure-Blueprint `bIsVariable` tree widgets (deduped), widget-context `CallFunction` resolution, NodeGuid-on-create across every node-creation path, `add_function`/`add_node` param aliases (`function_name`, `function_class`, `member_class`, `pos`), and a clear `get_widget_tree` error when `asset_path` is empty/missing.

### Fixed

- **MonolithUI Tier 1 correctness fixes — 6 fixes across the always-on + CommonUI surface.** (1) `MonolithUIStyleService` hash-cache mis-keying — the dedup cache was keying on object identity instead of content hash, so two structurally-identical style payloads got cached under different keys and Style Service stats over-reported `unique_styles` while under-reporting cache-hit ratio. (2) CommonUI button allowlist additions — `UCommonButtonBase` missing properties (`MinPaddingDesired`, `bAutoCollapse`, `HoveredAudio`) now writable through `set_widget_property`. (3) Reduce-motion gate diagnostic improvement — when the project's reduce-motion setting is unset, `wrap_with_reduce_motion_gate` now surfaces a structured `reason` instead of failing with a generic "setting not found" error. (4) `create_bound_action_bar` gains an optional `action_button_class` parameter — callers can now author a bound action bar with a custom button class in one call instead of authoring with the default class and patching afterward. (5) `compile_widget` now surfaces `errors[]` and `warnings[]` arrays in the response — the older boolean-only return shape masked recoverable compile warnings that callers needed to see. (6) `set_widget_property` accepts `value` as an alias for `property_value` — closes the foot-gun where callers swapped between read (`get_widget_property` returns under `value`) and write (which required `property_value`) and silently got nothing written.

- **UserDefinedEnum fields inside a UserDefinedStruct now surface `enum_values` in schema and accept display-name writes — were previously reported as a bare `int32`.** A UserDefinedEnum field inside a UserDefinedStruct compiles to a plain numeric `FProperty` with no `Enum` association (`UUserDefinedEnum` is `ECppForm::Namespaced`; the KismetCompiler only emits `FEnumProperty` for `EnumClass`), so the reflection walker reported it as `int32` with no enumerators and writes required the raw integer index. The walker now recovers the `UEnum` from editor-only UDS metadata (`FStructureEditorUtils::GetVarDescByGuid` → `SubCategoryObject`): `DescribeStruct` emits the recovered enumerators (friendly display names) and the enum's name as `type_name`, improving the schema for `read_data_table`, `describe_data_table_schema`, every `bulk_fill`/`describe` adapter, and `describe_query("schema")`. A shared resolver (`ResolveUserDefinedEnumToken`) maps an incoming display or authored name to the enum's integer value before `ImportText`, with bare-int back-compat, wired into the `set_data_table_rows` and `add_data_table_row` write paths. Robust `_MAX` sentinel handling (`IsAutoMaxSentinel`) so enums without a sentinel never drop a real value. Native `FEnumProperty` / `FByteProperty`-with-enum paths untouched (no regression). Editor-only (`#if WITH_EDITOR`), no new module deps.

- **`blueprint.create_user_defined_enum` dropped the last enumerator of every enum it created — now authors all N.** A freshly created `UUserDefinedEnum` starts with ZERO user enumerators (index 0 is already the auto `_MAX` sentinel; `NumEnums() == 1`). The old authoring loop ran `i = 1..N-1`, calling `AddNewEnumeratorForUserDefinedEnum` only N-1 times, then the display-name loop wrote the Nth name onto the `_MAX` slot — `SetEnumeratorDisplayName` bounds-checks only `idx < NumEnums()`, so it silently produced an orphaned DisplayName. Net effect: every enum created via this action lost its LAST value — present only as an orphan display name, invisible at runtime (`NumEnums`, `ImportText`, the reflection walker). Fixed to author N enumerators (`i = 0..N-1`) so real entries occupy `0..N-1` and the `_MAX` sentinel lands at N; display-name and read-back loops now address all N real entries. Verified live: a 3-value enum reports `internal_name` for all three and resolves a display-name write of the last value.

- **NodeGuid correctness — every MCP node-creation path now assigns a valid `NodeGuid` ([gap #15](https://github.com/tumourlove/monolith/issues/15)).** `add_node`, `add_event_node`, `add_timeline`, `promote_pin_to_variable`, `add_comment_node`, and `add_property_access` now call `UEdGraphNode::CreateNewGuid()` so authored nodes carry valid GUIDs and no longer risk invalid-GUID warnings on compile/save.

### Changed

- **`animation.add_anim_graph_node` now supports arbitrary concrete custom AnimGraph node classes** via an optional `node_class` parameter, while preserving the existing built-in `node_type` aliases. The action resolves loaded `UAnimGraphNode_Base` subclasses by full path or unique short/class name, rejects abstract/non-AnimGraph/ambiguous/schema-incompatible classes before mutation, and keeps stock node aliases available for release builds.

- **`niagara.get_emitter_summary` `event_handlers[]` array removed — breaking shape change** ([PR #60](https://github.com/tumourlove/monolith/pull/60) by **@middle233**). The legacy `event_handlers[]` payload (one entry per `FNiagaraEventScriptProperties` carrying `{event_name, source_emitter_id}`) is superseded by two richer surfaces emitted by the new semantic-detail pipeline: `consumed_events[]` (canonicalised event-name list — `DeathEvent` / `LocationEvent` / `CollisionEvent` — emitted at both `compact` and `full` detail levels) and `incoming_events[]` (full per-edge topology array with `source_emitter_name`, `source_emitter_id`, `execution_mode`, `spawn_number`, `max_events_per_frame`, etc. — `full` detail level only). Callers reading `event_handlers[].source_emitter_id` migrate to `incoming_events[].source_emitter_id` (`full` only) or `consumed_events[]` for the canonicalised list. All other existing `get_emitter_summary` fields preserved (additive elsewhere).

- **15 central error messages in MonolithCore (HTTP server + tool registry) now carry inline recovery guidance.** The recovery hints fold directly into the existing `error.message` / `ErrorMessage` text at each of the 15 central error sites (HTTP request parse/dispatch + registry namespace/action lookup) — e.g. an unknown-namespace error now suggests checking the `WITH_*` compile-time gate, a malformed-request error names the expected shape. **No schema change, no envelope change**: no new field on `FMonolithActionResult` / `FMonolithActionInfo`, no `RegisterAction(...)` signature change, no per-success-call cost. MCP clients parsing the error text simply see longer, more actionable messages. Per-handler error text across the in-tree modules is unchanged — only the 15 central sites were salvaged.

### Internal

- **Phase 5 SPEC backfill: 8 per-namespace SPECs gained a "Bulk Fill & Describe Surface (2026-05-11)" section** documenting their adapter's `fill_kind` catalogue, sample tree, adapter-specific quirks, and v1.1 follow-ups: `SPEC_MonolithAI.md`, `SPEC_MonolithNiagara.md`, `SPEC_MonolithMaterial.md`, `SPEC_MonolithAudio.md`, `SPEC_MonolithMesh.md`, `SPEC_MonolithAnimation.md`, `SPEC_MonolithLogicDriver.md`, `SPEC_MonolithComboGraph.md`. The pre-existing `SPEC_MonolithGAS.md`, `SPEC_MonolithBlueprint.md`, and `SPEC_MonolithUI.md` sections renamed to match the canonical heading.

- **Neutralized private sibling-plugin references in shipping comments.** Three comments in `MonolithUI` source named private sibling plugins by path/name (`MonolithISX` adapter paths plus an internal dev context) — these files are new in this release window and would publish for the first time. Replaced the specific private references with generic per-namespace-adapter phrasing; the technical rationale is preserved. No code change.

- **Action count: ~1344 in-tree actions across 19 namespaces, closing the v0.15.0 window.** A mid-window live snapshot via `monolith_discover()` on 2026-05-11 read 1540 total across 23 namespaces (in-tree 1317 across 19; sibling-plugin total 223 = `claudedesign` 11 + `inventory` 158 + `steam` 28 + `substance` 26). The late-window additions land another +27 in-tree to reach ~1344: `blueprint` +20 (the 17 dataset read/edit actions plus `add_property_access` / `override_parent_function` / `save_dirty_assets`), `ui` +5 (the Phase 3/4 gap actions plus `set_widget_is_variable`), `describe` +1 (`action_schema`), and `monolith` meta +1 (`guide`). Per the Action Count Discipline, the advertised public count EXCLUDES the sibling-plugin namespaces above — they are NOT in the public release zip. Counts re-verified against the release-candidate build; authoritative per-namespace breakdown in [`Docs/SPEC_CORE.md` §12](Docs/SPEC_CORE.md#12-action-count-summary). (A pre-existing `ui`/GAS-alias double-count in the headline `19-namespace` figure is out of scope here; a holistic count audit is deferred.)

### Contributors

Big thanks to **@4698to** for [PR #58](https://github.com/tumourlove/monolith/pull/58) (`mesh.import_mesh` skeletal-mesh + animation import params) and to **@middle233** for [PR #60](https://github.com/tumourlove/monolith/pull/60) (event-aware Niagara summary semantics + `validate_system` event-chain reasoning). Author attribution preserved on every cherry-picked commit.

## [0.13.0] - 2026-04-18

### Added

- **MonolithAudio module shipped** — 81 actions across Phases 0-2: Sound asset CRUD (15), query/search (10), batch operations (10), Sound Cue graph building (21), MetaSound Builder API integration (25). Power actions: `build_sound_cue_from_spec`, `build_metasound_from_spec`, `apply_audio_template`. MetaSound features gated on `WITH_METASOUND` (graceful degradation when absent). Module had been completed + tested internally on 2026-04-08; v0.13.0 is its public debut.
- **Indexer RAM tier auto-detect** — `FMonolithMemoryHelper` picks memory budget + batch sizes from installed RAM: 64+ GB → 32768 MB / deep=8 / post=4; 32+ GB → 16384 MB / deep=8 / post=4; 16 GB → 6144 MB / deep=4 / post=2; <16 GB → 3072 MB / deep=2 / post=1. Settings defaults changed to `0` (auto-detect sentinel) for `MemoryBudgetMB`, `DeepIndexBatchSize`, `PostPassBatchSize`. Override via Project Settings > Monolith > Indexing > Performance. Tier logged once per editor session on first index run.

### Fixed

- **Indexer OOM + reentrant texture compiler crash on large projects** ([#16](https://github.com/tumourlove/monolith/issues/16)) — deep-index batches could exhaust physical RAM or re-enter `FTextureCompilingManager::ProcessAsyncTasks`, crashing the editor on large projects (>20 GB content). Fix introduces `FAssetCompilingManager::FinishAllCompilation()` guards before each batch, forced GC between batches, Slate-safe yields, emergency pause when available memory drops below 2 GB, and honors the async notification Cancel button. Shipped as PR [#17](https://github.com/tumourlove/monolith/pull/17) from **@alakangas**. Reported by **@MAYLYBY**.

### Changed

- **`bLogMemoryStats` default flipped to `false`** — opt in when debugging indexer memory behavior. Keeps shipped-project logs quiet.

### Credits

- **@alakangas** — PR [#17](https://github.com/tumourlove/monolith/pull/17) (indexer OOM + reentrant compiler crash fix)
- **@MAYLYBY** — issue [#16](https://github.com/tumourlove/monolith/issues/16) (detailed crash report that drove the fix and uncovered the low-spec regression addressed by the RAM tier auto-detect)

Full diff: [v0.12.1...v0.13.0](https://github.com/tumourlove/monolith/compare/v0.12.1...v0.13.0)

## [0.12.1] - 2026-04-03

### Fixed

- **UE 5.7 compatibility** — resolved deprecated API usages causing C2220 in non-unity builds ([#12](https://github.com/tumourlove/monolith/issues/12))
- **Non-unity build** — fixed symbol collisions across 8 files (module-prefixed anonymous helpers)
- **ComboGraph log category** — proper extern declaration, no duplicate defines
- **Uninitialized variables** — zero-initialized `FVector` locals

### Improved

- StateTree schema resolution with multiple fallback paths
- UI animation: binding helpers, transform/color component keyframes, GUID bookkeeping
- UI param handling: safer required/optional field accessors, duplicate-asset guard

## [0.12.0] - 2026-04-01

Biggest release yet: +310 actions (815 to 1125). Two new domain modules (MonolithAI, MonolithLogicDriver), ComboGraph expansion. Python-to-C++ port of standalone tools. 14 skills (up from 12).

### Added

**MonolithAI (229 actions) — AI Asset Manipulation**

The most comprehensive AI tooling available through any MCP server. 229 actions across 15 categories, 24K lines C++, 30 files. Full lifecycle management for Behavior Trees, Blackboards, State Trees, EQS, Smart Objects, AI Controllers, AI Perception, Navigation, Runtime, Scaffolds, Discovery, and Advanced categories.

Crown jewels: `build_behavior_tree_from_spec` and `build_state_tree_from_spec` — hand the AI a JSON description and it builds the entire asset programmatically. Conditional on `#if WITH_STATETREE` and `#if WITH_SMARTOBJECTS` (required, both ship with UE). Optional: `#if WITH_MASSENTITY` and `#if WITH_ZONEGRAPH` for large-scale AI.

**MonolithLogicDriver (66 actions) — Logic Driver Pro State Machines**

Full integration with Logic Driver Pro. SM CRUD, graph read/write, node configuration, runtime/PIE control, JSON spec import/export, scaffolding (door controller, health system, AI patrol, dialogue system, elevator, puzzle, inventory), component management, text graph visualization, discovery. Reflection-only integration (no direct C++ API linkage) — works with any Logic Driver Pro version. Conditional on `#if WITH_LOGICDRIVER` with 3-location Build.cs detection. 2 new skills: `unreal-logicdriver`, `unreal-combograph`.

**MonolithComboGraph expanded (12 to 13 actions)**

Added `auto_layout` action for combo graph node arrangement.

**Standalone C++ Tools (Python-to-C++ port)**

Two standalone C++ executables replace the Python scripts. Zero Python dependency at runtime.

- **`monolith_proxy.exe`** (473KB) — MCP stdio-to-HTTP proxy. Full feature parity with `monolith_proxy.py`: JSON-RPC, health poll, tool dedup, editor query splitting, action allowlist/denylist. Built with WinHTTP + nlohmann/json, zero UE dependency. Source: `Tools/MonolithProxy/monolith_proxy.cpp` (775 lines).
- **`monolith_query.exe`** (1.8MB) — Offline DB query tool. Replaces `monolith_offline.py` AND `MonolithQueryCommandlet`. 14 actions: 9 source + 5 project. Built with sqlite3 amalgamation, zero UE dependency, instant startup. Source: `Tools/MonolithQuery/monolith_query.cpp` (1080 lines).

Python scripts remain as deprecated fallbacks. `MonolithQueryCommandlet` deleted (the standalone exe is faster).

### Changed

- Total: 815 -> 1125 actions across 15 modules (was 13), exposed through 18 MCP tools (was 15)
- Blueprint: 86 -> 88 actions
- ComboGraph: 12 -> 13 actions
- Skills: 12 -> 14 bundled with plugin
- `.mcp.json` proxy config: recommend `monolith_proxy.exe` over Python script
- Python is no longer required for any core functionality (only for optional project C++ source indexing)

---

## [0.11.0] - 2026-03-30

Massive expansion: +372 actions (443 to 815). Three new modules (MonolithMesh, MonolithGAS, MonolithBABridge). MCP auto-reconnect proxy for Claude Code. Optional module system for third-party plugin integrations. 12 skills (up from 9).

### Added

- **MonolithMesh (242 actions)** — 22 capability tiers: mesh inspection, scene manipulation, spatial queries, blockout, GeometryScript, horror spatial analysis, accessibility, lighting, audio/acoustics, performance, decals, level design, tech art, context-aware props, procedural geometry (furniture, horror props, structures, mazes, terrain), genre presets, encounter design, quality/polish. +45 experimental town gen (disabled by default).
- **MonolithGAS (130 actions)** — Complete Gameplay Ability System: abilities, attributes, effects, ASC, tags, cues, targeting, input, inspect, scaffold. 53/53 tests PASS. Optional GBA support for Blueprint AttributeSets.
- **MonolithUI (42 actions)** — Widget Blueprint CRUD, templates (HUDs, menus, settings, inventory), styling, animation, game scaffolding, accessibility.
- **MonolithBABridge** — Blueprint Assist integration via IModularFeatures bridge. Enhanced auto_layout when BA is installed.
- **MCP auto-reconnect proxy** — stdio-to-HTTP proxy keeps Claude Code sessions alive across editor restarts.
- **Optional module system** — `Build.cs` probe pattern for third-party plugins (GeometryScripting, BlueprintAssist, GBA).
- **3 new skills** — `unreal-mesh`, `unreal-ui`, `unreal-gas`.

### Changed

- Total: 443 -> 815 actions across 13 modules, exposed through 15 MCP tools
- Skills: 9 -> 12 bundled with plugin

---

## [0.10.0] - 2026-03-25

Massive expansion across all modules: +153 actions (290 to 443). Niagara nearly doubles with 31 new actions and 10 bug fixes. Blueprint and Animation get major expansions. Material function suite rounds out the material pipeline.

### Added

**Niagara (+31, 65 -> 96)**

- `add_dynamic_input` / `remove_dynamic_input` / `set_dynamic_input_value` / `get_dynamic_input_info` / `search_dynamic_inputs` -- full dynamic input CRUD
- `add_event_handler` / `remove_event_handler` / `list_event_handlers` -- event handler management
- `add_simulation_stage` / `remove_simulation_stage` / `list_simulation_stages` -- simulation stage CRUD
- `create_npc_system` / `add_npc_behavior` / `get_npc_info` / `set_npc_property` / `list_npc_templates` -- NPC particle system support
- `create_effect_type` / `get_effect_type_info` / `set_effect_type_property` -- effect type CRUD
- `list_available_renderers` / `set_renderer_mesh` / `configure_ribbon` / `configure_subuv` -- renderer helpers
- `diff_systems` -- diff two Niagara systems side-by-side
- `save_emitter_as_template` -- save an emitter as a reusable template
- `clone_module_overrides` -- clone module overrides between emitters
- `preview_system` -- trigger a system preview in the editor
- `get_available_parameters` / `get_module_output_parameters` -- parameter introspection
- `rename_emitter` -- rename an emitter within a system
- `get_emitter_property` -- read a single emitter property
- `export_system_spec` expanded -- now includes event handlers, sim stages, static switches, and dynamic inputs

**Blueprint (+20, 66 -> 86)**

- `auto_layout` -- Modified Sugiyama graph layout algorithm for automatic node arrangement
- 22 new actions including expanded node types, resolve improvements, DataTable field resolution
- `batch_execute` improvements for bulk operations

**Animation (+41, 74 -> 115)**

- 41 new actions covering expanded montage editing, blend space manipulation, skeletal mesh queries, and animation asset management

**Material (+9, 48 -> 57)**

- `create_material_function` / `build_function_graph` / `get_function_info` -- material function full suite
- `batch_set_material_property` / `batch_recompile` -- batch operations
- `import_texture` -- image file import as UTexture2D
- `list_material_instances` / `replace_expression` / `rename_expression` -- additional utilities

**Project (+2, 5 -> 7)**

- 2 new project index actions for deeper asset discovery

### Fixed

**Niagara (10 fixes)**

- `batch_execute` reads now return data correctly instead of silently succeeding
- Type validation on module inputs catches mismatched types before crash
- GUID collision fix when duplicating emitters with shared module references
- ShapeLocation race condition on freshly-created emitters with shape DIs
- Color curve fan-out when multiple emitters share the same curve keys
- NPC namespace routing fixed for NPC-specific actions
- `move_module` now preserves parameter overrides during reorder
- 3 test-driven fixes from Phase 1-6 testing

**Material (6 fixes)**

- `AssetTagsFinalized` renamed to match UE 5.7 API change
- 5 missing includes that caused compile failures on clean builds

**Blueprint (5 fixes)**

- DataTable UDS field resolution -- match by display name
- `resolve_node` expanded -- Self, MacroInstance, Return, generic fallback
- K2Node generic fallback -- strip U prefix for UObject name lookup
- Simplified templates -- removed broken function refs
- Code review cleanup -- dead code, magic numbers, perf, correctness

### Changed

- **Niagara** -- Action count 65 -> 96
- **Blueprint** -- Action count 66 -> 86
- **Animation** -- Action count 74 -> 115
- **Material** -- Action count 48 -> 57
- **Project** -- Action count 5 -> 7
- **Total** -- Action count 290 -> 443 (across 10 modules)

---

## [0.9.0] - 2026-03-19

+69 new actions (219 → 290 total), 60 bug fixes, 202 tests all pass.

### Added

**Blueprint (+20, 47 → 67)**

- `batch_execute` — dispatch multiple Blueprint operations in a single call
- `resolve_node` — resolve a node reference to its target (function, variable, etc.)
- `search_functions` — search functions and events by name across a Blueprint
- `get_node_details` — full detail dump for a single node (pins, defaults, metadata)
- `add_nodes_bulk` / `connect_pins_bulk` / `set_pin_defaults_bulk` — bulk graph operations in one call
- `scaffold_interface_implementation` — auto-generate stub event nodes for an unimplemented interface
- `add_timeline` / `add_event_node` / `add_comment_node` — new node types for `add_node`
- `get_function_signature` — return param list and return type for a Blueprint function
- `get_blueprint_info` — comprehensive Blueprint summary (class, interfaces, components, variable count)
- `get_event_dispatcher_details` / `remove_event_dispatcher` / `set_event_dispatcher_params` — event dispatcher management
- `validate_blueprint` (enhanced) — now detects unimplemented interfaces and duplicate events
- `promote_pin_to_variable` — promote a pin's value to a Blueprint variable
- `add_replicated_variable` — add a replicated variable with configurable RepNotify
- `add_node` (extended) — now supports cast node creation (`CastTo<ClassName>`)

**Material (+22, 25 → 47)**

- `auto_layout` — auto-arrange expression nodes in the material graph
- `duplicate_expression` / `replace_expression` — expression node management
- `list_expression_classes` — list all available material expression class names
- `get_expression_connections` / `get_expression_pin_info` — expression inspection
- `move_expression` / `rename_expression` — expression editing
- `get_material_properties` — return material-level properties (blend mode, shading model, etc.)
- `get_instance_parameters` / `set_instance_parameters` / `set_instance_parent` / `clear_instance_parameter` — material instance CRUD
- `list_material_instances` — find all material instances derived from a material
- `save_material` — explicitly save a material asset
- `update_custom_hlsl_node` — update the HLSL code on a CustomHLSL expression
- `create_material_function` / `build_function_graph` / `get_function_info` — material function authoring
- `batch_set_material_property` / `batch_recompile` — bulk material operations
- `import_texture` — import an image file as a UTexture2D asset

**Niagara (+17, 47 → 64)**

- `get_system_summary` / `get_emitter_summary` — high-level overview actions
- `list_emitter_properties` — list all editable UPROPERTY fields on an emitter asset
- `get_module_input_value` — read the current value of a single module input
- `configure_curve_keys` / `configure_data_interface` — data interface configuration
- `duplicate_system` / `create_emitter` — asset management
- `set_fixed_bounds` / `set_effect_type` — system-level configuration
- `export_system_spec` — export a system's full spec as JSON (reverse of `create_system_from_spec`)
- `add_dynamic_input` / `set_dynamic_input_value` / `search_dynamic_inputs` — dynamic input support
- `add_event_handler` — add an event handler stage to an emitter
- `validate_system` — validate for GPU/Light conflicts, missing materials, bounds warnings
- `add_simulation_stage` — add a simulation stage to a GPU emitter

**Animation (+12, 62 → 74)**

- `get_ikrig_info` / `add_ik_solver` — IKRig asset inspection and editing
- `get_retargeter_info` / `set_retarget_chain_mapping` — IK Retargeter support
- `get_control_rig_info` / `get_control_rig_variables` / `add_control_rig_element` — Control Rig support
- `get_abp_variables` / `get_abp_linked_assets` — Animation Blueprint inspection
- `add_state_to_machine` / `add_transition` / `set_transition_rule` — AnimBP structural writes

### Fixed

- **Blueprint** — 21 fixes: 5 crashes (null graph ref, invalid pin access, blueprint-not-compiled guard, interface scaffold on abstract classes, cast node creation), 7 logic bugs, 9 UX improvements
- **Material** — 11 fixes: `build_function_graph` node class resolution, `connect_expressions` direction detection, `get_material_parameters` missing static switch params, and others
- **Niagara** — 16 fixes: 2 crashes (`configure_data_interface` null DI, `add_event_handler` uninitialized receiver), 5 bugs, 9 UX improvements
- **Animation** — 12 fixes: 1 crash (`add_ik_solver` null pointer), 6 bugs, 5 UX improvements

### Changed

- Blueprint: 47 → 67 actions
- Material: 25 → 47 actions
- Niagara: 47 → 64 actions
- Animation: 62 → 74 actions
- Total: 220 → 290 actions

---

## [0.8.0] - 2026-03-15

Native C++ source indexer, marketplace content indexing, CDO properties, and project C++ source indexing. 3 community PRs from NRG-Nad. 220 actions total.

### Added

**Source — Native C++ indexer (no Python required)**
- Completely rewrote the engine source indexer in native C++ (4,119 lines). Engine source indexing now works out of the box — no Python install, no separate indexer script. Two indexing modes: full engine source on startup, incremental project-only via the new `trigger_project_reindex` action.
- New `MonolithQueryCommandlet` for offline source queries from the command line.
- New `trigger_project_reindex` action: triggers an incremental re-index of project C++ source from an MCP session. **(220 total actions)**

**Index — Marketplace plugin content**
- Auto-discovers installed marketplace and Fab plugins and indexes their content alongside project assets. Toggle with `bIndexMarketplacePlugins` in plugin settings.

**Index — Configurable content paths (#4)**
- `AdditionalContentPaths` setting for adding arbitrary extra content paths (e.g. external asset packs) to the project index. Credit: **NRG-Nad** ([#4](https://github.com/tumourlove/monolith/pull/4)).

**Blueprint — CDO property reader (#5)**
- New `get_cdo_properties` action: reads `UPROPERTY` defaults from any Blueprint CDO or `UObject` asset. Credit: **NRG-Nad** ([#5](https://github.com/tumourlove/monolith/pull/5)).
- New `FDataAssetIndexer`: deep-indexes DataAsset subclasses. 15 registered indexers total. `bIndexDataAssets` toggle in settings. Credit: **NRG-Nad** ([#5](https://github.com/tumourlove/monolith/pull/5)).

**Source — Project C++ source indexing (#6)**
- `Scripts/index_project.py`: indexes project C++ source into `EngineSource.db` alongside engine symbols. Incremental pipeline — only changed files are reprocessed. Source DB grows from ~1.8 GB to ~3.4 GB with a full project. Credit: **NRG-Nad** ([#6](https://github.com/tumourlove/monolith/pull/6)).

### Fixed

- **MonolithSource** — Improved error handling throughout the source indexer pipeline.
- **MonolithNiagara** — 5 bugs fixed: DI class auto-prefix, DI curve data in `get_module_inputs`, LinearColor/vector defaults, `disconnect_expression` targeted disconnection, `list_renderers` type short name.

### Changed

- MonolithBlueprint: 46 → 47 actions (`get_cdo_properties`)
- MonolithSource: 10 → 11 actions (`trigger_project_reindex`)
- Total: 219 → 220 actions
- Source indexing no longer requires Python for engine lookups. Python is only needed for optional project C++ source indexing.

---

## [0.7.3] - 2026-03-15

Blueprint module fully realized (6 → 46 actions). Niagara HLSL module creation implemented. Major Niagara, Material, and MCP reliability fixes. 218 actions total.

### Added

**Blueprint — 40 new write actions (6 → 46 total)**
- **Variables (7):** `add_variable`, `remove_variable`, `set_variable_default`, `set_variable_type`, `set_variable_flags`, `rename_variable`, `get_variable_details`
- **Components (6):** `add_component`, `remove_component`, `set_component_property`, `get_components`, `get_component_details`, `reparent_component`
- **Graph management (9):** `add_function_graph`, `remove_function_graph`, `add_macro_graph`, `remove_macro_graph`, `add_event_graph`, `remove_event_graph`, `get_functions`, `get_event_dispatchers`, `get_construction_script`
- **Nodes & pins (6):** `add_node`, `remove_node`, `connect_pins`, `disconnect_pins`, `get_pin_info`, `find_nodes_by_class`
- **Compile & create (5):** `compile_blueprint`, `create_blueprint`, `reparent_blueprint`, `add_interface`, `remove_interface`
- `add_node` now resolves common node class aliases (`CallFunction`, `VariableGet`, `VariableSet`, `Branch`, `Sequence`, `ForEach`) and tries `K2_` prefix automatically

**Niagara — HLSL module authoring (2 new)**
- **`create_module_from_hlsl`** — Creates a `UNiagaraScript` (module usage) with a CustomHlsl node and typed ParameterMap I/O pins. Inputs are exposed as overridable parameters — compatible with `get_module_inputs` and `set_module_input_value`. CPU and GPU sim targets supported.
- **`create_function_from_hlsl`** — Same as above in function usage context (reusable utility, direct typed pin wiring, no ParameterMap wrapper).
- Dot-containing pin names (e.g. `Module.Color`) rejected at creation time with clear guidance.

**Niagara — System controls & discovery (5 new)**
- **`set_system_property`** — Set system-level properties (e.g. `WarmupTime`, `bDeterminism`) via UE reflection. Any `UPROPERTY` on `UNiagaraSystem` is settable.
- **`set_static_switch_value`** — Set static switch inputs on module stack entries for compile-time code path control.
- **`list_module_scripts`** — Keyword search for available Niagara module script assets.
- **`list_renderer_properties`** — Lists all editable `UPROPERTY` fields on a renderer via reflection, with current values.
- **`get_system_diagnostics`** — Compile errors, warnings, renderer/SimTarget incompatibility flags, GPU/dynamic bounds warnings, per-script stats (op count, register count, compile status).

**MCP**
- `tools/list` now embeds per-action param schemas at session start — full documentation without calling `monolith_discover()` first.
- Registry-level required param validation: missing params return a clear error before the handler is called.

**Offline CLI**
- `Saved/monolith_offline.py` — pure Python (stdlib, zero deps) read-only CLI for querying the source and project DBs when the editor is not running. 14 actions across `source` and `project` namespaces.

### Fixed

**Niagara**
- `add_emitter` — emitters were not persisting in the saved asset. Fixed by switching to `FNiagaraEditorUtilities::AddEmitterToSystem()`.
- `create_system_from_spec` — failed with `failed_steps:1` on any spec with modules. Root cause: missing synchronous compile after each emitter add. Failed sub-operations now reported in `"errors"` array.
- `set_emitter_property` — SimTarget change caused "Data missing please force a recompile". Fixed with `PostEditChangeVersionedProperty` + `RebuildEmitterNodes` + `SynchronizeOverviewGraphWithSystem`.
- `set_module_input_value` / `set_module_input_binding` — were using stripped short names where the full `Module.`-prefixed name was required, causing namespace warnings on every Niagara compile.
- `get_module_inputs` — correctly deserializes `LinearColor` and vector defaults; returns real `FRichCurve` key data for curve DI inputs; works with CustomHlsl modules.
- `list_emitters` — now includes emitter GUID in output.
- `list_renderers` — now returns short renderer class name (e.g. `SpriteRenderer`) instead of full UClass path.

**Material**
- `set_expression_property` — now calls `PostEditChangeProperty` with the actual property; changes reflect without a manual recompile.
- `build_material_graph` — now auto-recompiles on success.
- `delete_expression`, `connect_expressions`, `disconnect_expression` — wrapped in `PreEditChange`/`PostEditChange` for correct undo history and editor updates.
- `disconnect_expression` — now accepts optional `input_name`/`output_name` for targeted disconnection.

**Blueprint**
- `add_node` — now resolves node class aliases and `K2_` prefix. Previously failed with class-not-found on all common node types.

**Core**
- `LoadAssetByPath` — queries Asset Registry first to prevent stale `RF_Standalone` ghost objects from shadowing recreated assets.

### Changed

- Blueprint action count 6 → 46
- Niagara action count 41 → 47
- Total action count 177 → 218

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
