# Blueprint resource — declarative API

Spec schema for `blueprint.apply`. Principles (one verb, merge/replace, atomic, idempotent, path-scoped errors) live in [`SKILL.md`](./SKILL.md). Read SKILL.md first.

> **This doc is large — fetch by section.** `get_authoring_doc("api-blueprint#toc")` lists every section's anchor; `get_authoring_doc("api-blueprint#callfunction")` returns just that node type. Pull the one piece you need instead of the whole file.

> **Path placeholders.** Schema templates use `/Game/.../X.X` and `<your_path>` to mean "fill in your project's actual path." **Do not paste either literally** — the validator runs `LoadObject` on every `/Game/…` or `/Script/…` string and returns `BAD_REFERENCE` if it doesn't resolve.

## Spec shape

Every field is optional except `path` (always) and `kind` / `parent_class` (on first creation).

```jsonc
{
  // ---- Asset identity (required on create; optional on update) ----
  "path": "/Game/.../BP_Foo",
  "kind": "Blueprint" | "AnimBlueprint" | "WidgetBlueprint",
  "parent_class": "/Script/Engine.Actor",
  "skeleton": "/Game/.../SKEL.SKEL",     // AnimBlueprint only

  // ---- Asset-level flags ----
  "interfaces": ["/Script/Engine.SomeInterface"],  // LIST: wholesale-replace semantic
  "replicates": false,                              // Actor.bReplicates on CDO

  // ---- Named sub-resources (keyed by name, NOT arrays) ----
  "variables":   { "<name>": <variable_spec> | null, ... },
  "dispatchers": { "<name>": <dispatcher_spec> | null, ... },
  "functions":   { "<name>": <function_spec> | null, ... },
  "components":  { "<name>": <component_spec> | null, ... },
  "component_overrides": { "<inherited_name>": <override_spec>, ... },
  "cdo": { "<property_name>": "<value_string>", ... },

  // ---- Declarative graph wiring shorthands ----
  "timers":         { "<id>": <timer_spec> | null, ... },
  "subscriptions":  { "<id>": <subscription_spec> | null, ... },
  "input_bindings": { "<id>": <input_binding_spec> | null, ... },

  // ---- Full graph bodies ----
  "graphs": { "<graph_name>": <graph_spec> | null, ... },

  // ---- Debug scaffolding cleanup ----
  "strip_debug": false,   // true: remove every node authored with `debug: true` (all graphs) — see "Debug scaffolding"

  // ---- Lifecycle (default OFF; opt in per call) ----
  "compile": false,
  "save":    false
}
```

### Rules that apply uniformly

- A keyed sub-resource set to `null` means **delete**.
- Items present in the spec are reconciled (create-or-update).
- Items absent from the spec are **left alone** (merge) or **deleted** (replace).
- `interfaces` is a list and replaces wholesale — that's the one exception.

---

## Variable spec

```jsonc
{
  "type": "bool" | "int" | "float" | "real" | "double" | "string" | "name" | "text"
        | "object" | "class" | "soft_object" | "struct" | "enum",
  "sub_class": "/Script/Engine.Actor" | "/Script/CoreUObject.Vector",   // REQUIRED for object/class/soft_object/struct/enum
  "is_array": false,
  "default": "100",                       // string repr; for object types accepts asset paths
  "instance_editable": false,
  "blueprint_read_only": false,
  "expose_on_spawn": false,
  "replication": "None" | "Replicated" | "RepNotify",
  "category": "Stats",
  "tooltip": "..."
}
```

**Object-ref default**: pass the asset path as a string —
`"default": "/Game/Anims/Foo.Foo"`. The server resolves it after the variable lands.

**Struct default**: UE literal form — `"default": "(X=1,Y=2,Z=3)"`.

---

## Dispatcher spec

A multicast delegate.

```jsonc
{
  "params": [
    {"name": "DistanceToPlayer", "type": "real"}
  ]
}
```

Same param shape as functions (see below). Re-applying with different params on an existing dispatcher is **not yet supported** (returns `unchanged`); to change params, set the dispatcher to `null` first then re-add.

---

## Function spec

```jsonc
{
  "params": [
    {"name": "Amount",     "type": "int"},
    {"name": "Instigator", "type": "object", "sub_class": "/Script/Engine.Actor"}
  ],
  "return_type":     "bool" | "None",
  "return_sub_class": null,
  "pure":   false,
  "const":  false,
  "access": "Public" | "Protected" | "Private",
  "category": "Combat"
}
```

`{}` is valid — creates an empty function with no params and no return. Author the body via the `graphs` section keyed by the function name.

Re-applying with different params on an existing function is not yet supported (returns `unchanged`).

---

## Component spec

A component native to THIS BP's SCS tree.

> **Scene vs. non-scene components**: only `USceneComponent` subclasses (Mesh, Capsule, Box, Camera, ...) get a `parent` attach point. Pure `UActorComponent` subclasses (gameplay-only — `HealthComponent`, `InventoryComponent`, custom data holders) **must omit `parent`** entirely; passing one returns `VERIFY_FAILED` "AddComponentToBlueprint refused" with no further hint. Likewise omit `socket`.

> **Component name collisions**: some component names are silently reserved on parent classes. `Health` on a `Character` parent returns `VERIFY_FAILED` with no hint of why — rename to `HealthComp` / `HealthHolder` / etc. (Adding a free-form suffix avoids the entire class of UPROPERTY-name collisions on `Character`, `Pawn`, `PlayerController`.)

> **Inherited C++ subobjects renamed by Super**: on `BP_SideScrollingCharacter` (and other C++ Character subclasses that override `Super(FObjectInitializer)`), the mesh subobject is renamed to `CharacterMesh0`. **`component_overrides.CharacterMesh0.properties.SkeletalMesh`** writes the property, but **`VariableGet "Mesh"`** is still the right way to *read* the component pointer in a graph (UE keeps the `Mesh` UPROPERTY alias on the parent class). Different namespaces — check both via `blueprint_get` on the parent if unsure. The server now accepts both names — `component_overrides.Mesh` and `component_overrides.CharacterMesh0` resolve to the same target.

> **Character SCS root variable name is `CollisionCylinder`**, not `CapsuleComponent` and not `DefaultSceneRoot`. To attach a new scene component to the Character's root, use `parent: "CollisionCylinder"` — OR simply omit `parent` (defaults to root). `"CapsuleComponent"` is the UPROPERTY alias that `VariableGet` accepts in a graph, but the SCS-attach lookup goes by subobject name and won't match. Quick reference for inherited Character subobject names: `CollisionCylinder` (capsule, root), `CharacterMesh0` (skeletal mesh, aliased as `Mesh`), `CharMoveComp` (movement, aliased as `CharacterMovement`), `Arrow` (debug arrow).

```jsonc
{
  "class":  "/Script/Engine.StaticMeshComponent",
  "parent": "DefaultSceneRoot" | "Mesh" | "OtherComp",   // attach point (parent's variable name)
  "socket": "",                                          // optional attach socket
  "properties": {
    "StaticMesh":          "/Game/Meshes/Cube.Cube",
    "RelativeLocation":    "(X=0,Y=0,Z=100)",
    "RelativeScale3D":     "(X=2,Y=2,Z=0.2)",
    "CollisionProfileName": "OverlapAllDynamic"
  }
}
```

`properties` values can be strings (UE literal form), numbers, bools, or arrays/objects — non-string values are serialized as JSON strings and passed to UE's `ImportText`. Each write is **read-back verified** — a value that parses but doesn't take returns `VERIFY_FAILED` rather than a silent (misleading) "updated".

