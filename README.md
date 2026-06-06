<p align="center"><img src="https://raw.githubusercontent.com/ArtificerMCP/issue-tracker/main/assets/artificer-lockup.png" alt="Artificer — MCP for Unreal Engine" width="640"/></p>

# Artificer MCP — Documentation

**Artificer MCP** is a client-agnostic [Model Context Protocol](https://modelcontextprotocol.io) server embedded in the Unreal Engine 5.7 editor: any MCP client (Claude Code, Cursor, Cline, or your own agent) authors Blueprints, Levels, Widgets, AnimBPs, Montages, DataTables, and Materials through **one declarative `apply` verb per resource** — with strict validation, atomic rollback, and a built-in PIE verify loop.

> 📦 These same docs are **served by the plugin itself** over MCP (`get_authoring_doc` / `doc://` resources) — a connected agent never needs this site. It exists for humans, search, and pre-purchase reading. This repo is a published copy; the source of truth ships inside the plugin.

## Start here

| Doc | What it covers |
|---|---|
| [**quickstart.md**](quickstart.md) | The golden-path workflow + top-20 gotchas (~2k tokens — covers most sessions) |
| [SKILL.md](SKILL.md) | The full index: every resource, principles, the cheat sheet |

## API reference

| Doc | Resource |
|---|---|
| [api-blueprint.md](api-blueprint.md) | Blueprints — components, variables, functions (+locals), graphs, timers, input |
| [api-widget.md](api-widget.md) | Widget Blueprints — trees, slots, BP-side logic |
| [api-animmontage.md](api-animmontage.md) | Anim Montages — segments, notifies, sections |
| [api-material.md](api-material.md) | Materials — expression graphs + Material Instances |

## Engine behavior notes

A graph that compiles clean can still do nothing at runtime — read these before authoring gameplay:

| Doc | Topic |
|---|---|
| [runtime/lifecycle.md](runtime/lifecycle.md) | BeginPlay/Tick/timers, spawning, pure-chain re-evaluation |
| [runtime/pawns-movement.md](runtime/pawns-movement.md) | Possession, controllers, movement |
| [runtime/collision.md](runtime/collision.md) | Overlaps, hits, object types |

## Links

- 🐛 **Bug reports / feature requests / friction**: [ArtificerMCP/issue-tracker](https://github.com/ArtificerMCP/issue-tracker) — agents using Artificer are taught to offer filing here (with your approval) when they hit tooling problems
- 🏪 Fab listing: coming soon
