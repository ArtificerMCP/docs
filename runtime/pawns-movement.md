# UE runtime behavior — Pawns, Controllers, movement

General engine truths (any game). These decide whether a *clean-compiling* graph actually moves anything. None of this is reported by `blueprint_get` or a clean PIE log — author it right up front.

## A Pawn/Character only consumes input & movement when POSSESSED
`AddMovementInput`, `AddControllerYawInput`, input-action events, etc. are routed through a **Controller**. An unpossessed Pawn/Character silently ignores them — it just stands still, no error, clean log.

- The **player** pawn is auto-possessed by the PlayerController (via the GameMode's `DefaultPawnClass`). Fine by default.
- An **AI / non-player** Pawn or Character needs its own controller. Options:
  - CDO `AutoPossessAI = PlacedInWorldOrSpawned` + an `AIControllerClass` — works for placed/most-spawned pawns, **but is racy under same-frame batch spawns** (spawn N in one frame and one may fail to possess, which then stalls any "wait until all dead/arrived" logic).
  - **Reliable:** call `SpawnDefaultController` on the pawn's own `BeginPlay` (deterministic, per-instance). Prefer this for anything spawned in batches.
- A plain `AActor` (not a Pawn) moved by `SetActorLocation` / `AddActorWorldOffset` needs **no** controller — possession only matters for `APawn`/`ACharacter` input/movement-input.

## Continuous movement runs on Event Tick, not a timer
`AddMovementInput` (and any per-frame motion) must be driven from **`Event Tick`**. Driving it from a low-interval `timers` shorthand (e.g. 0.05s) yields almost no motion (~5 u/s instead of hundreds) — `CharacterMovementComponent` decelerates/brakes on the frames *between* timer ticks, so the input never accumulates. Scale by Tick `DeltaSeconds` when you need frame-rate independence. Reserve timers for **discrete** one-shots (fire once, advance a wave), never per-frame movement.

## Movement input needs a direction + a movement component
`AddMovementInput(WorldDirection, ScaleValue)` moves toward `WorldDirection` (normalize it). `ACharacter` has a `CharacterMovementComponent` by default; a bare `APawn` needs a `FloatingPawnMovement` (or you move it manually). Without a movement component, `AddMovementInput` does nothing.

> Validate movement behaviorally — a clean compile/PIE start tells you nothing about whether the pawn actually moved. See [`benchmark_verify`] / instrument a position log if you have no other signal.