> ⚠️ **A `Relative*` transform default on the component that becomes the ACTOR ROOT never shows on spawned instances** — `SpawnActor` sets the root's world transform, overriding it, while non-transform props on the same component apply fine (per-property partial "success"; this is exactly the lost-camera-rotation bug). `apply` now warns when you do this. The safe shape: give the actor a plain `SceneComponent` root and attach the transformed component under it — verified: a SpringArm's `RelativeRotation` under a scene root reaches runtime-spawned instances.
>
> ⚠️ **Transform defaults reach PLACED INSTANCES only after a compile.** `RelativeLocation` / `RelativeRotation` / `RelativeScale3D` write to the component **template** and verify there — but an actor already placed in a level (or the editor gizmo) keeps showing the *old* transform until the BP is recompiled, since instances inherit the generated-class template that only updates on compile. **Set `compile: true` (and `save: true`) in the same apply** when a transform default must show up on existing instances. (If you only need it at runtime, a UCS / BeginPlay `SetRelativeLocation`/`SetRelativeRotation` also works — see §"User Construction Script".)

⚠ **Some component-default writes don't take** even though they look valid: **`OverrideMaterials[0]`** (indexed material-array element) and **`BodyInstance.bGenerateOverlapEvents`** both return `VERIFY_FAILED`. Verified-working: `StaticMesh`, `RelativeScale3D`, `RelativeLocation/Rotation`, `CollisionProfileName`, light `Intensity`/`LightColor`. For a **runtime-tinted material**, don't set the override at the CDO — create a Dynamic Material Instance at BeginPlay (`CreateDynamicMaterialInstance(SourceMaterial=<base>) → SetVectorParameterValue`). Overlap generation is on by default with an overlap-enabled `CollisionProfileName` (e.g. `OverlapAllDynamic`), so you rarely need `bGenerateOverlapEvents`.

---

## Component override spec

For changing defaults on a component the parent class declared (Character has `Mesh`, `CharacterMovement`, `CapsuleComponent`; Pawn has `RootComponent`; etc.).

```jsonc
{
  "properties": {
    "AnimClass":          "/Game/.../ABP.ABP_C",
    "SkeletalMeshAsset":  "/Game/.../SKM.SKM",
    "RelativeLocation":   "(X=0,Y=0,Z=-90)"
  }
}
```

The server routes through `InheritableComponentHandler` and **verifies the override took effect**. If UE accepts but the post-read shows no change (the silent-no-op class of bug), the apply fails with `VERIFY_FAILED`.

> **Don't reach for UCS to bypass a `BAD_REFERENCE`.** If `components.properties.SkeletalMeshAsset` (or `component_overrides`) returns `BAD_REFERENCE` "value not loadable", the asset path is wrong — fix the path, don't switch to UCS. The UCS path also validates pin-default asset paths and will return `defaults_failed[].why: "could not load asset"`. UCS is the right fallback only when `component_overrides` returns `VERIFY_FAILED` (the silent-ICH-no-op class of bug), not when validation catches a typo.

#### Fallback: UCS for Character.Mesh defaults

If `component_overrides` returns `VERIFY_FAILED` on `Mesh.SkeletalMeshAsset` / `Mesh.AnimClass` (a known 5.7 ICH bug surfaces here for some asset combinations), drive the same defaults from the **User Construction Script** instead. UCS runs at spawn time on every instance and is authored exactly like any other function graph:

```jsonc
"graphs": {
  "UserConstructionScript": {
    "nodes": {
      "entry": { "type": "FunctionEntry" },
      "mesh":  { "type": "VariableGet", "variable": "Mesh" },
      "setSk": { "type": "CallFunction",
                 "owner": "/Script/Engine.SkeletalMeshComponent",
                 "function": "SetSkeletalMeshAsset",
                 "defaults": { "NewMesh": "/Game/.../SKM.SKM" } },
      "setAi": { "type": "CallFunction",
                 "owner": "/Script/Engine.SkeletalMeshComponent",
                 "function": "SetAnimInstanceClass",
                 "defaults": { "NewClass": "/Game/.../ABP.ABP_C" } }
    },
    "edges": [
      [ "entry.then",    "setSk.execute"  ],
      [ "mesh.Mesh",     "setSk.self"     ],
      [ "setSk.then",    "setAi.execute"  ],
      [ "mesh.Mesh",     "setAi.self"     ]
    ]
  }
}
```

`VariableGet "Mesh"` resolves to the inherited `USkeletalMeshComponent*`, then you call regular UFUNCTIONs on it. Same pattern works for `K2_SetRelativeLocation`, `K2_SetRelativeRotation`, etc. when `component_overrides` can't set transform defaults.

### Playing attack / one-shot anims on a Character — use montages, NOT `PlayAnimation`

`SkeletalMeshComponent::PlayAnimation(Anim, bLooping)` switches the mesh into **single-node animation mode**, which permanently bypasses the AnimBP. Consequences that look like unrelated bugs:
- **Locomotion stops animating** — the walk/idle blend is gone because the AnimBP no longer runs. The character slides around in a frozen pose.
- **Successive plays hard-cut** — each `PlayAnimation` replaces the last with no blend, so a "combo" of three attacks looks like it's cancelling itself.

The mesh stays in single-node mode until something flips it back to `EAnimationMode::AnimationBlueprint` — so one stray `PlayAnimation` poisons all subsequent locomotion.

**Correct pattern for attack/reaction anims on a Character**: wrap the `AnimSequence` as an `AnimMontage` (`animmontage_apply`, slot `DefaultSlot`) and play it via `UPlayMontageCallbackProxy::CreateProxyObjectForPlayMontage` (or `ACharacter::PlayAnimMontage`). Montages play on the AnimBP's `DefaultSlot` node, which **blends over** the locomotion graph — walking keeps animating, and a new montage cleanly blends out the previous one. The stock `ABP_Unarmed` (and most UE5 humanoid ABPs) already contain a `DefaultSlot` node, so no AnimBP edit is needed. `PlayAnimation` is only appropriate for a mesh with NO AnimBP (e.g. a static prop you're puppeting) or a deliberately AnimBP-less actor.

### Character pawn — minimum-viable mesh + animation setup

A `Character`-parent BP with a SkeletalMesh assigned but **no AnimClass** ships T-posing — the mesh has bones but no animation graph driving them. Both fields are required as a pair on the inherited `Mesh` component:

```jsonc
"component_overrides": {
  "Mesh": {
    "properties": {
      "SkeletalMeshAsset": "/Game/Characters/Mannequins/Meshes/SKM_Manny_Simple.SKM_Manny_Simple",
      "AnimClass":         "/Game/Characters/Mannequins/Anims/Unarmed/ABP_Unarmed.ABP_Unarmed_C",
      "RelativeLocation":  "(X=0,Y=0,Z=-90)",   // align feet to capsule floor
      "RelativeRotation":  "(Pitch=0,Yaw=-90,Roll=0)"   // face +X
    }
  }
}
```

If you skip `AnimClass`, the mesh sits in its reference pose at runtime — easy to miss because the static thumbnail in the BP editor LOOKS animated.

For a non-Character `Actor` parent with a manually-added `SkeletalMeshComponent`, use the same properties under `components.Mesh.properties` instead of `component_overrides.Mesh.properties`.

### Character mesh alignment (floating-mesh gotcha)

A bare `Character` parent places `Mesh` at the capsule **center** so a humanoid mesh's feet float above the ground. The location/rotation values above match the engine-default skeletal mesh orientation; adjust if your mesh asset uses a different forward axis.

> **Component name varies by parent.** Stock `ACharacter` exposes its skeletal mesh as **`Mesh`** with property `SkeletalMeshAsset`. Some C++ subclasses (notably `BP_SideScrollingCharacter` and its peers) rename the subobject to **`CharacterMesh0`** with property `SkeletalMesh` (no `Asset` suffix). `component_overrides.Mesh.properties.SkeletalMeshAsset` works for the former, fails silently for the latter. When in doubt, `blueprint_get` the parent class once to see the actual SCS variable name + property keys before authoring overrides.

### Character movement

For Pawn/Character subclasses, **don't `SetActorLocation`** — it teleports, bypasses the movement component, and leaves the AnimBP stuck in idle/T-pose (no velocity = no walk). Use:

- `Pawn::AddMovementInput(WorldDirection, ScaleValue, bForce)` — continuous Tick/timer-driven input toward a direction (typical for "flee").
- `AIBlueprintHelperLibrary::SimpleMoveToLocation(Controller, Goal)` — one-shot pathfinding (needs AIController).
- `AIBlueprintHelperLibrary::SimpleMoveToActor` — same, target is an actor.

