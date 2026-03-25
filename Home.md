# Monolith Wiki

**One plugin. Every Unreal domain. Zero Python bridges.**

Monolith is an Unreal Engine 5.7 editor plugin that gives AI assistants full read/write access to your project through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io). 443 actions across 10 domains, exposed through 13 MCP tools. Native C++ — no Python runtime, no external dependencies, no bridge servers.

---

## What Can It Actually Do?

This isn't just an inspector. Monolith can read, write, create, and modify assets across every major UE domain. Here's the real scope:

### Blueprints (86 actions)
Full lifecycle management. Create Blueprints, add variables/components/functions/macros, wire up node graphs, set pin defaults, compile, and validate — all programmatically. Bulk operations let you add dozens of nodes and wire them in a single call. Auto-layout (Sugiyama algorithm) cleans up messy graphs. Interface scaffolding auto-generates stub events. CDO property reading gives you access to any UPROPERTY default on any Blueprint or UObject. Compare Blueprints, trace execution flow, search nodes across graphs. Data tables, UDS, UDE, event dispatchers with full CRUD. If you can do it in the Blueprint editor, you can do it through Monolith.

### Materials (57 actions)
Create materials, material instances, and material functions from scratch. Build entire material graphs programmatically from a JSON spec — expressions, connections, properties, all in one call. Write custom HLSL nodes. Import textures from disk directly into UE assets. Full material instance lifecycle — create, set parameters (scalar/vector/texture/static switch), reparent, clear overrides, find all instances of a parent. Render previews to PNG. Validate graphs for islands, broken references, and duplicate parameters. Batch operations across multiple materials. Export/import material graphs as JSON for templating or migration.

### Animation (115 actions)
The deepest animation tooling available through MCP, period. Sequences, montages, blend spaces, aim offsets, composites — full CRUD on all of them. Montage section management, slot configuration, blend settings. Blend space sample manipulation with skeleton validation. Animation Blueprint inspection and structural writes — read state machines, transitions, blend nodes, graphs, variables, then add states, add transitions, and set transition rules. PoseSearch integration — read schemas, manage databases, add/remove sequences, get stats. IK Rig and Retargeter inspection and configuration. Control Rig hierarchy manipulation — add bones, controls, nulls. Skeleton management with socket CRUD, virtual bones, curve editing. Notify CRUD with track management. Bone track key manipulation for procedural animation. This covers the entire UE animation pipeline from raw sequences to runtime ABP logic.

### Niagara VFX (96 actions)
Comprehensive particle system control. Create systems and emitters from scratch, or build complete systems from a declarative JSON spec. Full module stack management — add, remove, move, enable/disable modules with override-preserving reorder. Set any module input by value, parameter binding, or dynamic input. Dynamic input full lifecycle — search available DI scripts, attach them, configure their sub-inputs, read the tree, remove them. Event handler and simulation stage CRUD for advanced GPU workflows. Create custom Niagara modules and functions directly from HLSL source — no editor graph wiring needed. Renderer management with mesh, ribbon, and SubUV presets. Data interface configuration with JSON array/struct support. Parameter discovery and binding trace. System validation catches GPU+Light conflicts, missing materials, and bounds issues. Export any system as a full JSON spec for diffing, templating, or version control. Batch operations with read optimization. NPC particle system support (5 dedicated actions). Effect type management.

### UI / UMG (42 actions)
Widget Blueprint CRUD with a template system that scaffolds complete, functional UI from a single call. Pre-built templates for HUDs, main menus, settings screens, dialog boxes, loading screens, inventory grids, save/load menus, and toast notifications. Styling system for consistent theming. Widget animation support. Game-level scaffolding actions that generate settings, save systems, audio managers, input rebinding, and accessibility configurations. Built-in accessibility audit. This isn't just creating empty widget Blueprints — the templates produce real, wired-up UI with proper hierarchy, bindings, and event handling.

### Editor Tools (19 actions)
Trigger UBT builds and Live Coding compiles. Read build errors, compile output, and crash context. 10,000-entry log ring buffer with full-text search, category filtering, and verbosity control. Scene capture to disk. Texture import. Flipbook stitching from sprite sheets. Viewport info queries.

### Config / INI (6 actions)
Full config resolution — resolve any setting to its effective value, get a multi-layer breakdown showing which INI file wins, diff against engine defaults, search across all config files. Useful for debugging why a setting isn't taking effect when you've got 5 layers of INI overrides fighting each other.

### Engine Source Index (11 actions)
1M+ C++ symbols indexed natively — no Python, no external tools. Read full class source or just the member list. Search symbols across the entire engine. Traverse call graphs (callers and callees). Walk class hierarchies. Get module info. Read raw source files by path. All of this works offline against a local SQLite database, so it's fast and doesn't need network access. Optional project C++ indexing adds your own source alongside engine symbols.

### Project Index (7 actions)
FTS5 full-text search across every indexed asset in your project, including marketplace plugins. Bidirectional dependency tracing. Filter by type with pagination. Deep asset details — nodes, variables, connections. Covers 9,500+ assets out of the box with automatic indexing on editor startup.

---

## Architecture

Monolith uses a **namespace dispatch pattern**. Instead of registering 443 individual MCP tools (which would overwhelm any AI client's context window), it exposes 13 tools. Each domain has a single `{namespace}_query(action, params)` entry point. Call `monolith_discover()` to see everything available — it returns full parameter schemas per action, so your AI client knows exactly what to pass without guessing.

The plugin runs as an HTTP server inside the Unreal Editor (default port 9316). No sidecar process, no bridge, no relay. The MCP connection is direct — your AI client talks to the editor.

Every action is self-documenting. Parameter schemas are embedded in `tools/list` at session start, so clients with tool schema support get full documentation automatically.

---

## About This Project

Monolith is a solo hobby project. It started as a simple source indexer so I could look up UE C++ APIs from Claude Code while working on a personal project. That turned into a Blueprint inspector, then a material editor, then a Niagara tool — and eventually it made more sense to consolidate everything into one plugin rather than juggle half a dozen separate MCP servers.

A lot of the features were added specifically to help newer developers and Blueprint-only users get more out of AI tooling with Unreal Engine. Most of the actions were originally built and proven in Python MCP servers before being ported to native C++ — so the functionality is solid, it's just the C++ side that's catching up on test coverage.

I work full-time, so this gets built in whatever spare time I can find. All features work — it's just a matter of time before each one gets formally tested and documented in the new C++ codebase. If something's rough around the edges, that's why. Bug reports are always welcome, and I'll get to them as fast as I can.

If you find Monolith useful and want to help keep it going, [sponsorships are appreciated](https://github.com/sponsors/tumourlove). No pressure — just nice to know people are getting value out of it.

---

## Pages

### Getting Started
- [[Installation]] — Step-by-step setup for any UE 5.7+ project
- [[Configuration]] — Plugin settings, port, module toggles
- [[Connecting Your AI]] — Claude Code, Cursor, and other MCP clients
- [[Engine Source Index]] — Optional Python indexer for C++ API lookups

### Reference
- [[Tool Reference]] — All 10 namespaces and 443 actions
- [[Auto-Updater]] — How the built-in update system works
- [[Skills]] — Claude Code workflow skills bundled with Monolith

### Status
- [[Test Status]] — Current test matrix with pass/fail status
- [[Changelog]] — Version history

### Troubleshooting
- [[FAQ]] — Common problems and solutions
