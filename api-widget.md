# WidgetBlueprint resource — declarative API

Spec for `widget_apply`. Principles match the rest of the API — see [`SKILL.md`](./SKILL.md).

## Spec shape

```jsonc
{
  "path": "/Game/.../WBP_HealthHUD",
  "kind": "WidgetBlueprint",                  // required on create
  "parent_class": "/Script/UMG.UserWidget",   // optional, defaults to UUserWidget

  // The widget tree, keyed by name. Each entry has a UMG class + an
  // optional `parent` (another widget name in this same spec; the root
  // omits `parent` OR sets it to "None"). EXACTLY ONE root is required.
  // When "widgets" IS present, the tree is wholesale-replaced (wiped + rebuilt
  // from this block — there is no per-widget merge, so send the WHOLE tree).
  // ✅ OMITTING "widgets" PRESERVES the existing tree and applies only
  // variables/functions/graphs — a "functions-only" apply. This avoids
  // re-sending the entire tree on every apply and matches blueprint_apply,
  // whose variables/functions/graphs already merge per-key. (Same-WBP
  // function calls no longer need a two-phase apply: declare the function
  // under `functions:` and call it from a graph body in the SAME apply —
  // self calls resolve against the skeleton; see api-blueprint#callfunction.)
  "widgets": {
    "Root":  { "class": "/Script/UMG.CanvasPanel" },
    "Bar":   { "class": "/Script/UMG.ProgressBar", "parent": "Root",
               "properties": { "Percent": "1.0" } },
    "Label": { "class": "/Script/UMG.TextBlock",   "parent": "Root",
               "properties": { "Text": "Health" } }
  },

  // Optional: same shapes as blueprint_apply. Lets a WBP expose callable
  // UFUNCTIONs that external BPs can target (e.g. SetHealth(float) for a
  // HUD where another actor pushes updates). UWidgetBlueprint IS-A
  // UBlueprint, so these route through the same shared applier.
  "variables": { "HealthBarPercent": { "type": "float", "default": "1.0" } },
  "functions": { "SetHealth":        { "params": [ { "name": "NewValue", "type": "float" } ] } },
  "graphs":    {
    "SetHealth": {
      "nodes": {
        "entry": { "type": "FunctionEntry" },
        "setv":  { "type": "VariableSet", "variable": "HealthBarPercent" }
      },
      "edges": [
        [ "entry.then",     "setv.execute" ],
        [ "entry.NewValue", "setv.HealthBarPercent" ]
      ]
    }
  },

  "compile": true,
  "save":    true
}
```

## What the server does