A Character that overrides `MaxWalkSpeed` / `bOrientRotationToMovement` / `RotationRate` must be driven by `AddMovementInput` or those overrides are dead config.

---

## CDO spec

Direct writes to the Blueprint's Class Default Object.

```jsonc
"cdo": {
  "bUseControllerRotationYaw": "false",
  "InitialLifeSpan":           "5.0"
}
```

Values are passed as strings. Numbers/bools are serialized to strings automatically.

---

## Timer spec (⭐ declarative shorthand)

Generates `BeginPlay → SetTimerByFunctionName(target=self, …)` in the EventGraph.

```jsonc
{
  "function": "PickAndMove",
  "interval": 0.3,                                 // seconds
  "looping":  true,
  "start":    "BeginPlay" | "Manual",
  "initial_delay": 0                               // optional
}
```

**Idempotent, round-trips.** Tagged `declarative:timer:<id>`. Re-apply reuses; `null` deletes.

⚠ Don't use `interval: 0` for a "run once on BeginPlay" (e.g. build a HUD next frame) — `SetTimer` logs `passed a negative or zero time` and is ignored. Use a small positive interval like `0.05` with `looping: false`. (Or, if you don't need the one-frame defer, just wire your logic straight off the `BeginPlay` event in `graphs.EventGraph`.)

---

## Subscription spec (⭐ declarative shorthand)

Cross-BP delegate subscription: generates `CustomEvent + AddDelegate + (optional) BeginPlay+FindActor` wiring.

```jsonc
{
  "source_bp_class": "/Game/.../BP_Source.BP_Source_C",   // ⚠ MUST include "_C" suffix
  "dispatcher":      "OnPing",
  "handler":         "OnSourcePing",   // CustomEvent created on THIS BP
  "bind":            "BeginPlay+FindActor" | "Manual"
}
```

**Bind modes** — `BeginPlay+FindActor` wires `BeginPlay → GetActorOfClass → AddDelegate`; `Manual` creates the nodes only, you wire BeginPlay via `graphs.EventGraph.edges`.

**Use this whenever you'd otherwise hand-author `GetActorOfClass + AddDelegate`** — even if your BP is also placed in the level. The reason is a timing race: `GameMode`-spawned Pawns run `BeginPlay` BEFORE level-placed actors are findable, so `GetActorOfClass(LevelActor_C)` at the Pawn's BeginPlay returns `None` and the subsequent `AddDelegate` fails with `Accessed None trying to read property in not an UClass`. The `BeginPlay+FindActor` bind mode handles this race; hand-rolled doesn't. If you're writing the manual pattern you almost certainly want this shorthand instead.

**Requirement**: the source BP must be compiled when applied — the server reads the dispatcher's signature to generate matching CustomEvent params. Uncompiled → `BAD_REFERENCE`.

**Limit — `source_bp_class` must be an `AActor`, not a component.** `BeginPlay+FindActor` wires `GetActorOfClass(source)`, which only resolves Actors. To subscribe to a dispatcher that lives on a *component* of some actor (e.g. `BP_Dummy.HealthComp.OnDied`), use `bind: "Manual"` and hand-author in `graphs.EventGraph`: `GetActorOfClass(BP_Dummy_C) → GetComponentByClass(BP_HealthComponent_C) → AddDelegate(target.OnDied → handler.Delegate)`. The MCP catches `source_bp_class` not being an `AActor` subclass at validate time.

**Handler-name collisions.** The handler materialises as a `CustomEvent` in `EventGraph`. Names collide with `functions.<X>` (validator catches this — pick distinct), with `graphs.<X>` (same namespace), AND with the source BP's own member names. If your subscription handler needs to be called from a function body, use `bind: "Manual"` so you control the exec wiring — the auto-generated `CustomEvent` lacks an `execute` *input* pin and can't be invoked via `CallFunction`. The pattern is: subscription stores incoming data into a member variable, function reads the variable.

**Idempotent, round-trips.** Tagged `declarative:subscription:<id>:<bind_mode>`. `get` returns spec shape.

### Reading state on another actor

`VariableGet "X"` works **only** for variables declared on THIS BP. **There is no cross-actor `VariableGet`** — the graph builder validates the variable name against the *calling* BP, so `Cast<Other_C> → VariableGet "Health"` fails ("variable not declared on BP"). To read state off another actor, do NOT try to read its variable directly. Instead:
- **Push, don't pull:** have the other BP broadcast a dispatcher (e.g. `OnHealthChanged(NewValue, Max)`) and `subscribe` to it (use the `subscriptions` shorthand) — the idiomatic path for HUD/observer wiring.
- **Or read a component:** `GetActorOfClass(Other_C) → GetComponentByClass(Comp_C)` (pure — wire only its data output), then read the component's own state.

---

## Input bindings spec (⭐ declarative shorthand)

Bind a key to a BP function. Replaces `Tick + WasInputKeyJustPressed(Key)` polling, which silently fails because `FKey` defaults don't survive on raw `CallFunction` nodes.

```jsonc
{
  "key":         "LeftMouseButton",   // any EKeys name: "F", "SpaceBar", "Gamepad_FaceButton_Bottom", ...
  "event":       "Pressed",            // "Pressed" | "Released" | "Held" — default "Pressed"
  "handler":     "OnLMBPressed",       // ⚠ MUST be a function declared in `functions:` (or inherited)
  "consume":     true,                 // optional, default true
  "when_paused": false                 // optional, default false
}
```

**Generated** (varies by parent class):

