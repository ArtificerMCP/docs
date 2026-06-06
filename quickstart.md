# Quickstart — the golden path in ~2k tokens

One `*_apply` / `*_get` verb pair per resource (Blueprint, Level, WidgetBlueprint, AnimBlueprint, AnimMontage, DataTable, Material). Specs are declarative JSON; graphs wholesale-replace per apply. This page covers 80% of a session; `get_authoring_doc("index")` is the full map, `"<topic>#<anchor>"` fetches one section of a big doc (`"api-blueprint#callfunction"`), `"<topic>#toc"` lists anchors.

## Golden-path workflow

1. **Author in dependency order**: DataTables → GameMode/pawn Blueprints → Widgets → Level → play. Cross-BP references need the referenced BP applied with `compile:true` FIRST.
2. **Apply → read the response — it's the verification**: the `diff` (created/updated/deleted), the embedded `compile` block (a compile can fail while the apply reports ok:true elsewhere — READ IT), `edges_failed`, `defaults_failed`, and `unfed_inputs` (each entry carries `resolved_default` — the value the pin will actually use; only worry when that value is wrong).
3. **Confirm state with a SCOPED get**, never from memory: `blueprint_get(path, expand, section)` with `section:"graphs.EventGraph"` / `"components"` / `"variables"` returns just that subtree. Mutate what you got back, re-apply.
4. **Verify behavior, not just compilation**: `level_play(path, duration, script_json)` drives the game (`{"input":[{"t":2.5,"key":"SpaceBar","event":"Click"}],"screenshots":[{"t":3.0}],"probes":[{"t":3.0,"class":"BP_Block_C","properties":["location","scale"]}]}`), then **`level_play_wait(timeout_seconds)`** blocks until the session ends and returns `{status, sim_time, rate, inputs_fired, screenshots_taken, probes, stalled, degraded}` — probe readings (actor/component state at sim-time `t`) included; no sleeping, no log polling. If `stalled`/`degraded` is true, the sim ran slow and scripted inputs may have misfired: **rerun instead of chasing phantom bugs**. Then `level_read_log(log_start_offset, max_lines, "filter|any-of")` for game output, `level_screenshot(path)` for eyes.
5. **Functions + the bodies that call them land in ONE apply**: `functions:` declares signatures, `graphs:` fills bodies; a `CallFunction` with `owner` OMITTED is a self call and resolves immediately. (Cross-BP calls still need the other BP compiled first.)
6. Hit a tooling bug or a slow, round-trip-heavy workflow? Ask the user "want me to report this?" → https://github.com/ArtificerMCP/issue-tracker

## Top gotchas

1. **BP classes in level specs need `_C`**: `/Game/X/BP_Foo.BP_Foo_C`. Native classes are bare (`/Script/Engine.StaticMeshActor`).
2. **`owner` on CallFunction**: required for native/engine members (`K2_GetActorLocation` → `/Script/Engine.Actor`); **omit it to call this BP's own functions**. Unknown names fail loudly with did-you-mean suggestions.
3. **Scalar math names**: double clamp/max/min are `FClamp`/`FMax`/`FMin` (NOT `*_DoubleDouble` — though those alias); arithmetic IS `Add/Subtract/Multiply/Divide_DoubleDouble`; int is plain `Clamp`/`Max`/`Min`.
4. **Pure vs impure**: pure nodes (all KismetMathLibrary, `const` getters like `GetComponentByClass`) have NO exec pins — wire outputs only. Impure nodes (spawn, setters, `GetActorOfClass`) MUST have exec wired or they never run and reads return null/defaults.
5. **Always wire a DynamicCast's `execute`**, even if you only use its data output — unwired casts are pruned at compile and downstream reads go null.
6. **Pure chains re-evaluate at every consumer** — a value consumed after a mid-chain `VariableSet` reads post-mutation state. In a function body, snapshot the chain into a **function-local** once and consume that: `"functions": {"<Fn>": {"locals": {"Snap": {"type": "real"}}}}`, then `VariableSet`/`VariableGet` of `Snap` in the body resolves to the local.
7. **One BeginPlay per graph**: the `timers:`/`subscriptions:` shorthands generate their own BeginPlay chain — don't ALSO hand-author `ReceiveBeginPlay` on the same BP.
8. **Spawning**: `SpawnActorFromClass`'s class pin is `ActorClass`; its `ReturnValue` is generic `AActor` → cast. In a deferred spawn, SCS components are NULL until `FinishSpawningActor`.
9. **Transforms on the root component are overridden by the spawn transform** — parent custom components under a plain `SceneComponent` root; the apply warns when you hit this.
10. **Struct pin defaults**: `"(X=1,Y=2,Z=3)"` or bare CSV both work; bad values fail loudly. Struct paths: math = `/Script/CoreUObject.Vector|Rotator|Transform`; `FAnchors` = `/Script/Slate.Anchors`; `FMargin`/`FSlateColor` = `/Script/SlateCore.*`.
11. **Function return values**: `return_type:"struct", return_sub_class:"/Script/CoreUObject.Vector"` (no math aliases). Body wires into the `FunctionResult` node's `ReturnValue`.
12. **CustomEvents have no exec input** — they fire from delegates or `K2_SetTimer`. Calling a CustomEvent created in the SAME EventGraph apply can't resolve → use `K2_SetTimer(self, FunctionName="EventName", Time=0.0)` or a second apply.
13. **`input_bindings` handlers are FUNCTIONS, not CustomEvents** (declare under `functions:` — same apply is fine).
14. **A new level inherits the PROJECT-DEFAULT GameMode** — set `world_settings.game_mode_override` to your GameMode BP (`_C`) or PIE spawns the wrong pawn. AI-moved pawns need `SpawnDefaultController`.
15. **`level_create`/`level_open` are deferred** (return `queued`) — poll `level_get` until the path matches, THEN `level_apply`. The spec's `path` must match the open world.
16. **Widget trees wholesale-replace when `widgets:` is present** — send the whole tree, or OMIT `widgets:` to apply only variables/functions/graphs. Slot layout via each widget's `slot: {anchors, offsets, alignment, z_order}`.
17. **Debug scaffolding**: mark nodes `debug: true`, remove ALL of them later with a single `strip_debug: true` apply. Hang debug prints off a `Sequence` pin — never inline in the exec chain (stripping severs it).
18. **Comment your graphs**: `comment_groups: {"<GroupName>": {"nodes": ["a","b"], "text": "what this phase does"}}` — an OBJECT keyed by group name (an array is `BAD_TYPE`). A ≥15-node graph with no groups gets a `comment_coverage` nudge.
19. **`Conv_*` and text**: `Conv_IntToText(Value)` → `Conv_TextToString` → `PrintString.InString`. Check `unfed_inputs.resolved_default` before assuming an unfed pin breaks anything.
20. **Read the runtime notes before gameplay logic** — a clean compile can still do NOTHING at runtime: `runtime/pawns-movement` (possession/movement), `runtime/collision` (overlaps need the right object types + wired exec), `runtime/lifecycle` (BeginPlay/Tick/timers/spawn order).
