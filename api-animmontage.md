# AnimMontage resource — declarative API

Spec for `animmontage_apply`. Principles match the rest of the API — see [`SKILL.md`](./SKILL.md).

## Spec shape

```jsonc
{
  "path": "/Game/.../AM_LightAttack",
  "kind": "AnimMontage",                   // required on create
  "skeleton": "/Game/.../SK.SK_Skeleton",  // required on create
  "slot":     "DefaultSlot",                // optional, default "DefaultSlot"

  // Ordered segments — appended to the named slot in declaration order.
  // Wholesale-replace: re-applying clears the slot first.
  "segments": [
    { "anim": "/Game/.../Anim_Fight01", "play_rate": 1.0 }
  ],

  // Notify track. Pass EXACTLY ONE of `time` (absolute seconds) or
  // `time_fraction` (0..1 of total assembled length). Wholesale-replace.
  // `notify_class` is optional but strongly recommended for EventGraph-driven
  // hit windows — see "Routing notifies to EventGraph" below.
  "notifies": [
    { "name": "HitWindow", "time_fraction": 0.5,
      "notify_class": "/Script/AnimGraphRuntime.AnimNotify_PlayMontageNotify" }
  ],

  // Optional sections + links.
  "sections":      [ { "name": "Intro", "time": 0.0 }, { "name": "Loop", "time": 0.5 } ],
  "section_links": [ { "from": "Intro", "to": "Loop" } ],

  "save": true
}
```

## What the server does

1. Loads or creates the montage on the named skeleton. `kind: "AnimMontage"` + `skeleton` required when creating.
2. Wipes the named slot's segments, the notify list, and the section list on every apply (idempotent — desired state, not delta).
3. Appends segments in declaration order. The server then recomputes total assembled length from the slot's segment chain.
4. Adds each notify at its resolved absolute time. `time_fraction: 0.5` resolves AFTER segments are appended, so a 50%-fraction notify lands at the middle of the assembled length.
5. Adds sections + links. If `sections` is omitted, the server seeds a single `Default` section at 0.0 so the montage stays playable.
6. Saves if `save: true`.

## Round-trip

`animmontage_get(path)` returns `{path, kind, skeleton, slot, segments, notifies, sections, total_length}`. Notifies are emitted with BOTH `time` and `time_fraction` so `get → mutate → apply` stays stable across either authoring style.

## Idempotency

Wholesale-replace within the asset. Re-applying the same spec is a no-op (final state identical). To change the notify time, edit the spec and re-apply; don't try to mutate a single notify in place.

## Routing notifies to EventGraph (PlayMontageCallbackProxy)

Without `notify_class`, a notify only fires `AnimNotify_<Name>` on the AnimBP — useless for an attack hit-window where the **gameplay BP** needs the signal. Set `notify_class: "/Script/AnimGraphRuntime.AnimNotify_PlayMontageNotify"` and listen in the gameplay BP via the `PlayMontage` proxy:

```jsonc
// In the attacking actor's EventGraph
{ "type": "CallFunction",
  "owner": "/Script/AnimGraphRuntime.PlayMontageCallbackProxy",
  "function": "CreateProxyObjectForPlayMontage",
  // Pin names (UE 5.7): Montage, InSkeletalMeshComponent (NOT "MeshComponent"),
  // PlayRate, StartingPosition, StartingSection. The InSkeletalMeshComponent
  // pin is required even though the proxy could in theory accept Pawn — pass
  // it the Character's Mesh component (VariableGet "Mesh" wired in).
  "defaults": { "MontageToPlay": "/Game/.../AM_LightAttack" } }
// All input pins (UE 5.7): InSkeletalMeshComponent, MontageToPlay, PlayRate,
// StartingPosition, StartingSection, bShouldStopAllMontages.
// then bind the proxy's OnNotifyBegin delegate via `subscriptions`:
//   { source_bp_class: "/Script/AnimGraphRuntime.PlayMontageCallbackProxy",
//     dispatcher: "OnNotifyBegin", handler: "OnHitWindow", bind: "Manual" }
```

The handler's `NotifyName` input parameter is the FName from your spec (e.g. `"HitWindow"`), letting one BP route many notifies. Without `notify_class`, `OnNotifyBegin` never fires and the agent falls back to brittle SetTimer wiring.