- **`AActor` (non-Pawn) parents:** belt-and-suspenders. (1) singleton `BeginPlay → GetPlayerController(0) → EnableInput(self, PC)` chain (tag `declarative:input_enable`) — registers the InputComponent every BeginPlay; (2) `cdo.AutoReceiveInput=Player0` for fresh spawns the engine wires in `PreInitializeComponents`; (3) one `K2Node_InputKey` per binding (tag `declarative:input_binding:<id>:<event>`); (4) one `CallFunction(handler)` wired to `InputKey.<event>` (tag `declarative:input_binding:<id>:CallHandler`).
- **`APawn` parents:** the EnableInput chain AND the AutoReceiveInput CDO write are **skipped**. Pawn input flows automatically through the possessing PlayerController — calling `EnableInput(PC)` on a possessed Pawn errors per frame, and `AutoReceiveInput` is an `AActor`-only concept (Pawns use `AutoPossessPlayer`, controlled by the GameMode's `DefaultPawnClass`). Only the K2Node_InputKey + CallFunction(handler) are placed; they compile into class-level bindings the possessed Pawn picks up automatically.

**`handler` is a function, not a CustomEvent.** CustomEvents have no exec input pin; the binding wires `InputKey.Pressed → Call(handler).execute`, which only resolves against declared BP functions (`SkeletonGeneratedClass->FindFunctionByName`). Sections apply in order, so declare in `functions:` first.

**`event: "Held"` — per-Tick-while-pressed** (continuous movement, charge-up, etc.). The server auto-generates:
- A `__held_<id>__` bool variable on the BP (category "Input").
- `K2Node_InputKey.Pressed → VariableSet(__held_<id>__, true)`.
- `K2Node_InputKey.Released → VariableSet(__held_<id>__, false)`.
- A find-or-create singleton `ReceiveTick` event (tag `declarative:input_binding:__shared_tick__`).
- A per-binding `Branch(__held_<id>__)→Call(handler)` chained off the prior Held binding's `else` exec (so multiple Held bindings share the same Tick event without duplicating it).

Use this for `AddMovementInput`-driven walking. The handler is a no-arg function; reach for `KismetSystemLibrary::GetWorldDeltaSeconds` inside if you need per-frame timing. Don't try to do continuous movement via `event: "Pressed"` alone — it fires once per press and produces single-frame nudges.

**Idempotent, round-trips.** Re-apply reuses tagged nodes; `null` deletes the chain. `get` returns input_bindings in spec shape.

---

## Graph spec

```jsonc
{
  "nodes": {
    "beginPlay": {
      "type": "Event",
      "event_name":  "ReceiveBeginPlay",
      "owner_class": "/Script/Engine.Actor"
    },
    "print": {
      "type": "CallFunction",
      "owner":     "/Script/Engine.KismetSystemLibrary",
      "function":  "PrintString",
      "defaults":  {"InString": "Hello"},
      "comment":   "say hello"      // optional, surfaces as NodeComment on the node
    }
  },
  "edges": [
    ["beginPlay.then", "print.execute"]
  ],
  "comment_groups": {                // optional: place comment boxes around named nodes
    "Greeting": {
      "nodes": ["beginPlay", "print"],
      "text":  "Greet on play",
      "color": "(R=0.1,G=0.2,B=0.3,A=0.5)"   // optional FLinearColor literal
    }
  }
}
```

**No `position` fields.** The server lays the graph out automatically: nodes are topologically depth-sorted (sources at x=0, each downstream node one column further right at 360-unit spacing) and within-layer they stack vertically at 200-unit spacing. The spec describes logic, not coordinates. `position` in a spec is silently ignored; `get` doesn't emit it.

**Dotted component access in edge SOURCES.** `["getTop.TopCenter.Z", "nextZ.A"]` reads one component off a struct output: the server auto-inserts the specialized native break node (BreakVector/BreakRotator/…) and wires through it — multiple component reads off the same pin share ONE break node. Works on any struct output whose type has a native break (Vector, Rotator, Transform, …). **Source-only**: a dotted *destination* is a loud error (a component write needs the whole struct — build it with the Make function). This replaces hand-placing `BreakVector` nodes just to read `.X`/`.Z`.

**Comment groups** create a `UEdGraphNode_Comment` box around the named nodes' bounding box (computed after layout). The box's title is `text` (falls back to the group id). Optional `color` is a `FLinearColor` literal. Re-applying replaces the group entirely (no idempotent tagging — comments are read-only display elements).

> **comment_groups are the price of auto-layout, not decoration.** You gave up `position` control (above) to get layout for free — so comment boxes are now the *only* spatial segmentation a reader (or the next `get → mutate → apply`) has. **A graph past ~15 nodes with zero `comment_groups` is incomplete, not lean** — segment it into its phases (e.g. `validate` / `spawn` / `score`). And they're effectively free: a **valid** `comment`/`comment_groups` entry **never fails an apply** (unknown member nodes are reported in `comment_group_errors`, boxes are best-effort) and costs a fraction of a node spec, so **never trim them to shrink a payload** — that's a false economy. (A malformed `comment_groups` TYPE — e.g. an array instead of the object-keyed-by-name shape above — is a spec error and fails `BAD_TYPE` like any other, per strict validation.) `apply` returns a non-blocking `comment_coverage` hint when a large graph is under-segmented; treat it like `unfed_inputs`.

**Debug scaffolding.** Mark throwaway test/debug nodes with `"debug": true` on the node spec — they land with a visible `debug:` comment prefix and round-trip through `get`. When you're done testing, remove ALL of them across every graph with one tiny apply: `{ "path": "...", "strip_debug": true }` — their edges break with them, everything else is untouched. Use this instead of re-sending whole graphs to delete print-chains and test harnesses.

> ⚠️ **Never wire debug nodes INLINE in an exec chain** (`a.then → dbgPrint.execute → b.execute`): stripping severs the chain and silently breaks the surviving logic. **Hang debug taps off a `Sequence` pin instead** — `a.then → seq.execute`, `seq.then_0 → b.execute` (real flow), `seq.then_1 → dbgPrint.execute` (tap) — then `strip_debug` removes the tap and the real flow is untouched. (The Sequence itself stays; an unused `then_1` is harmless.)

The spec wholesale-replaces graph contents on every apply (except for nodes tagged `declarative:*`, which are preserved). `blueprint.get` returns the same node/edge/comment_groups shape — `get → mutate → apply` round-trips.

### Node types

#### Event

K2Node_Event — requires `event_name` + `owner_class`

#### CustomEvent

K2Node_CustomEvent — requires `event_name`; pass `params: [...]`. **No `execute` input pin.** Only fires from (a) an external delegate broadcast wired to its `OutputDelegate`, or (b) `CallFunction(owner=<this BP class>_C, function=<event_name>)` from the same BP. Lives ONLY in `EventGraph` (Ubergraph); function graphs reject the node type with a clear error.

#### CallFunction

K2Node_CallFunction — requires `function`; pass `defaults: {...}` for pin defaults. `owner` is required for ENGINE/native members (e.g. `K2_GetActorLocation` → `owner: /Script/Engine.Actor`). **Omit `owner` to call a function on THIS BP** (a self call) — `owner` set to this BP's own `_C` path routes the same way. Self calls resolve against the BP's SKELETON class, which acquires functions the moment the same apply's `functions:` section runs — so **declaring a function AND a graph body that calls it is ONE apply** (`functions:` is processed before `graphs:`; sections run in order). No compile round-trip needed for same-BP calls. An unknown function now FAILS LOUDLY at placement with near-miss suggestions ("did you mean: FMax, ...") — nothing places half-resolved. **Cross-BP calls still take two applies by nature**: `CallFunction(BP_B_C, "DoX")` from BP_A needs BP_B applied + `compile:true` FIRST (the function must exist on B's generated class before A references it). **CustomEvent→CustomEvent within one EventGraph apply remains the one same-BP exception**: a `CallFunction(function:"DoCombo")` in the same `graphs.EventGraph` apply that (re)creates the `DoCombo` CustomEvent can't resolve (the skeleton only sees the event after the graph lands) — the placement error tells you so. Cheapest workaround: fire the sibling event via **`K2_SetTimer(self, FunctionName="DoCombo", Time=0.0)`** — the FunctionName string default needs no author-time pin resolution. (Or split into a second apply.)

#### CallDelegate

K2Node_CallDelegate — broadcast a dispatcher. Fields: `dispatcher` (delegate name), `external_owner_class` (optional, BP `..._C` path for cross-BP broadcast). Pins after reconstruct: `execute`/`then`/`self` + one input pin per dispatcher param (e.g. `DistanceToPlayer`).

#### AddDelegate

K2Node_AddDelegate — subscribe to a dispatcher. Fields: same as CallDelegate. Pins: `execute`/`then`/`self`/`Delegate` (input). Wire a CustomEvent's `OutputDelegate` (output) to this node's `Delegate` (input). **The CustomEvent and the AddDelegate must live in the SAME graph** — a `CustomEvent.OutputDelegate` declared in `EventGraph` is invisible to function graphs, so `AddDelegate` placed inside a function body can't bind to it. Place the `AddDelegate` in `EventGraph` alongside the CustomEvent, and use the "trampoline" pattern: function body calls a CustomEvent (via `CallFunction(self_C, EventName)`) that does the AddDelegate. **Component delegates (`OnComponentBeginOverlap`, `OnComponentHit`, etc.) ARE bindable** — set `external_owner_class` to the COMPONENT'S class (e.g. `/Script/Engine.PrimitiveComponent`; overlap/hit delegates live on `UPrimitiveComponent`, not a specific subclass) and wire this node's `self` pin to the component reference (a `VariableGet` of the SCS component, or `GetComponentByClass`). The bound CustomEvent must match the delegate signature (overlap: `OverlappedComponent, OtherActor, OtherComp, OtherBodyIndex, bFromSweep, SweepResult`). This is the proper event-driven path — use it instead of per-Tick `SphereOverlapActors` polling for collision/overlap reactions. (Verified: `external_owner_class:"/Script/Engine.PrimitiveComponent"` + `dispatcher:"OnComponentBeginOverlap"` resolves cleanly.) ⚠ **A CustomEvent handler silently drops STRUCT-typed params**: an overlap CustomEvent declared with the full 6-param signature loses its `SweepResult` (`FHitResult`) param → it lands with 5/6 pins → the delegate-signature match FAILS at compile (the apply may report `ok:true`; the error shows only in the embedded `compile` block). **For a simple "player/actor enters a radius" trigger, prefer the Actor-level events `ReceiveActorBeginOverlap` / `ReceiveActorEndOverlap`** (single `OtherActor` param — signature-safe, no struct) on an actor that has a collision component. Far less fragile than a component-delegate CustomEvent; reserve the latter for cases that genuinely need the component-level event and use only its non-struct args.

