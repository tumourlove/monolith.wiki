# Engine Source Index

The optional engine source indexer builds a local SQLite database of the entire UE C++ source tree, enabling API lookups, call graphs, and class hierarchy queries.

## Prerequisites

- Python 3.10+
- tree-sitter (`pip install tree-sitter tree-sitter-cpp`)

## Running the Indexer

```bash
cd Plugins/Monolith/Scripts/source_indexer
python -m indexer --clean
```

This parses the full engine source (~81K files) and builds a database with:
- 1.1M+ symbols
- 62K class definitions
- 37K inheritance links
- Full call graphs

The database is ~1.8 GB and stored in `Saved/Monolith/`.

## Available Actions

Once indexed, `source_query` provides 10 actions:

| Action | Status | Description |
|--------|--------|-------------|
| `read_source` | PASS | Full source code for any class |
| `read_source` (members_only) | PASS | Class members with bodies omitted |
| `find_references` | PASS | Type references across the codebase |
| `find_callers` | PASS | Who calls a function |
| `find_callees` | PASS | What a function calls |
| `search_source` | PASS | Full-text search across source |
| `get_class_hierarchy` | PASS | Ancestors and descendants |
| `get_module_info` | PASS | Module stats and key classes |
| `get_symbol_context` | PASS | Definition with surrounding context |
| `read_file` | PASS | Raw source file by path |
