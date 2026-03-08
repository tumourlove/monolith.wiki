# Monolith Wiki

**One plugin. Every Unreal domain. Zero Python bridges.**

Monolith is an Unreal Engine editor plugin that gives AI assistants full read/write access to your project through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io). 119 actions across 9 domains, exposed through ~14 namespace tools.

---

## About This Project

Monolith is a solo hobby project. It started as a simple source indexer so I could look up UE C++ APIs from Claude Code while working on a personal project. That turned into a Blueprint inspector, then a material editor, then a Niagara tool — and eventually it made more sense to consolidate everything into one plugin rather than juggle half a dozen separate MCP servers.

A lot of the features were added specifically to help newer developers and Blueprint-only users get more out of AI tooling with Unreal Engine. Most of the actions were originally built and proven in Python MCP servers before being ported to native C++ — so the functionality is solid, it's just the C++ side that's catching up on test coverage.

I work full-time as a truck allocator (11-hour days), so this gets built in whatever spare time I can find. All features work — it's just a matter of time before each one gets formally tested and documented in the new C++ codebase. If something's rough around the edges, that's why. Bug reports are always welcome, and I'll get to them as fast as I can.

If you find Monolith useful and want to help keep it going, [sponsorships are appreciated](https://github.com/sponsors/tumourlove). No pressure — just nice to know people are getting value out of it.

---

## Pages

### Getting Started
- [[Installation]] — Step-by-step setup for any UE 5.7+ project
- [[Configuration]] — Plugin settings, port, module toggles
- [[Connecting Your AI]] — Claude Code, Cursor, and other MCP clients
- [[Engine Source Index]] — Optional Python indexer for C++ API lookups

### Reference
- [[Tool Reference]] — All 9 namespaces and their actions
- [[Auto-Updater]] — How the built-in update system works
- [[Skills]] — Claude Code workflow skills bundled with Monolith

### Status
- [[Test Status]] — Current test matrix with pass/fail status
- [[Changelog]] — Version history

### Troubleshooting
- [[FAQ]] — Common problems and solutions