#### IfThenElse / Branch

K2Node_IfThenElse — exec output pins are `then` and `else` (NOT `true`/`false`); condition input pin is `Condition`.

#### DynamicCast / Cast

K2Node_DynamicCast — requires `target_class`. **Always wire the cast's `execute` pin into the exec chain** (e.g. `prev.then → cast.execute → next.execute`), even if you only consume `cast.AsX_C` as data. An unwired cast is silently pruned at compile and downstream nodes that read its data output then see null — surfaces as `AccessedNone` at runtime.

#### BreakStruct

K2Node_BreakStruct — requires `struct` (the UScriptStruct path; a `datatable_apply` row struct is `<table_path>_Row`, e.g. `/Game/Dialog/DT_Dialog_Row`). **Math structs auto-route to their specialized native function**: `BreakStruct{struct:"/Script/CoreUObject.Vector"}` places `KismetMathLibrary::BreakVector` (same for Rotator/Vector2D/Transform/Quat/DateTime…) — the engine DISALLOWS the generic node on these (it compiles with only a warning and its pins read ZERO at runtime). Generic pin naming still works: the struct input pin answers to the TYPE name (`brk.Vector` → `InVec`) when unambiguous. Output pins are the struct's fields **by their clean field names** — author `break.Line`, NOT the GUID-mangled internal name `break.Line_2_<guid>`. (UserDefinedStruct member pins are stored GUID-mangled; the placer aliases the clean name → the mangled pin, matching what `datatable_apply` does for row literals.) **THIS is how you read a DataTable row in a graph** — don't hardcode the data. Recipe: place a `CallFunction(owner:"/Script/Engine.DataTableFunctionLibrary", function:"GetDataTableRowFromName")` — this node is **IMPURE (has exec pins)**, params are `Table` (the DataTable ref) + `RowName`, output is `OutRow`. Wire `prev.then → getRow.execute`, `getRow.then → next.execute`, and `getRow.OutRow → break`'s struct input pin; then read `break.<Field>`.

#### MakeStruct

K2Node_MakeStruct — requires `struct` (UScriptStruct path). **Math structs auto-route to the specialized native function** (`MakeStruct{struct:".../Vector"}` → `KismetMathLibrary::MakeVector`; the struct OUTPUT answers to the type name, e.g. `mk.Vector` → `ReturnValue`) — see BreakStruct above for why. Input pins are the fields **by their clean field names** (same GUID-mangle aliasing as BreakStruct); output is the assembled struct.

#### ExecutionSequence / Sequence

K2Node_ExecutionSequence — starts with `then_0`/`then_1`; pass `pins: N` to grow to `then_0..then_{N-1}`.

#### VariableGet / VariableSet

K2Node_VariableGet / Set — requires `variable` (the var name; `var_name` also accepted). Without `owner_class`, the variable must already be declared on THIS BP. **Both Get and Set accept `owner_class`** (a class path) for a cross-BP / native property — e.g. `{type:"VariableGet", variable:"bShowMouseCursor", owner_class:"/Script/Engine.PlayerController"}` — then wire the node's `self`/target pin to an instance of that class. The property must be a Blueprint-visible `UPROPERTY`. `get` round-trips `owner_class` on external nodes.

#### CreateWidget

K2Node_CreateWidget — requires `widget_class`. Emits a **benign** `unfed_inputs` warning for the `Class` pin even when `widget_class` is set (the class is baked into the node, not a wired pin) — ignore it.

#### WidgetComponent props

The render-space enum property is named **`Space`** (values `World`/`Screen`), NOT `WidgetSpace` — set via `components.<x>.properties: { Space: "Screen" }`.

#### Knot

K2Node_Knot (reroute)

#### GetArrayItem

K2Node_GetArrayItem

#### MakeArray

K2Node_MakeArray — wildcard-typed; pin type is inferred from the first connection. Optional `elements` (default 1) seeds the input-pin count. **Input slots are `[0]`, `[1]`, … ; the OUTPUT pin you wire to the consumer is named `Array`** (e.g. `myMakeArray.Array → overlap.ObjectTypes`, NOT `myMakeArray.[0] → …`). **Enum-typed defaults work**: once the element type resolves, `defaults: { "[0]": "Pawn" }` sets slot 0 to the enum-name literal. ⚠ Match the enum value to your target's actual collision object type — a plain `AActor` (e.g. a dummy whose root is a SkeletalMeshComponent) is usually **`WorldDynamic`**, NOT `Pawn`; only `APawn`/`ACharacter` are `Pawn`. Picking the wrong one makes the overlap silently return nothing.

#### ForEachLoop

K2Node_MacroInstance pointing at the StandardMacros `ForEachLoop` macro. Pins: `execute` (in) / `Array` (in) → `LoopBody` (out exec) + `Array Element` + `Array Index` → `Completed` (out exec). Use to iterate the TArray returned by `SphereOverlapActors`, `GetAllActorsOfClass`, etc. — wire `LoopBody → <body>.execute` and `Array Element → <body>.<actor>`. The output pin names contain spaces; the forgiving pin-lookup matches case-insensitively but not space-insensitively, so spell them exactly.

#### ForLoop / ForLoopWithBreak / WhileLoop

K2Node_MacroInstance pointing at the matching StandardMacros macro — **use these for counted / grid iteration instead of recursion or a hand-built N-element MakeArray.** `ForLoop` pins: `execute` (in) + `FirstIndex` / `LastIndex` (int inputs, inclusive) → `LoopBody` (out exec) + `Index` (int) → `Completed` (out exec). `ForLoopWithBreak` adds a `BreakLoop` exec input; `WhileLoop` takes a `Condition` bool. For an N×M grid use one `ForLoop FirstIndex=0 LastIndex=N*M-1` with `Index%W` / `Index/W` — far simpler and safer than deep recursion.

#### Self

K2Node_Self

#### FunctionEntry

K2Node_FunctionEntry — only inside a function graph (`graphs.<fn_name>`). Resolves to the pre-existing entry node UE creates when the function is created.

### ⚠ Runtime behavior (compile-clean ≠ works) → see the `runtime/` notes
A graph that compiles and starts PIE clean can still do nothing at runtime. The general UE engine semantics that decide whether authored gameplay actually behaves — possession/movement, collision/overlap, lifecycle/spawning — now live in focused, game-agnostic notes; read the relevant one before authoring that kind of logic:
- moving/AI/input-driven pawn → [`runtime/pawns-movement.md`](./runtime/pawns-movement.md)
- overlaps/triggers/hits → [`runtime/collision.md`](./runtime/collision.md)
- BeginPlay/Tick/timers/spawning → [`runtime/lifecycle.md`](./runtime/lifecycle.md)

