# UE runtime behavior — Collision & overlap

General engine truths (any game). An overlap handler (`ReceiveActorBeginOverlap`, `OnComponentBeginOverlap`) compiling cleanly does NOT mean it will ever fire. Two things must be true at runtime.

## 1. Both bodies must want to OVERLAP each other (block beats overlap)
Collision is resolved per object-type as Ignore / Overlap / **Block**. If actor A's response to actor B's object type is **Block**, the engine produces a *blocking hit*, never an overlap — the overlap event silently never fires. For an overlap reaction (projectile→enemy, player→trigger), the relevant components on **both** actors must be set to Overlap that object type (e.g. profile `OverlapAllDynamic`), and collision must be enabled (`QueryOnly` or `QueryAndPhysics`).

## 2. Don't break the body that also does physics/standing
A Character capsule on the `Pawn` profile is what stands it on the floor (it Blocks `WorldStatic`). **Flipping that capsule to `OverlapAllDynamic` makes the Character fall through the world.** Instead, keep the capsule blocking the floor and add a **dedicated child collision component** (e.g. a Sphere) set to `OverlapAllDynamic` as the hit-detection volume. Bind the overlap on that child — or use Actor-level overlap, which fires when *any* owned component overlaps.

## 3. Gate the handler against the intended class (spawn-frame self-overlap)
An actor spawned co-located with its owner (a projectile at a muzzle, anything at the scene root) fires `ReceiveActorBeginOverlap` against that non-target on its **first frame** and can self-destruct before doing anything useful. Always `DynamicCast` the `OtherActor` to the class you care about and only react on a successful cast.

## Pin/property notes
- `BodyInstance.CollisionProfileName` is the dotted path for a Character capsule's profile (a bare-leaf `CollisionProfileName` doesn't resolve on the capsule); the capsule SCS subobject is `CapsuleComponent`.
- Overlap generation is on by default with an overlap-enabled profile — you rarely need to set `bGenerateOverlapEvents` explicitly (and it's refused as a component-default write on some bodies).
- A `SphereOverlapActors` / trace `ObjectTypes` of `Pawn` matches a Character capsule.

> A clean PIE log proves nothing about whether an overlap fired — verify behaviorally.
