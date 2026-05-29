# Engine Source Index

Monolith includes a **native C++ source indexer** that runs automatically on editor startup. No Python, no external tools, no setup required. It indexes the entire UE engine source tree into a local SQLite database, enabling instant API lookups, call graphs, and class hierarchy queries.

## How It Works

1. **Automatic on startup** — The native indexer runs inside the editor when it first launches. No separate script to run.
2. **1M+ symbols indexed** — 62K class definitions, 37K inheritance links, full call graphs.
3. **Database** — Stored in `Saved/Monolith/EngineSource.db` (~1.8 GB for engine only).
4. **Fully offline** — All queries run against the local SQLite database. No network access needed.

## Available Actions (11)

| Action | Description |
|--------|-------------|
| `read_source` | Full source code for any class (or `members_only` mode for just the interface) |
| `find_references` | Type references across the engine codebase |
| `find_callers` | Who calls a given function |
| `find_callees` | What a function calls |
| `search_source` | Full-text search across all indexed source |
| `get_class_hierarchy` | Ancestors and descendants with configurable depth |
| `get_module_info` | Module path, type, file count, key classes |
| `get_symbol_context` | Definition with surrounding context lines |
| `read_file` | Raw source file by relative path |
| `trigger_reindex` | Re-run the engine source indexer |
| `trigger_project_reindex` | Incremental re-index of project C++ source |

## Optional: Index Your Project's C++ Source

Engine source indexing is automatic. If you also want your own project's C++ source indexed (so `find_callers`/`find_callees`/`get_class_hierarchy` span your project code too):

1. Install **Python 3.10+**
2. Run `python Plugins/Monolith/Scripts/index_project.py` from your project root
3. Your source gets added to `EngineSource.db` alongside engine symbols
4. Database grows from ~1.8 GB to ~3.4 GB with a full project
5. To re-run without leaving the editor: `source_query("trigger_project_reindex")`

The project indexer is incremental — only changed files are reprocessed on subsequent runs.

## Offline Queries (Editor Not Running)

When the editor is down, use the standalone `monolith_query.exe` to query the same databases. Zero UE dependency, instant startup.

```bash
# Search engine source
Plugins/Monolith/Binaries/monolith_query.exe source search_source FCharacterMovementComponent --limit=5

# Read a class
Plugins/Monolith/Binaries/monolith_query.exe source read_source ACharacter --max-lines=50

# Class hierarchy
Plugins/Monolith/Binaries/monolith_query.exe source get_class_hierarchy ACharacter --depth=3 --direction=down

# Project asset search
Plugins/Monolith/Binaries/monolith_query.exe project search damage --limit=10
```

`monolith_offline.py` (`Scripts/monolith_offline.py`) is a maintained stdlib-only dev fallback for the exe, kept byte-identical to it. Both offline tools serve the full Reflection-Intelligence surface (cppreflect, network, decision, risk) byte-identical to the live MCP server. The exe auto-detects database paths relative to its own location.

## Usage Tips

- **Always use `source_query` when debugging** — never guess UE API signatures, include paths, or function names
- **`read_source` with `members_only: true`** — returns the class interface without function bodies, much more compact
- **`find_callers`/`find_callees`** — great for understanding how engine systems interact
- **`get_class_hierarchy`** — trace inheritance from any class up or down the tree