### Commonly misnamed pins (verified — these bite on the first authoring pass)
The `edges_failed[].why` response lists every pin on both nodes, so a wrong name is a one-shot fix — but author these right the first time:
- **`Len`** (string length, `/Script/Engine.KismetStringLibrary`): input pin is **`S`**, not `InString`. (`PrintString`'s text pin IS `InString`.)
- **`SetHiddenInGame`**: bool input is **`NewHidden`**, NOT `bNewHidden` (despite the C++ param being `bNewHidden`).
- **`SetInputMode_GameOnly` / `SetInputMode_UIOnlyEx`** (`/Script/UMG.WidgetBlueprintLibrary`): the controller pin is **`PlayerController`**, not `InPlayerController`. (`SetInputMode_UIOnlyEx` also takes `InWidgetToFocus`.)
- **`SetVisibility`** (widget) takes an `ESlateVisibility` **enum** — you CANNOT feed it from `SelectInt`/an int (int→enum is rejected). Branch on the condition and place two `SetVisibility` nodes with **enum-literal node defaults** (`defaults:{InVisibility:"Visible"}` / `"Collapsed"`); enum-name literal defaults DO resolve on a node default (just not as a graph value pin).
- **`BreakStruct`/`MakeStruct` struct pin**: the single struct INPUT pin (the struct to break) / struct OUTPUT pin (the assembled struct) is named after the **struct type** (e.g. `DT_Dialog_Row`), NOT `OutRow`/`struct`/`brk`. Wire `getRow.OutRow → break.<StructTypeName>`. (The member field pins, by contrast, use clean field names — see the BreakStruct row above.)
- **Component owner modules** for `CallFunction`/component classes: `WidgetComponent` is `/Script/UMG.WidgetComponent` (NOT `/Script/Engine`). Most scene components are `/Script/Engine`; UMG-related ones are `/Script/UMG`.
- **Common struct load paths** (for `MakeStruct`/`BreakStruct` `struct`, property literals, etc. — drop the `F` prefix; the module is the dice-roll, so use this table):

  | Struct | Path |
  |---|---|
  | `FVector` / `FRotator` / `FTransform` / `FVector2D` | `/Script/CoreUObject.Vector` / `.Rotator` / `.Transform` / `.Vector2D` |
  | `FLinearColor` / `FColor` | `/Script/CoreUObject.LinearColor` / `.Color` |
  | `FHitResult` | `/Script/Engine.HitResult` |
  | `FAnchors` | `/Script/Slate.Anchors` — **NOT** `/Script/SlateCore` (verified the hard way) |
  | `FMargin` / `FSlateColor` / `FSlateBrush` | `/Script/SlateCore.Margin` / `.SlateColor` / `.SlateBrush` |
  | DataTable row structs | `<table_path>_Row` (see BreakStruct) |

  Rule of thumb: core math → `/Script/CoreUObject`; gameplay structs → `/Script/Engine`; Slate layout splits between `/Script/Slate` (Anchors) and `/Script/SlateCore` (Margin, colors, brushes).
- **`SpawnActorFromClass` / `BeginDeferredActorSpawnFromClass`**: the class input pin is **`ActorClass`**, not `Class`. (And the spawn's `ReturnValue` is a generic `AActor` — insert a `DynamicCast` to wire it into a typed `_C` pin, and wire the cast's exec.)
- **`MakeVector` / `MakeRotator` / `MakeTransform` are `CallFunction` nodes** (`owner:/Script/Engine.KismetMathLibrary`), NOT node `type`s. Only `MakeStruct`/`MakeArray` are node types. `MakeTransform` pins are `Location`/`Rotation`/`Scale`. (For an arbitrary struct, `MakeStruct{struct:"/Script/..."}` also works — e.g. `MakeStruct{struct:"/Script/CoreUObject.Transform"}`.)
- **`FVector` / `FRotator` / `FVector2D` pin defaults** in a node's `defaults: {...}`: both the struct-literal form (`"(X=10,Y=0,Z=30)"`, `"(Pitch=-35,Yaw=45,Roll=0)"`) and the bare CSV the pin stores internally (`"10,0,30"`, `"-35,45,0"`) are accepted — the server normalizes the literal to the pin's form. A value that still doesn't parse now **fails loudly** (`VERIFY_FAILED`) instead of silently leaving the pin at `(0,0,0)`. (Omitted fields like `Roll` default to 0.)

### Prefer several small functions over one mega-graph

A 50-node EventGraph that does five jobs (validate → trim → reposition → spawn → score) is hard to read, hard to comment, and expensive to `get → mutate → apply`. **Decompose it the way you'd refactor code:** pull each job into its own small function (`IsMiss`, `TrimBlock`, `SpawnOffcut`, `AdvanceScore`) and leave the EventGraph as a short orchestrator that calls them in sequence. Function-graph support is already here (below), each function is legible on its own, and each round-trips as a small independent graph. Reach for this whenever one graph grows past ~20 nodes or visibly does more than one thing.

### Function-graph specifics

When you author a function body via `graphs.<fn_name>`:
- The function's `FunctionEntry` node already exists when the function is created. Reference it with `{"type": "FunctionEntry"}` — the builder resolves it to the surviving instance (the wholesale-replace for function graphs preserves protected entry nodes).
- The entry node's exec output pin is named `then` — wire from `entry.then` to your first body node.
- For void (no-return) functions, there is no separate "FunctionResult" node — the function ends when its exec chain runs out.
- **Return values ARE supported.** Declare `return_type` (+ `return_sub_class` for object/struct returns) on the function spec. There are no math aliases — `return_type:"vector"` is rejected; write **`return_type:"struct", return_sub_class:"/Script/CoreUObject.Vector"`** (same for Rotator/Transform — see the struct-path cheat table); the function is created WITH a `FunctionResult` node. In the body graph, reference it with `{"type": "FunctionResult"}` (resolves to the surviving result node, like `FunctionEntry`), then wire your computed value into its `ReturnValue` input pin and `prev.then → result.execute`. The caller reads the value off the `CallFunction` node's `ReturnValue` output pin. This makes a pure `GetItemData(Row) → (Color, Name)`-style helper possible instead of side-effect-and-read-member-var chains. (`pure: true` makes it a data-only pure function — no exec pins on the call.)
- **To DELETE a function, set `functions.<name>: null`** — NOT `graphs.<name>: null` (a graph spec must be an object → `BAD_TYPE`). Deleting the function removes its body graph with it.
- **`is_array` works on function params** (e.g. `params:[{name:"Items", type:"name", is_array:true}]`) — the param pin is a real array. (Earlier this was silently ignored and the builder coerced a scalar with MakeArray wrappers; fixed.)
- **Function-local variables**: declare under the function spec — `"locals": { "<Name>": { "type": "real", "sub_class"?: "/Script/...", "default"?: "0" } }` (same shape as `variables:`). In that function's body, `VariableGet`/`VariableSet` of the name resolves to the LOCAL first (tighter scope wins; the BP member is shadowed). **This is the designed fix for the pure-chain re-evaluation trap**: pure chains re-run at every consumer, so a value consumed after a mid-chain `VariableSet` reads post-mutation state — instead, snapshot the chain into a local once (`set local → then`), then consume the local freely regardless of exec order. `get` round-trips `locals` and marks local get/set nodes with `local: true`.

**Setting a property on ANOTHER actor (cross-actor)** — `VariableGet`/`VariableSet` default to a self member, but pass `owner_class` (a `/Script/...` or `/Game/.../X_C` class path) to read/write a `BlueprintReadWrite` property on a different class, then wire the node's `self` pin to that object. E.g. show the mouse cursor for a modal UI: `GetPlayerController → VariableSet{owner_class:"/Script/Engine.PlayerController", variable:"bShowMouseCursor", defaults:{bShowMouseCursor:"true"}}` with `gpc.ReturnValue → set.self` and `prev.then → set.execute`. (`SetShowMouseCursor` is not a UFUNCTION, so this property-set is the path.)

Function bodies authored this way run cleanly from a `timers.<id>.function: "<fn_name>"` trigger — the timer fires `SetTimerByFunctionName` on the BP, which invokes the function whose body you authored.

### Pure vs impure

Edges into `pure.execute` or out of `pure.then` fail with a clear error pointing at the offending edge. **Pure** includes: `GetPlayerPawn`, `GetController`, `WasInputKeyJustPressed`, all `KismetMathLibrary`, `IsValid`, `K2_GetActorLocation`, `K2_GetActorRotation`, `K2_GetRandomReachablePointInRadius`, `GetMovementComponent`, `Array_Get/Length`, and — **counterintuitively** — every `const`-member accessor on AActor: **`GetComponentByClass`**, **`K2_GetComponentsByClass`**, `GetOwner`, `GetWorld`, `GetClass`. These sound action-y ("get me the component!") but UHT auto-flags `const` getters as `BlueprintPure` even when the UFUNCTION line says `BlueprintCallable`. Wire their **outputs** into other nodes — never wire exec into/out of them.

**Impure** lookalikes (these DO need an exec edge): `GetActorOfClass` (non-const), `GetAllActorsOfClass`, `GetAllActorsOfClassWithTag`, `SpawnActorFromClass`, `SetActorLocation`, `AddActorWorldOffset`, anything that mutates state.

If your spec wires `execute`/`then` on a pure node, the response includes `edges_failed[].why` naming the function with the "pure (no exec pins)" hint. Strip the exec edge and re-apply.

### Owner module quick-reference

When `CallFunction` fails with "could not load owner", the `owner` is on a different module than you guessed. Cheat list:

| Function or class | Owner |
|---|---|
| `K2_GetActorLocation`, `GetActorForwardVector`, `AddActorWorldOffset`, all `AActor::*` | `/Script/Engine.Actor` |
| `ApplyDamage`, `GetActorOfClass`, `GetAllActorsOfClass`, `SpawnActorFromClass` | `/Script/Engine.GameplayStatics` |
| `PrintString`, `SphereOverlapActors`, `DrawDebugSphere` | `/Script/Engine.KismetSystemLibrary` |
| `Vector_Distance`, `Subtract_DoubleDouble`, all scalar/vector math | `/Script/Engine.KismetMathLibrary` |
| `PlayMontageCallbackProxy`, `CreateProxyObjectForPlayMontage` | `/Script/AnimGraphRuntime.PlayMontageCallbackProxy` (NOT Engine) |
| `UPlayAnimationCallbackProxy` | `/Script/AnimGraphRuntime.PlayAnimationCallbackProxy` |
| `SetSkeletalMeshAsset`, `SetAnimInstanceClass` | `/Script/Engine.SkeletalMeshComponent` |
| `AddToViewport`, `RemoveFromParent`, all `UUserWidget::*` BP | `/Script/UMG.UserWidget` |
| `SetPercent`, `SetFillColorAndOpacity` (ProgressBar) | `/Script/UMG.ProgressBar` |
| `SetText` (TextBlock) | `/Script/UMG.TextBlock` |
| `SetSkeletalMeshAsset` on a Character's Mesh | `/Script/Engine.SkeletalMeshComponent` |

When in doubt, `blueprint_get` the existing class to see what module it lives on, or search the engine source for the UFUNCTION declaration's class.

### Commonly-misnamed pins & functions

| Function | Owner | Input pins | Notes |
|---|---|---|---|
| `Vector_Distance` | `KismetMathLibrary` | `V1`, `V2` (NOT A/B) | returns real |
| `Subtract_VectorVector` / `Add_VectorVector` | `KismetMathLibrary` | `A`, `B` | returns vector |
| `Subtract_DoubleDouble` / `Add_DoubleDouble` / `Multiply_DoubleDouble` / `Divide_DoubleDouble` / `LessEqual_DoubleDouble` etc. | `KismetMathLibrary` | `A`, `B` | UE 5.7 uses **`Double`** in the function name for scalar real math — NOT `Float`. The function `Subtract_FloatFloat` does not exist; trying it gets "function not loadable". |
| `SphereOverlapActors` | `KismetSystemLibrary` | `WorldContextObject`, `SpherePos`, **`SphereRadius`** (NOT `Radius`), `ObjectTypes`, `ActorClassFilter`, `ActorsToIgnore`, `OutActors` | impure. **Two silent-nothing traps**: (1) `SphereRadius` defaults to **0** if you don't set it as a node default → matches nothing. Always set it (e.g. `defaults: { SphereRadius: "120" }`). (2) `ObjectTypes` (a `TArray<EObjectTypeQuery>`) **must be wired to a non-empty `MakeArray` — even if you also set `ActorClassFilter`** (the node won't compile with an unwired Array input: "Array inputs must have an input wired"). `ActorClassFilter` narrows on top, it's not a substitute. (3) Match the object-type enum to the target's **collision object type**: a plain `AActor` (dummy with a SkeletalMesh root) is `WorldDynamic`; only `APawn`/`ACharacter` are `Pawn`. Wrong type → zero hits. So a non-Pawn dummy needs `MakeArray defaults:{ "[0]": "WorldDynamic" }`, wired `MakeArray.Array → overlap.ObjectTypes`. |
| `MakeColor` | `KismetMathLibrary` | `R`, `G`, `B`, `A` | makes an `FLinearColor`. The UFUNCTION is `MakeColor`; the placer also accepts `MakeLinearColor` (the BP display-name) as an alias and remaps it — without that, `MakeLinearColor` placed with **zero pins**. `MakeVector` / `MakeRotator` / `MakeTransform` exist under their own names. |
| `HSVToRGB` | `KismetMathLibrary` | `H` (0-360), `S`, `V`, `A` | The go-to for "random vibrant color": roll `H` via `RandomFloatInRangeFromStream(0,360)` and keep `S`/`V` near 1. UFUNCTION is `HSVToRGB` (not `HSV_ToRGB` / `HSVtoRGB`); returns `FLinearColor`. |
| `FClamp` / `FMax` / `FMin` | `KismetMathLibrary` | `Value`,`Min`,`Max` / `A`,`B` | **The scalar (double) clamp/max/min trio** — BP displays "Clamp (Float)" etc., but the UFUNCTIONs are `FClamp`/`FMax`/`FMin` (the `*_DoubleDouble` pattern from Add/Subtract does NOT extend here; `Max_DoubleDouble` never existed). The placer aliases `Clamp/Max/Min_DoubleDouble` (and `_FloatFloat`) → `FClamp`/`FMax`/`FMin`, and any still-unknown function now fails LOUDLY with did-you-mean suggestions instead of placing a zero-pin node. Integer variants are `Clamp`/`Max`/`Min` (plain), int64 `ClampInt64`/`MaxInt64`/`MinInt64`. |
| `K2_SetTimer` | `KismetSystemLibrary` | `Object` (the self/target), **`FunctionName`** (FString — name of a UFUNCTION on Object), `Time` (real, seconds), `bLooping` (bool), `InitialStartDelay` (real, optional) | impure. **Manual one-shot timer pattern**: for "do X after N seconds" where the `timers` shorthand doesn't fit (e.g. firing from a function body, or with a runtime-computed delay like `Montage->GetPlayLength() * 0.6`), use `K2_SetTimer(self, "MyFunc", duration, false)`. The `FunctionName` argument is a literal string default; type the function name as a string in `defaults`. |
| `PlayAnimMontage` | `/Script/Engine.Character` | `AnimMontage`, `InPlayRate` (real, default 1.0), `StartingSection` (name, optional) — returns the montage's `Duration` as `ReturnValue` (real, seconds). | impure. Different from `UAnimInstance::Montage_Play` (which has `StartingPosition` instead of `StartingSection` and lives on the AnimInstance, not the Character). Pair the `ReturnValue` with `K2_SetTimer` for "attack ended" timing without needing the callback proxy. |
| `Multiply_VectorFloat` | `KismetMathLibrary` | `A` (vec), `B` (real) | returns vector |
| `K2_GetRandomReachablePointInRadius` | `NavigationSystemV1` | `Origin`, `Radius` | pure |
| `SimpleMoveToLocation` | `AIBlueprintHelperLibrary` | `Controller`, `Goal` (NOT GoalLocation) | impure |
| `SpawnActorFromClass` ⚠ | `GameplayStatics` | — | **Do NOT use the bare name for runtime spawning** — it binds the **editor-only** overload: it compiles, then fails at compile with *"Only for use in Editor Utility Blueprints."* Use the deferred pair instead: `BeginDeferredActorSpawnFromClass(WorldContextObject=self, ActorClass, SpawnTransform, CollisionHandlingOverride)` → configure the returned actor (cast its component, set mesh/material, etc.) → `FinishSpawningActor(Actor, SpawnTransform)`. (This is also how you set per-instance properties before BeginPlay runs.) |
| `SetRandomStreamSeed` + `RandomFloatFromStream` / `RandomIntegerInRangeFromStream` | `KismetMathLibrary` | `SetRandomStreamSeed(Stream, NewSeed)`; the `*FromStream` nodes take the `Stream` by ref | **The determinism primitive — use it for any "same seed → same output" task.** Keep an `FRandomStream` member variable; call `SetRandomStreamSeed(Stream, Seed)` once at the top of the build, then draw ONLY via `*FromStream(Stream)` — the by-ref stream advances in place, so successive draws are a fixed, reproducible sequence for a given seed. **Never** use the global `RandomFloat` / `RandomFloatInRange` / `RandomInteger` where determinism matters: they pull from a shared non-deterministic stream and break same-seed-same-output. The `*FromStream` draw nodes are **pure** (data-only, no exec pins) — wire only their data output; wiring `execute`/`then` on them fails the edge. |
| `SelectInt` / `Select` | `KismetMathLibrary` | `A`, `B`, **`bPickA`** (bool; NOT `PickA`) | returns the picked value; `bPickA=true` → `A`. The `b` prefix on the condition pin trips people. |
| **generic `AActor`/`UObject` output → a class-typed pin** | — | — | The schema **rejects** a direct connect from a generic `AActor`/`Object` output (e.g. `BeginDeferredActorSpawnFromClass.ReturnValue`, a `SpawnActor` return, `GetActorOfClass.ReturnValue` consumed by a typed pin) into a pin typed to a specific class (`Foo_C`, e.g. `AddDelegate.self`). Insert a `DynamicCast(target_class=Foo_C)` (or route via a typed `VariableGet`) between them — same family as the `VariableSet.X` / `AddToViewport.self` cases, generalized. |