> ⚠ **`CreateProxyObjectForPlayMontage` is a plain `CallFunction`, NOT an auto-expanded async-task node.** In the UE editor, dragging this function into a graph produces a `K2Node_BaseAsyncTask` that auto-exposes `OnCompleted` / `OnNotifyBegin` / etc. as exec output pins. Our `CallFunction` placer does NOT do that expansion — you get a node with only the function's literal input/output pins (`InSkeletalMeshComponent`, `MontageToPlay`, ..., `ReturnValue`). Trying to wire `proxyCall.OnNotifyBegin → handler` fails with "pin 'OnNotifyBegin' not found on K2Node_CallFunction".
>
> The correct wiring is **`CallFunction` to spawn the proxy + separate `AddDelegate` to bind its delegates**:
>
> ```jsonc
> "nodes": {
>   "proxyCall": { "type": "CallFunction",
>                  "owner": "/Script/AnimGraphRuntime.PlayMontageCallbackProxy",
>                  "function": "CreateProxyObjectForPlayMontage",
>                  "defaults": { "MontageToPlay": "/Game/.../AM_LightAttack" } },
>   "getMesh":   { "type": "VariableGet", "variable": "Mesh" },
>   "ceHit":     { "type": "CustomEvent", "event_name": "OnHitWindow",
>                  "params": [ { "name": "NotifyName", "type": "name" } ] },
>   "bindHit":   { "type": "AddDelegate",
>                  "external_owner_class": "/Script/AnimGraphRuntime.PlayMontageCallbackProxy",
>                  "dispatcher": "OnNotifyBegin" }
> },
> "edges": [
>   [ "getMesh.Mesh",        "proxyCall.InSkeletalMeshComponent" ],
>   [ "prev.then",           "proxyCall.execute" ],
>   [ "proxyCall.ReturnValue","bindHit.self"     ],   // proxy → AddDelegate target
>   [ "proxyCall.then",      "bindHit.execute"  ],
>   [ "ceHit.OutputDelegate","bindHit.Delegate" ]
> ]
> ```
>
> The proxy's lifetime is the gameplay BP's responsibility — store `proxyCall.ReturnValue` in a member variable if you need to bind multiple delegates (`OnNotifyBegin`, `OnCompleted`, `OnInterrupted` are commonly fanned out). Each `AddDelegate` node binds ONE delegate name; one CustomEvent's `OutputDelegate` can fan out to multiple `AddDelegate.Delegate` consumers (see the brawler v8 fix in MEMORY for the reconcile-params requirement).

### Proxy delegate signatures — all five share one shape

All five `UPlayMontageCallbackProxy` BlueprintAssignable delegates are the **same** type — `DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnMontagePlayDelegate, FName, NotifyName)`:

| Delegate | Fires when |
|---|---|
| `OnNotifyBegin` | a `PlayMontageNotify` notify entered |
| `OnNotifyEnd` | a `PlayMontageNotify` notify ended (state-style notifies only) |
| `OnCompleted` | montage finished playing through to the end |
| `OnInterrupted` | another montage interrupted this one |
| `OnBlendOut` | the montage entered blend-out |

**Every handler `CustomEvent` you wire to any of these must declare `params: [{ name: "NotifyName", type: "name" }]`.** A no-params CustomEvent will fail compile with `Signature Error: The function/event '<X>' does not match the necessary signature` — even if you're only listening for "the montage ended" and don't care about the NotifyName value. The parameter is required by the signature; just leave it unwired downstream if you don't need it.

You can have one CustomEvent fan out via `OutputDelegate` to multiple `AddDelegate.Delegate` consumers (e.g. one `OnAttackEnded` event bound to both `OnCompleted` and `OnInterrupted` of the same proxy, or to two proxies for light + heavy attacks). All consumers must live in the SAME graph as the source CustomEvent.

## Why this exists (vs. authoring montages by hand or using `SetTimer`)

The brawler benchmark v1 fell back to `PlaySlotAnimationAsDynamicMontage` + `SetTimer(0.22s)` for hit windows because the API didn't expose Montage creation or notify-track authoring. That works but the timer is play-rate-blind (anim slowdown / speedup desyncs the hit window) and the wiring isn't inspectable in the Montage editor. Real Montage notifies are play-rate-aware via the engine and visible in the Montage editor's notify track.

## Constraints

- `play_rate <= 0` → `BAD_TYPE`.
- `time_fraction` outside `[0, 1]` → `BAD_TYPE`.
- Passing both `time` and `time_fraction` on a notify → `BAD_TYPE`.
- An `anim` that doesn't load → `BAD_REFERENCE` at validate time.
- Wrong skeleton (anim doesn't match the montage's skeleton) → segment append refused at apply time with `VERIFY_FAILED`.
