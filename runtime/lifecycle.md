# UE runtime behavior — Lifecycle, ticking, spawning

General engine truths (any game) for *when* code runs and how actors come into the world.

## One BeginPlay per graph
`ReceiveBeginPlay` is a single event node. The `timers` and `subscriptions` declarative shorthands generate their OWN `BeginPlay → …` chain in the EventGraph. If you ALSO hand-author a `ReceiveBeginPlay`, only ONE survives the apply — the other chain is silently dropped (e.g. a movement/HUD timer never starts). Keep all BeginPlay logic in ONE place: either drive everything from your own `ReceiveBeginPlay` (call functions / `K2_SetTimer` there), OR rely entirely on the shorthands — don't mix them on the same Blueprint.

## BeginPlay vs Tick vs ConstructionScript
- **ConstructionScript (UCS)** runs at edit/spawn time, before the game — for building/arranging components, NOT runtime logic or anything needing other actors (they may not exist yet).
- **BeginPlay** runs once when play starts / the actor is spawned-and-ready — one-time setup, start timers, spawn controllers.
- **Tick** runs every frame — continuous logic (movement, homing, range checks). Scale by `DeltaSeconds`.

## Timer vs Tick
Timer = **discrete** repeats (fire every 1.5s, poll every 0.5s, one-shot after a delay). Tick = **continuous** per-frame. Don't drive per-frame motion from a timer (see `pawns-movement.md`). `interval: 0` on a timer logs "passed zero time" and is ignored — use a small positive interval or wire straight off BeginPlay.

## Spawning actors from a graph
- `SpawnActorFromClass` / `BeginDeferredActorSpawnFromClass` — the class input pin is **`ActorClass`** (not `Class`). Deferred spawn lets you set properties before `FinishSpawningActor`.
- ⚠ **SCS components don't exist until `FinishSpawningActor`.** In the deferred window (`BeginDeferredActorSpawnFromClass` → set fields → `FinishSpawningActor`) only the actor's plain fields are safe — any BP function that touches the actor's components sees **null components** if called before finish. Order it: deferred-spawn → set plain fields → `FinishSpawningActor` → THEN call anything component-touching.
- The spawn `ReturnValue` is a generic `AActor` — insert a `DynamicCast` to the spawned `_C` class (and wire the cast's exec) before using typed members.
- A spawned Pawn/Character that needs AI movement needs a controller — see `pawns-movement.md` (`SpawnDefaultController` on its BeginPlay).
- A freshly `level_create`d level inherits the **project-default GameMode** at Play — set `world_settings.game_mode_override` to your own GameMode (with the right `DefaultPawnClass`) or PIE spawns the wrong pawn.

## Pure vs impure (exec wiring)
Pure nodes (most `KismetMathLibrary`, getters, `const` accessors like `GetComponentByClass`) have NO exec pins — wire their outputs only, never exec into/out of them. Impure nodes (spawn, set-state, `GetActorOfClass`) DO need their `execute`/`then` wired, or they never run and downstream reads see defaults/null.

⚠ **Pure chains re-evaluate at EVERY consumer, at consume time.** A debug print that reads a pure math chain AFTER a `VariableSet` in the same exec flow shows the **post-mutation** value (it re-runs the chain then) — e.g. "doubled" values that look like a math bug but aren't. For ground truth while debugging, **read engine state back** (the variable/actor itself) rather than re-tapping the pure chain. The structural fix in a function body: declare a **function-local variable** (`functions.<fn>.locals` — see api-blueprint "Function-graph specifics"), snapshot the chain into it ONCE, and consume the local freely — exec order stops mattering.