When unsure of pins, **don't probe node-by-node** — two things now hand you the full picture in one shot:
- On any edge failure, `edges_failed[].why` lists **both endpoints'** real pins (the bad pin's node *and* the other node), so one response reveals every involved node's pins.
- The **real apply** returns a per-graph `graphs.<name>` report with `created_nodes`, `edges_failed`, and `unfed_inputs` — the apply itself IS your pin validation. Apply, then read that report (plus the compile status / `blueprint_get` `_status`) and fix any failures. Placement/edge errors roll back per the `rollback_on_*` knobs, so a bad apply doesn't leave junk behind.
- **`unfed_inputs`** (warnings, non-blocking) flags an input pin on a node whose output IS used downstream that is *neither wired nor given a default* — it silently falls back to its zero/empty value at runtime (the classic "compiles clean but wrong" trap, e.g. a `Conv`/`Make*` node with a forgotten input wire). Wire the ones you meant to feed; ignore the ones whose zero/empty default is intended.
- **`dry_run` does NOT validate graphs.** `b_dry_run:true` is a side-effect-free **resource diff only** (created/updated/deleted/unchanged) — it never builds, compiles, or previews graph nodes, and returns no `graphs.<name>` report. (It used to validate on a duplicated blueprint, but duplicating + compiling a BP is not a dry run: that compile spammed the log and left a broken BP in memory that blocked PIE, so it was removed.) Graph/pin errors surface at the real apply, above — there is no pre-mutation preview.