1. Loads or creates the WBP. `kind: "WidgetBlueprint"` required on create. `parent_class` defaults to `UUserWidget`.
2. **Only when `widgets` is present:** wipes the WidgetTree (`RootWidget = nullptr`) and rebuilds it from the block (wholesale-replace, no per-widget merge). If `widgets` is **omitted/empty**, the tree is left intact and only variables/functions/graphs are applied (functions-only apply).
3. Topologically sorts the `widgets` map by `parent` so roots are placed first, then children. Cyclic parent graph → `BAD_REFERENCE`.
4. For each widget: `AddWidgetToTree(class, name, parent)`. The first widget without a `parent` (or with `parent: "None"`) becomes the WidgetTree's RootWidget.
5. Per-widget `properties` are applied via `SetWidgetDefaultProperty` (UE's `ImportText`-form). Strings, numbers, bools, and nested objects are all accepted. Property names are **path-aware** — `"Slot.Padding"`, `"Brush.ResourceObject"` drill into nested structs/objects.
6. **Slot layout is pure data — use `slot`, not a Construct graph.** Each widget spec accepts a `slot` object applied to its panel slot:

```jsonc
"Score": { "class": "/Script/UMG.TextBlock", "parent": "RootCanvas",
           "slot": { "anchors":   "(Minimum=(X=0,Y=0),Maximum=(X=0,Y=0))",   // top-left
                     "offsets":   "(Left=40,Top=24,Right=300,Bottom=50)",    // pos = Left/Top; size = Right/Bottom for point anchors
                     "alignment": "(X=0,Y=0)",
                     "auto_size": true, "z_order": 5 } }
```

Friendly keys (`anchors`/`offsets`/`alignment`/`auto_size`/`z_order`) map to `CanvasPanelSlot.LayoutData`; any other key passes through verbatim as a property on the slot object (e.g. `"Padding"` on box/border slots), so every panel type's slot is reachable. A key the parent's slot type doesn't have fails loudly with `VERIFY_FAILED`. (`FAnchors` literals: `(Minimum=(X=..,Y=..),Maximum=(X=..,Y=..))` — min=max is a point anchor, min≠max stretches.)
6. Compile + save if requested.

## Round-trip

`widget_get(path, expand)` returns the spec shape `apply` accepts — symmetric I/O, same as Blueprint:

- **Widget tree WITH properties**: each widget dumps `class`, `parent`, `is_variable`, and a `properties` object holding every value that differs from the widget class defaults (diff-vs-CDO; `Slot`/delegates/transients excluded). You can verify your own property writes through the API.
- **BP side at blueprint_get fidelity**: `variables`, `dispatchers`, `functions`, `graphs` (full node/edge/comment_groups bodies — a WBP is a UBlueprint, so it reuses the same dumper, including owner resolution), plus `timers` / `subscriptions` / `input_bindings`.
- `expand` behaves exactly like `blueprint_get`'s flag.

`get → mutate → apply` round-trips the whole WidgetBlueprint: tree, properties, and graphs.

## Using a WBP from a gameplay BP (CreateWidget + AddToViewport)

To show a WBP, the owning gameplay BP needs to create it once and store the
reference so later updates can call `SetHealth` / etc. on the same instance.

```jsonc
// In BP_Player (the gameplay BP that owns the HUD):
"variables": {
  // The variable type that holds a WBP instance: `object` + `sub_class` set to
  // the WBP's generated class (the `_C` suffix is required for BP classes).
  "HealthHUD": {
    "type": "object",
    "sub_class": "/Game/BrawlerDemo/WBP_HealthHUD.WBP_HealthHUD_C"
  }
},
"graphs": {
  "EventGraph": {
    "nodes": {
      "begin":  { "type": "Event", "event_name": "ReceiveBeginPlay",
                  "owner_class": "/Script/Engine.Actor" },
      "make":   { "type": "CreateWidget",
                  "widget_class": "/Game/BrawlerDemo/WBP_HealthHUD.WBP_HealthHUD_C" },
      "store":  { "type": "VariableSet", "variable": "HealthHUD" },
      "show":   { "type": "CallFunction",
                  "owner": "/Script/UMG.UserWidget",
                  "function": "AddToViewport",
                  "defaults": { "ZOrder": "0" } }
    },
    "edges": [
      [ "begin.then",    "make.execute"  ],
      [ "make.then",     "store.execute" ],
      [ "make.Return Value", "store.HealthHUD" ],
      [ "store.then",    "show.execute"  ],
      [ "store.HealthHUD", "show.self"   ]
    ]
  }
}
```

To later push an update (e.g. when health changes), call the WBP's `SetHealth`
function — `owner` is the same `_C` class path used in the variable's `sub_class`:

```jsonc
{ "type": "CallFunction",
  "owner":    "/Game/BrawlerDemo/WBP_HealthHUD.WBP_HealthHUD_C",
  "function": "SetHealth",
  "defaults": { "NewValue": "0.5" } }
// + a VariableGet "HealthHUD" wired into this node's `self` pin.
```

The forgotten step is almost always **AddToViewport**. CreateWidget alone instantiates the object but doesn't show it — agents who skip this see no HUD and waste a debug cycle.

**Pass-through gotcha (generalised)**: in the example above, `store.HealthHUD → show.self` works because K2_VariableSet's pass-through output carries the variable's declared sub-class. But the K2 schema occasionally rejects connections from `VariableSet.X` to *type-strict* consumer pins — confirmed cases: `AddDelegate.self`, `AddToViewport.self`, and **`CallDelegate.<param>`** (broadcasting a dispatcher with the just-set value). The schema's CanCreateConnection downcast/type check fires before the consumer's pin type fully resolves, leaving wildcard meta on one side. **Workaround in all cases**: insert a fresh `VariableGet` for the second consumer instead of chaining off VariableSet's pass-through — `VariableGet`'s pin is fully typed at allocate time and avoids the race.

## Common widget classes

| Class path | Use for |
|---|---|
| `/Script/UMG.CanvasPanel` | Free-layout container (anchored absolute positions). Most common root. |
| `/Script/UMG.VerticalBox` / `HorizontalBox` | Stack children in one direction. |
| `/Script/UMG.Overlay` | Layer children on top of each other (z-order). |
| `/Script/UMG.SizeBox` | Force a fixed-size area for one child. |
| `/Script/UMG.TextBlock` | Static text. Set `Text` property. |
| `/Script/UMG.ProgressBar` | Filled bar. Set `Percent` (0..1) + `FillColorAndOpacity`. |
| `/Script/UMG.Image` | Static image. Set `Brush.ResourceObject` to a Texture / Material. |
| `/Script/UMG.Button` | Clickable button. Add a child for the label. |
| `/Script/UMG.Border` | Background + padding container. Set `Background.TintColor`. |

## Driving a widget from the WBP's own graphs (`is_variable`)

To call a method on a child widget from the WBP's own graph (e.g. `SetHealth → Bar.SetPercent`), the child widget must be promoted to a BP-visible member. Set `is_variable: true` in the spec — the applier flips `UWidget::bIsVariable` so the compile generates the matching UPROPERTY:

```jsonc
"widgets": {
  "Root": { "class": "/Script/UMG.CanvasPanel" },
  "Bar":  { "class": "/Script/UMG.ProgressBar", "parent": "Root", "is_variable": true,
            "properties": { "Percent": "1.0" } }
}
```

Then a graph on this WBP can `VariableGet "Bar"` and call `SetPercent` on the result. The MCP validator inspects the live widget tree (not just `NewVariables`) so pre-compile graph apply doesn't fail with "variable not declared on BP".

**Don't try to use `UUserWidget::GetWidgetFromName`** — that engine helper is plain C++, not a UFUNCTION, so K2Node_CallFunction can't resolve it (you'd see `available pins: []` and a compile error "Could not find a function named"). The `is_variable: true` + `VariableGet` pattern is the only first-class way to address a child widget from BP.

## First-pass limitations

This resource authors the widget *tree* + per-widget property defaults + variables/functions/graphs on the WBP class. It does NOT yet author:

- **Event-graph subscriptions on UMG widgets** — i.e. authoring `OnClicked` for a `Button` is partial; the EventGraph for the WBP itself is reachable via `graphs.EventGraph`, but binding a per-widget delegate from there to a function still needs hand-wired `subscriptions` shorthand and the dispatcher's class lookup. The dialog-tree benchmark will harden this.
- **Property bindings** — `Text` bound to a member variable, `Percent` bound to a function. Without this, dynamic widgets need a `SetX(...)` function the owning BP calls each update (see the SetHealth example above).
- **Slot-specific fields** — `CanvasPanelSlot.Anchors` / `Offset`, `OverlaySlot.HorizontalAlignment`, etc. The widget exists in the parent's children list with default slot data.

## Constraints

- A `class` path that doesn't load → `BAD_REFERENCE`.
- A `class` that isn't a `UWidget` subclass → `BAD_TYPE`.
- A `parent` that names a widget not in this spec → `BAD_REFERENCE`.
- Zero roots, or more than one root, → `MISSING_FIELD` / `BAD_TYPE`.
- Cyclic parent graph → `BAD_REFERENCE`.
- A property `SetWidgetDefaultProperty` refuses (typo'd name, wrong type form) → `VERIFY_FAILED`.
