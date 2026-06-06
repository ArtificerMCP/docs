---
name: artificer-mcp
description: Authoritative API surface for editing Unreal Engine 5.7 assets via Artificer MCP. One declarative `apply` verb per resource, strict validation, path-scoped multi-error responses, atomic rollback. TRIGGER on "edit a Blueprint", "create a BP", "AnimBP", "Widget BP", "BehaviorTree", "place actors", "level instance", "DataTable", "InputAction", "Niagara", or any task that calls `mcp__unreal-engine__*` ops.
user-invocable: false
---

# Artificer MCP — declarative authoring API

One MCP server, one verb per resource: **`apply`**. Describe desired state as a JSON spec; the server diffs, validates, applies inside a transaction, returns a diff of what changed.

> **New session? Fetch [`quickstart`](./quickstart.md) first** — the golden-path workflow + top-20 gotchas in ~2k tokens. This index is the full map for when you need more.

Seven resources implemented, all following the same `apply` / `get` shape:

- **Blueprint** — `blueprint_apply` / `blueprint_get` / `blueprint_delete` / `blueprint_compile` / `blueprint_save`. Full spec schema: [`api-blueprint.md`](./api-blueprint.md).
- **Level** — `level_create` / `level_delete` / `level_open` / `level_apply` / `level_get` / `level_save` / `level_play` / `level_screenshot` / `level_read_log`. **`level_delete(path)`** removes a level asset; refuses (`RESOURCE_LOCKED`) if it's the currently-open world — call `level_open` on a different map first, then retry. **`level_create(path)`** creates a new blank map at that path. Like `level_open`, the world switch is **deferred to a ticker** (running it inline would crash the tick-task manager), so it returns `{status:"queued"}` immediately — **poll `level_get` until its path matches the new map, THEN `level_apply` actors into it.** Do NOT re-issue `level_create` while one is pending (returns `RESOURCE_LOCKED`). Refuses (`RESOURCE_TYPE_MISMATCH`) if a level already exists at the path — `level_delete`-equivalent first if a clean re-create is intended. ⚠ **A freshly-created "blank" level still inherits the PROJECT-DEFAULT GameMode at Play** — so PIE runs your project's startup GameMode and its pawns/HUD/spawns pollute the supposedly-empty scene. For a truly isolated level, author a minimal `GameModeBase` BP (with a stock `DefaultPawnClass`) and set the level's `world_settings.game_mode_override` to it. Spec: `{path, actors: {<label>: {class, location, rotation, scale, properties} | null}, world_settings: {game_mode_override}, save}` keyed by label, merge/replace modes. **A Blueprint actor's `class` needs the generated-class `_C` suffix** — `/Game/.../BP_Foo.BP_Foo_C` (native actor classes are bare, e.g. `/Script/Engine.StaticMeshActor`); omitting `_C` on a BP returns `BAD_REFERENCE: not loadable`. **`path` is required even when the level is already current** — `level_apply` validates that the spec's `path` matches the editor's open world before applying. Use `actors.<X>.properties: { PropName: "value" }` for per-instance property writes (e.g. `properties: { StaticMesh: "/Engine/BasicShapes/Cube.Cube" }` on a `StaticMeshActor` — the server checks the actor class, then **walks its components and sets on the first match**, so **component properties work too**. Set a placed light's brightness with `properties: { Intensity: 5.0 }` on a `DirectionalLight`/`PointLight`/`SkyLight` (`Intensity` lives on the light **component**, not the actor — directional is in lux, point/sky a multiplier), or its tint with `LightColor: "(R=1,G=0.9,B=0.8,A=1)"`. Asset/object-typed props take a `/Game|/Engine/...` path; numbers, bools, and struct literals go through `ImportText` (structs in UE's exported-text form). An unknown name errors `BAD_REFERENCE: no property 'X' on '<class>' or any of its components`). `world_settings.game_mode_override` is the path to a GameMode class — required when you need to spawn a custom Pawn in an existing level (e.g. brawler swapping in `BP_Player` for a side-scrolling map). Create a GameMode BP with the right `DefaultPawnClass` CDO, then point `world_settings.game_mode_override` at it; PIE will spawn your Pawn instead of the level's default. `level_open` defers LoadMap to next tick — call, wait ~1-2s, then operate. `level_get` exposes `_player_start` so you can place at the player spawn without hardcoded coords. `level_play(path, duration_seconds, script_json)` queues PIE and returns `log_start_offset` + `stop_at_iso` for log reads. **`script_json` drives the session without authoring a test harness into the game**: `{"input":[{"t":2.5,"key":"LeftMouseButton","event":"Click"|"Pressed"|"Released"}], "screenshots":[{"t":3.0,"path":"<.png optional>"}], "probes":[{"t":3.0,"actor":"<label>"|"class":"<name or _C path>","properties":["location","rotation","scale","<UPROPERTY>"]}]}` — input events go through the player controller's input stack at PIE-time `t` (they fire `input_bindings`/InputAction handlers exactly like a human keypress; `Click` = press+release), scheduled screenshots land at the returned `screenshots_queued` paths, and **probes read actor/component state at sim-time `t`** (friendly transform keys + any UPROPERTY, actor-then-components; exactly ONE of `actor`/`class`; zero game mutation) — their readings come back in the `level_play_wait` payload as `probes: [{t, matched, results:[{actor, values}]}]`. Pass `""` for no script. **`level_screenshot(file_path)`** captures the ACTIVE viewport (PIE while playing, editor otherwise) to a PNG — queued, written on the next viewport draw; poll for the file then read it. Use these two for behavioral verification: drive the game with scripted input, screenshot the result, read the log. **`level_play_wait(timeout_seconds)`** blocks until the session ends and returns `{status, sim_time, rate, inputs_fired, screenshots_taken, stalled, degraded}` directly — the workflow is `level_play` → `level_play_wait` → `level_read_log`, with NO sleeping or log polling (on timeout it returns `status:"running"` with live sim_time; call it again to keep waiting). **Check the result before trusting behavioral output**: `rate` is sim-time/wall-clock, and `stalled`/`degraded` true means scheduled inputs likely fired before the game state they targeted — rerun the session instead of chasing phantom bugs. (The same data also lands in the `[MCP] play summary:` log line.) The session clock is **cumulative across in-game level reloads** — a restart mechanic's `OpenLevel` does NOT reset `sim_time` or the input/screenshot schedule. (The server force-disables the editor's "Use Less CPU when in Background" throttle on start for exactly this reason.)
- **AnimBlueprint** — `animbp_apply` / `animbp_get`. Spec: `{path, kind:"AnimBlueprint", skeleton, locomotion:{mode:"blend_by_bool"|"blend_space", …}, state_machines:{<name>:{entry, states, transitions}}, ai_speed_only, compile, save}`. **`ai_speed_only: true`** rewires an existing ABP's `ShouldMove` gate to use ground speed alone (vs `speed AND acceleration`) — required for AI-driven pawns whose acceleration is often zero.
- **AnimMontage** — `animmontage_apply` / `animmontage_get`. Spec: `{path, kind:"AnimMontage", skeleton, slot, segments, notifies, sections, section_links, save}`. Wholesale-replace per apply (segments + notifies + sections cleared and rebuilt). Use this for hit-window-driven attacks instead of `SetTimer(x)` — a real notify track is play-rate-aware. Full schema: [`api-animmontage.md`](./api-animmontage.md).
- **DataTable** — `datatable_apply` / `datatable_get`. Spec: `{path, struct:{path?, fields:{<name>:"int"|"float"|"bool"|"name"|"string"|"color"}}, rows:{<RowName>:"(<Field>=<val>,...)"}, save}`. **Authors the row type too**: `struct.fields` is created as a `UserDefinedStruct` (default `<path>_Row`), the DataTable is bound to it, and `rows` are imported. Row values are engine struct-literals using your **clean field names** (`"(Weight=1,Tint=(R=1,G=0,B=0,A=1),Display=\"Tiny\")"`) — apply accepts those even though `datatable_get` dumps GUID-mangled internal names. Use this instead of hardcoding lookup tables in BP/widget graphs. **Read a row in a graph** with `GetDataTableRowFromName(Table=<table>, RowName) → BreakStruct{struct:"<table_path>_Row"}` — the GetRow node is IMPURE (wire its exec `execute`/`then`), its param is `Table` (output `OutRow`), and the break's member pins use clean field names. Do NOT mirror the data as graph literals.
- **Material** — `material_apply` / `material_get`. One verb, two asset types via `kind`: **`kind:"Material"`** authors a `UMaterial` expression graph — `{path, domain?, shading_model?, blend_mode?, two_sided?, nodes:[{id, type, …props}], edges:[{from, to, from_output?, to_input?}], compile, save}` (nodes are an array keyed by `id`, no positions; `to` is a node id OR a material output property like `BaseColor`/`Roughness`/`Normal`/`EmissiveColor`). **`kind:"MaterialInstance"`** (inferred when `parent` is present) overrides a parent's params — `{path, parent, scalars:{}, vectors:{<color literal>}, textures:{<path>}, switches:{<bool>}, save}`. **Author one master Material with `ScalarParameter`/`VectorParameter`/`TextureParameter`/`StaticSwitchParameter` nodes, then make many cheap MaterialInstances off it** — don't author a graph per variant. `material_get` on a Material lists its exposed `parameters` (what an instance can override). Full schema + node-type vocabulary: [`api-material.md`](./api-material.md). ⚠ v1: material `get` lists nodes but does NOT reconstruct edges — graphs are author-from-spec, not get→mutate→apply.
- **WidgetBlueprint** — `widget_apply` / `widget_get` / `widget_delete`. Spec: `{path, kind:"WidgetBlueprint", parent_class, widgets:{<name>:{class, parent?, properties?}}, variables, functions, graphs, compile, save}`. Widgets keyed by name; exactly one omits `parent` (the root). Tree is wholesale-replace when `widgets` is present; **OMIT `widgets` to PRESERVE the existing tree** and apply only variables/functions/graphs (functions-only apply — use for the two-phase intra-WBP function pattern, so you don't re-send the tree to fill a body); `variables`/`functions`/`graphs` accept the same shape as `blueprint_apply` (a WBP IS-A UBlueprint), letting the WBP expose callable UFUNCTIONs like `SetHealth(float)` for external BPs. Full schema: [`api-widget.md`](./api-widget.md).

## Found a tooling bug or bottleneck? Offer to report it

This API has **silent-failure classes** — a call can return `ok:true` / `"updated"` while the change didn't actually take. Examples seen in the wild: a component transform default that writes to the template but doesn't reach already-placed instances until a compile; a struct pin default that won't parse and leaves the pin at `(0,0,0)`; a graph node that round-trips lossily. **When you (or the agent) hit a tooling bug — or have to work around one — do NOT route around it silently.**

1. **Recognize it as a bug** (the MCP did the wrong thing), distinct from an *authoring* mistake (your spec was wrong). Only tooling bugs are worth filing.
2. **Ask the user:** *"Want me to report this issue?"*
3. If yes, file it at **https://github.com/ArtificerMCP/issue-tracker/issues/new?template=bug_report.yml** with the right details:
   - **What you did** — the exact `*_apply` / `*_get` call and the JSON spec.
   - **Expected vs. actual behavior** — and critically, **what the tool reported** (`ok:true`, `"updated"`, `cleared_nodes:N`) versus what actually happened in the editor / at runtime. Name the silent failure explicitly (e.g. *"apply said updated but the component stayed at (0,0,0)"*).
   - **Environment** — UE version, and the plugin/server version or commit if known.

The camera-at-origin bug is the canonical example: the apply reported `updated`, but the transform never reached the placed instance. That should have been surfaced as *"this looks like a tooling bug — want me to report it?"*, not silently worked around.

### Bottlenecks count too

Also watch for **workflow bottlenecks** — not wrong output, just slow or painful to get there. Signs: a single prompt taking ~20+ minutes; many round-trips to land one change; having to dump a doc/`get` result to a file and grep it; re-sending a whole graph to tweak a few nodes; repeated trial-and-error against an under-documented pin/format. These are real costs even when every call "works".

When you notice one, **say so and offer to report it**: *"that took a while because <X> — want me to file it as a friction report?"* If yes, open one at **https://github.com/ArtificerMCP/issue-tracker/issues/new?template=friction_report.yml** with: what you were doing, **how long / how many round-trips** it took, **where the time went** (the specific slow step), and **what would have made it fast** (a missing verb, a `get` that round-tripped, a clearer doc). Concrete numbers ("~20 min, 14 applies to wire one event chain") make these actionable.

## UE runtime behavior — read the relevant note BEFORE authoring gameplay logic

This skill teaches the authoring API (below). But a graph that *compiles clean* can still do **nothing** at runtime — UE has engine semantics that no compile or clean PIE log reveals. If your task involves any of these, read the matching note first (small, focused, game-agnostic):

- **A pawn/character/AI that moves, or anything input-driven** → [`runtime/pawns-movement.md`](./runtime/pawns-movement.md) (possession — unpossessed pawns ignore movement input; movement on Tick not timer).
- **Overlaps, triggers, hits, "X enters/touches Y"** → [`runtime/collision.md`](./runtime/collision.md) (block-beats-overlap; both bodies must overlap; don't break the floor-blocking body).
- **When code runs, spawning actors, BeginPlay/Tick/timers** → [`runtime/lifecycle.md`](./runtime/lifecycle.md) (one BeginPlay per graph; timer vs Tick; deferred spawn + default controllers; pure-vs-impure exec).

These are the engine truths that decide whether authored gameplay *works*, not just compiles. **Verify behaviorally** (`benchmark_verify`, or a PIE play with a position/state log) — a clean compile proves nothing about behavior.

## Cheat sheet — declarative shorthands

These let you skip authoring tens of nodes by hand. **If your task involves any of these, use the shorthand** — manual graph-authoring of the same pattern is harder, slower, and silently breaks.

| You need… | Use this | Spec shape |
|---|---|---|
| A timer that fires a function on BeginPlay | `timers` | `{<id>: {function, interval, looping, start: "BeginPlay"\|"Manual", initial_delay?}}` |
| To bind an input key to a function | `input_bindings` | `{<id>: {key, event: "Pressed"\|"Released"\|"Held", handler}}` — `handler` must be a declared function. `"Held"` is the per-Tick-while-pressed flavor: the server auto-generates a `__held_<id>__` bool variable, wires `Pressed`→set-true / `Released`→set-false, finds-or-creates a `ReceiveTick` event, and chains a `Branch(__held_<id>__)→CallFunction(handler)` off it. The handler runs every frame while the key is down — use it for continuous movement (`AddMovementInput`) or charge-up mechanics. For `AActor` parents the server also adds a `BeginPlay→EnableInput` chain + CDO `AutoReceiveInput=Player0`; for `APawn` parents both are skipped (Pawn input flows via possession automatically). |
| To subscribe to a delegate on another BP | `subscriptions` | `{<id>: {source_bp_class: ".._C", dispatcher, handler, bind: "BeginPlay+FindActor"\|"Manual"}}`. **Always use this** instead of hand-rolling `GetActorOfClass + AddDelegate` — Pawns spawned by the GameMode BeginPlay BEFORE level-placed actors are findable, so manual `GetActorOfClass` returns None and the bind fails with "Accessed None". `BeginPlay+FindActor` handles the race. |
| To override an inherited component's default (e.g. Character's `Mesh`) | `component_overrides` | `{<comp>: {properties: {<prop>: "<exported value>"}}}`. Property names resolve **flat**, **dotted-nested** (`BodyInstance.CollisionProfileName`), or a **bare leaf auto-found inside a struct** (`CollisionProfileName` → resolves into `BodyInstance` without you knowing the nesting) — so set collision/physics sub-fields directly. Same resolution for `components.<x>.properties` on new SCS components. |
| To change a class-default property on the BP | `cdo` | `{<prop>: "<exported value>"}` |
| To declare a function with a body | `functions` + `graphs.<FunctionName>` | function decl in `functions`, body in `graphs` |
| To declare a custom event dispatcher | `dispatchers` | `{<name>: {params: [{name, type}]}}` |

Each generates tagged nodes (`declarative:<kind>:<id>`), so re-applying is idempotent and `blueprint_get` round-trips. Full mechanics in `api-blueprint.md` under each section.

## Why one verb

The problem the API solves is **variance** — different agents picking different verbs (`create` / `update` / `replace` / surgical sub-resource calls) to achieve the same outcome. One verb collapses the decision: there's exactly one way to make any change — describe the desired state, send it.

## The three operations (entire surface)

```
blueprint.apply(spec_json, mode, dry_run)   ← declare desired state
blueprint.get(path, expand)                 ← read; returns same shape `apply` accepts
blueprint.delete(path, force)               ← remove the asset
```

Plus two lifecycle helpers (also foldable into `apply`):
```
blueprint.compile(path)                     ← compile the BP
blueprint.save(path)                        ← save to disk
```

That's the whole MCP tool list. Nothing else is exposed.

**All parameters are required at the MCP layer** — UFUNCTION arguments don't have JSON-schema defaults. Always pass every parameter explicitly:
- `mode`: `""` (empty → `"merge"`) or `"replace"`
- `dry_run` / `b_dry_run`: `false` for normal apply, `true` for preflight
- `expand` / `b_expand`: `true` to dump nested resources, `false` for counts
- `force` / `b_force`: `true` to remove even if level instances reference it

(MCP serializes UE `bool bDryRun` as JSON key `b_dry_run` — the leading `b` is UE's bool convention.)

## Core principles

### 1. Declarative — describe state, not actions
Write what the BP should look like. The server figures out create / update / delete.

```jsonc
blueprint.apply({
  path: "/Game/.../BP_Foo",
  kind: "Blueprint",
  parent_class: "/Script/Engine.Actor",
  variables: { Health: {type: "int", default: "100"} }
})
```

### 2. Strict validation, all errors at once
Every spec is validated up-front. If anything is wrong, **nothing is applied** and the response contains every error with the path that failed:

```jsonc
{
  ok: false, applied: false,
  errors: [
    {path: "variables.Health.categori", code: "UNKNOWN_KEY", why: "unknown field — did you mean 'category'?"},
    {path: "components.Mesh.parent",    code: "BAD_REFERENCE", why: "..."}
  ]
}
```

Branch on `code` (stable string), not `why`. Big specs are net-cheaper than small ones — you get multiple errors per round-trip.

### 3. Atomic — rollback on failure
`apply` wraps state mutation in an `FScopedTransaction`. If any leaf write fails `VERIFY_FAILED` (UE accepted the write but the post-read shows it didn't apply), the transaction cancels and the BP returns to its pre-apply state.

### 4. Symmetric I/O
`get` returns exactly the shape `apply` accepts. The loop is `get → mutate the spec → apply`. No translation.

### 5. Merge vs replace
- **`mode: "merge"`** (default) — items in the spec are reconciled; items NOT in the spec are left alone. To delete, set to `null`.
- **`mode: "replace"`** — anything not in the spec is removed.

```jsonc
// merge: adds Mana, leaves Health alone, deletes Stamina
blueprint.apply({path: "...", variables: {Mana: {type:"int"}, Stamina: null}})
// replace: ends up with ONLY Mana — Health and everything else gone
blueprint.apply({path: "...", variables: {Mana: {type:"int"}}}, {mode: "replace"})
```

### 6. Lifecycle is explicit
`apply` does NOT compile or save by default. Pass `compile: true` and/or `save: true` in the spec, or call `blueprint.compile` / `blueprint.save` separately.

### 7. Named lists are keyed objects
Sub-resources that are "lists of named things" (variables, components, nodes, timers, …) are **objects keyed by name**, not arrays.

```jsonc
// ✓                                          // ✗ does not work
variables: {Health: {type:"int"}}            variables: [{name:"Health", type:"int"}]
```

### 8. Idempotent
Re-applying the same spec is a no-op. Declarative shorthands tag generated nodes so re-applies find existing wiring instead of duplicating it.

### 9. No coordinates — describe logic, get layout for free
You **do not** set `position` on graph nodes. The server lays graphs out from logical structure (topological sort over edges → x by depth, y stacked within layers). For readability, add `"comment": "what this node does"` to any node and group related nodes via `comment_groups` — the server draws comment boxes around them. `blueprint.get` doesn't emit positions either, so `get → mutate → apply` round-trips stay clean.

**Closing the loop: because you gave up `position`, `comment_groups` are your only segmentation — so they're a quality bar, not decoration.** A graph past ~15 nodes with zero `comment_groups` is incomplete. They never fail an apply and cost a fraction of a node spec, so **don't trim comments to keep a spec lean** — lean means few *nodes*, not few *labels*. `apply` flags an under-segmented large graph with a `comment_coverage` hint. And when a graph does more than one thing, prefer splitting it into small functions over commenting a monolith (see `api-blueprint` → "Prefer several small functions over one mega-graph").

## Workflow

1. Read [`api-blueprint.md`](./api-blueprint.md) for the schema if the cheat sheet above doesn't cover your case.
2. `get(path)` if the BP exists — current state in spec shape. **Scope the read**: `blueprint_get(path, expand, section: "graphs.EventGraph")` returns just that subtree (as `value`) — a full pawn get can run 50KB+, one graph is a fraction of that. Sections are dot-paths: `graphs.<name>`, `components.<name>`, `functions`, `variables`, …
3. Mutate the spec; set fields to `null` to delete.
4. `apply(spec)`. Check `ok` and `diff`. **A spec containing only `graphs.EventGraph` re-applies only that graph** — so the cheap edit loop is: scoped get → mutate → single-section apply. Never reconstruct a graph from memory.
5. Set `compile: true, save: true` in the spec to persist.

## Common error codes

Stable strings — branch on these:

| Code | When |
|---|---|
| `RESOURCE_NOT_FOUND` | Path doesn't resolve to a BP |
| `UNKNOWN_KEY` | Field not in the schema (`suggestion` if near match) |
| `MISSING_FIELD` | Required field absent |
| `BAD_TYPE` | Wrong JSON type or unrecognized enum value |
| `BAD_REFERENCE` | A `/Script/...` or `/Game/...` path doesn't resolve |
| `VERIFY_FAILED` | UE accepted the write but post-read shows it didn't take. Transaction rolls back. |
| `INSTANCES_EXIST` | `delete` refused — actor instances of this BP exist in loaded levels |
| `COMPILE_FAILED` | `compile` returned errors |
| `GRAPH_BUILD_FAILED` | A graph in `graphs.*` failed to build |
| `CREATE_FAILED` | Asset creation refused |
| `SAVE_FAILED` | `save` refused |

## Antipatterns

- ❌ Calling `apply` then `get` to "verify" — verification is built in.
- ❌ Calling `apply` 30 times for 30 small changes — author the whole spec once.
- ❌ Catching `ok: false` and retrying with a guessed field — read `code` + `path` + `suggestion`; they tell you exactly what to fix.
- ❌ `variables: [...]` as an array — keyed objects.
- ❌ Authoring 6 nodes for a dispatcher subscription — use `subscriptions`.
- ❌ Authoring a BeginPlay → SetTimer chain — use `timers`.
- ❌ Polling `WasInputKeyJustPressed` on Tick — use `input_bindings`. The poll silently fails because `FKey` defaults don't survive.
- ❌ `mode: "replace"` to add one variable — `merge` is the default for a reason.

## Worked example

See [`api-blueprint.md`](./api-blueprint.md) §"Worked example" for the BP_Runner / catch-minigame full spec.