### Forgiving pin lookup

Pin names accept spaces↔underscores, with/without `_C` suffix, case-insensitive. `"AsBPRunner_C"`, `"AsBP Runner"`, `"AsBpRunner"` all match.

---

## Response shapes

### Success

```jsonc
{
  "ok": true,
  "applied": true,
  "path": "/Game/.../BP_Foo",
  "diff": {
    "created":   ["variables.Mana", "components.Mesh"],
    "updated":   ["variables.Health"],
    "deleted":   ["timers.OldTimer"],
    "unchanged": ["functions.PickAndMove"]
  },
  "compile": {"ok": true, "status": "UpToDate"},   // present iff spec had compile: true
  "saved":   true                                    // present iff spec had save: true
}
```

### Failure (any validation or apply error)

```jsonc
{
  "ok": false,
  "applied": false,
  "rolled_back": true,                              // present if mutation started then rolled back
  "errors": [
    {
      "path": "variables.Health.categori",
      "code": "UNKNOWN_KEY",
      "why":  "unknown field 'categori' (did you mean 'category'?)",
      "suggestion": "category"
    },
    {
      "path": "components.Mesh.class",
      "code": "BAD_REFERENCE",
      "why":  "class '/Script/Engine.DoesNotExist' not loadable"
    }
  ]
}
```

**All errors are returned together.** The validator runs over the full spec before any mutation; if anything is wrong, NOTHING applies. Branch on `code` (stable strings — see SKILL.md error code table).

---

## `blueprint.get` shape

Returns the same JSON shape `apply` accepts, plus read-only `_status` / `_*_count` fields:

```jsonc
{
  "ok":   true,
  "path": "/Game/.../BP_Foo",
  "kind": "Blueprint",
  "parent_class": "/Script/Engine.Actor",
  "interfaces": [...],
  "_status": "UpToDate" | "Dirty" | "Error" | "UpToDateWithWarnings",

  // present iff expand=true; otherwise just counts via _*_count
  "variables":   {...}, "dispatchers": {...}, "functions": {...},
  "components":  {...}, "graphs":      {...},
  "timers":      {...},                       // reverse-engineered from tagged graph nodes
  "subscriptions": {...}                      // reverse-engineered from tagged graph nodes
}
```

---

## Worked example — Character BP with timer + dispatcher + overrides

> Replace `<your_*>` placeholders with real `/Game/…` paths. The validator runs `LoadObject` and returns `BAD_REFERENCE` on literal placeholder paths.

```jsonc
blueprint.apply({
  "path": "/Game/CatchMinigame/BP_Runner",
  "kind": "Blueprint",
  "parent_class": "/Script/Engine.Character",

  "variables": {
    "bCaught": {"type": "bool", "default": "false"}
  },
  "dispatchers": {
    "OnFleeing": {"params": [{"name": "DistanceToPlayer", "type": "real"}]}
  },
  "functions": { "PickAndMove": {}, "Catch": {} },

  "component_overrides": {
    "Mesh": {"properties": {
      "AnimClass":         "<your_animbp_C>",
      "SkeletalMeshAsset": "<your_skeletal_mesh>",
      "RelativeLocation":  "(X=0,Y=0,Z=-90)",      // avoid floating-mesh
      "RelativeRotation":  "(Pitch=0,Yaw=-90,Roll=0)"
    }},
    "CharacterMovement": {"properties": {
      "MaxWalkSpeed": "500", "bOrientRotationToMovement": "true",
      "bUseRVOAvoidance": "false", "RotationRate": "(Pitch=0,Yaw=500,Roll=0)"
    }}
  },
  "cdo": {"bUseControllerRotationYaw": "false"},
  "timers": {
    "PickAndMoveTimer": {"function": "PickAndMove", "interval": 0.3, "looping": true, "start": "BeginPlay"}
  },
  "compile": true, "save": true
})
```

Author function bodies via `graphs.<fn_name>` with `{"type":"FunctionEntry"}` as the entry node. Use `subscriptions:` on a separate BP to react to `OnFleeing`; use `input_bindings:` on a separate BP to respond to a key press.

---

## What's not yet implemented

Honest list of gaps in the current build:

- **Function / dispatcher signature mutation** — once a function or dispatcher exists, changing its params returns `unchanged` instead of reconciling. To change params today, set to `null` then re-add.
- **Graph round-trip via `get`** — works: `get` dumps each graph's full `{nodes, edges, comment_groups}` in apply-shape, so `get → mutate → apply` round-trips. Caveats: node types outside the supported vocabulary (see §"Node types") still dump as `{type:"Unknown", _class}` and won't re-apply; comment-group **membership** round-trips but the box geometry is recomputed from member positions on each apply (cosmetic).
- **Dry-run completeness** — `dry_run: true` validates and resolves the path but doesn't compute the would-be diff. Returns `applied: false` only.
- **Asymmetric `get` metadata** — `get` returns underscore-prefixed read-only fields (`_status`, `_variable_count`) that aren't part of the apply schema. They're safe to ignore on read-mutate-apply because the validator will flag any `_` field with `UNKNOWN_KEY`.

When in doubt about a field, send a deliberately-wrong spec and read the `errors[]` — the path-scoped multi-error response will tell you exactly which keys are accepted.
