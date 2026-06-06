# Material resource — declarative API

Spec schema for `material_apply` / `material_get`. Principles (one verb, merge/replace, atomic, idempotent, path-scoped errors) live in [`SKILL.md`](./SKILL.md). Read SKILL.md first.

> **Fetch by section.** `get_authoring_doc("api-material#toc")` lists every section's anchor; `get_authoring_doc("api-material#texturesample")` returns just that node type.

> **Path placeholders.** `/Game/.../X` and `/Engine/.../T_X` mean "fill in a real path." Every texture/parent path is `LoadObject`-checked → `BAD_REFERENCE` if it doesn't resolve.

## The two kinds

`material_apply` authors **two different UE asset types**, chosen by the `kind` field:

- **`kind:"Material"`** — a `UMaterial` with an authored **expression-node graph** (the master material).
- **`kind:"MaterialInstance"`** — a `UMaterialInstanceConstant` that **overrides parameters** on a parent material. Cheap, no recompile, and the right tool for per-variant tweaks (tint, roughness, swap a texture).

`kind` is **inferred when omitted**: a spec with `parent` is a MaterialInstance; otherwise a Material.

**Rule of thumb:** author one master `Material` with `ScalarParameter` / `VectorParameter` / `TextureParameter` / `StaticSwitchParameter` nodes, then make many cheap `MaterialInstance`s off it. Don't author a fresh graph per variant.

## kind:"Material" — expression graph

```jsonc
material_apply({
  "kind": "Material",
  "path": "/Game/Mat/M_Rock",
  "domain": "Surface",            // optional — Surface (default) | PostProcess | UI | Decal | LightFunction | Volume
  "shading_model": "DefaultLit",  // optional — DefaultLit (default) | Unlit | Subsurface | ClearCoat | ...
  "blend_mode": "Opaque",         // optional — Opaque (default) | Masked | Translucent | Additive | Modulate | AlphaComposite | AlphaHoldout
  "two_sided": false,             // optional
  "nodes": [
    { "id": "albedo", "type": "TextureSample",   "texture": "/Game/Tex/T_Rock_BC" },
    { "id": "tint",   "type": "VectorParameter", "parameter": "Tint", "default": "(R=1,G=1,B=1,A=1)" },
    { "id": "rough",  "type": "ScalarParameter", "parameter": "Roughness", "default": 0.6 },
    { "id": "mul",    "type": "Multiply" }
  ],
  "edges": [
    { "from": "albedo", "to": "mul", "to_input": "A" },
    { "from": "tint",   "to": "mul", "to_input": "B" },
    { "from": "mul",    "to": "BaseColor" },     // `to` is a material PROPERTY here
    { "from": "rough",  "to": "Roughness" }
  ],
  "compile": true,
  "save": false
})
```

### Nodes

`nodes` is an **array** (not keyed like Blueprint) — order is cosmetic only; wiring is by `id`. Each node:

- **`id`** (required) — your handle, referenced by edges. Not the in-engine node name.
- **`type`** (required) — a node type (see [#node-types](#node-types)). Case-insensitive; aliases accepted.
- type-specific property fields (texture, parameter, default, constant, …) — documented per node type below.

**No `position`.** Nodes are auto-laid-out. (`get` doesn't emit positions either.)

### Edges

`edges` is an array of `{ from, to, from_output?, to_input? }`:

- **`from`** — a node `id`. **`from_output`** — the source output pin name; default `""` = the node's default/first output (correct for almost every node — `Multiply`, `Constant3Vector`, `TextureSample`'s RGB, etc.).
- **`to`** — **either** a node `id` (expression→expression) **or** a material property name (expression→material output). The server checks the material-property list first; anything else is treated as a node id.
- **`to_input`** — the destination input pin name (e.g. `A`, `B`, `Alpha`, `Coordinates`). Required for multi-input nodes; ignored for material-property targets.

A connection that doesn't land (wrong pin name, etc.) is reported in `edges_failed[]` with the offending names — it does **not** abort the rest of the apply. Reference errors (a texture that won't load, an unknown node type) **do** abort up-front with nothing applied (`errors[]`).

### Material output properties

Valid `to` targets for wiring an expression into the material: `BaseColor`, `Metallic`, `Specular`, `Roughness`, `Anisotropy`, `EmissiveColor` (alias `Emissive`), `Opacity`, `OpacityMask`, `Normal`, `Tangent`, `WorldPositionOffset` (alias `WPO`), `SubsurfaceColor`, `AmbientOcclusion` (alias `AO`), `Refraction`, `PixelDepthOffset`. Case-insensitive.

`Opacity`/`OpacityMask` only do something when `blend_mode` is `Translucent`/`Additive` (Opacity) or `Masked` (OpacityMask) — set the blend mode too.

### Idempotency & wholesale-replace

Re-applying to an existing `Material` **wipes its expression graph** and rebuilds from the spec (`DeleteAllMaterialExpressions`), so `nodes`/`edges` are authoritative — the same as the Blueprint graph philosophy. Material-level props (`domain`, `blend_mode`, …) are only changed when present in the spec.

## kind:"MaterialInstance" — parameter overrides

```jsonc
material_apply({
  "kind": "MaterialInstance",
  "path": "/Game/Mat/MI_Rock_Red",
  "parent": "/Game/Mat/M_Rock",        // required on create; optional re-parent on update
  "scalars":  { "Roughness": 0.85 },
  "vectors":  { "Tint": "(R=1,G=0.2,B=0.2,A=1)" },
  "textures": { "BaseColor": "/Game/Tex/T_Rock_Red_BC" },
  "switches": { "UseDetail": true },
  "save": false
})
```

Each map is keyed by **parameter name as exposed on the parent**. A name the parent doesn't expose is reported in `params_failed[]` (the override is skipped, the rest still apply). To discover a parent's parameter names, call `material_get("/Game/Mat/M_Rock")` and read `parameters.{scalars,vectors,textures,switches}`.

- **`scalars`** — JSON numbers.
- **`vectors`** — color literals `"(R=..,G=..,B=..,A=..)"` (a missing `A` defaults to 1).
- **`textures`** — `/Game|/Engine/...` texture paths (`BAD_REFERENCE` if unresolvable).
- **`switches`** — JSON booleans (static-switch parameters).

Instance overrides **merge** — only the params you list change; everything else keeps inheriting from the parent. There's no recompile; the change is immediate.

## Node types

Creation resolves `type` to a `UMaterialExpression` subclass: first via the alias table below, then by trying the raw name and a `MaterialExpression`-prefixed form. So friendly aliases (`Lerp`, `Mul`, `Mask`) **and** raw class names (`Sine`, `Fresnel`, `MaterialExpressionTime`) both work — the vocabulary is far wider than the parametric nodes documented here. Nodes not listed below take no authored properties; you just wire them.

#### Constant

`MaterialExpressionConstant` — a single float. Props: `constant` (alias `value` / `r`). Output is a scalar.

#### Constant2Vector

`MaterialExpressionConstant2Vector` — a 2-float. Props: `r`/`x`, `g`/`y`.

#### Constant3Vector

`MaterialExpressionConstant3Vector` (alias `Color`) — an RGB constant. Props: `constant` (alias `value`) as a color literal `"(R=..,G=..,B=..)"`. The go-to for a literal color into `BaseColor`/`EmissiveColor`.

#### Constant4Vector

`MaterialExpressionConstant4Vector` — an RGBA constant. Props: `constant` as `"(R=..,G=..,B=..,A=..)"`.

#### ScalarParameter

`MaterialExpressionScalarParameter` — a named float **exposed to material instances**. Props: `parameter` (alias `name`) = the parameter name; `default` (alias `value`) = default float. Use these for anything an instance should tweak (roughness, intensity, speed).

#### VectorParameter

`MaterialExpressionVectorParameter` — a named color exposed to instances. Props: `parameter`/`name`; `default` (alias `constant`) as a color literal.

#### TextureSample

`MaterialExpressionTextureSample` — sample a fixed texture. Props: `texture` (a `/Game|/Engine/...` path, `BAD_REFERENCE` if unresolvable); `sampler` = `"Normal"` for a normal map (otherwise defaults to `Color`). Outputs: default = RGB; named outputs `R`/`G`/`B`/`A` via `from_output`. Input `Coordinates` (wire a `TextureCoordinate`/`Panner` to tile/scroll).

#### TextureParameter

`MaterialExpressionTextureSampleParameter2D` (alias `TextureParam`) — a texture sample **exposed to instances** (instances can swap the texture). Props: `parameter`/`name` = parameter name; `texture` = default texture. Same pins/outputs as `TextureSample`.

#### TextureCoordinate

`MaterialExpressionTextureCoordinate` (aliases `TexCoord`, `UV`) — UV coordinates. Props: `coordinate_index`/`index` (int, default 0); `u_tiling`/`tiling` and `v_tiling` (floats). Wire its output into a `TextureSample.Coordinates`.

#### Panner

`MaterialExpressionPanner` — scrolling UVs over time (water, conveyor). Props: `speed_x`, `speed_y` (floats). Inputs `Coordinate` (optional base UVs) and `Time`; output → `TextureSample.Coordinates`.

#### ComponentMask

`MaterialExpressionComponentMask` (alias `Mask`) — pass through selected channels. Props: `r`, `g`, `b`, `a` (booleans — which channels survive). Input `Input`.

#### StaticSwitchParameter

`MaterialExpressionStaticSwitchParameter` (aliases `StaticSwitch`, `Switch`) — compile-time branch **exposed to instances** (cheap; no runtime cost). Props: `parameter`/`name`; `default` (bool). Inputs `A` (true) / `B` (false); output picks one. Flip it per-instance via `switches` in a MaterialInstance.

#### Math nodes (no props — just wire)

These resolve by name and take only input pins:
- **Multiply** (`Mul`), **Add**, **Subtract** (`Sub`), **Divide** (`Div`) — inputs `A`, `B`.
- **LinearInterpolate** (`Lerp`) — inputs `A`, `B`, `Alpha`.
- **Power** (`Pow`) — inputs `Base`, `Exp`.
- **OneMinus**, **Abs**, **Saturate**, **Sine**, **Cosine**, **Frac**, **Floor**, **Ceil**, **Normalize** — input `Input` (single).
- **Clamp** — inputs `Input`, `Min`, `Max`.
- **Fresnel** — edge falloff; inputs `ExponentIn`, `BaseReflectFractionIn`, `Normal` (all optional). Great into `EmissiveColor`/`Opacity` for rim glow.
- **AppendVector** (`Append`) — inputs `A`, `B` (e.g. combine a float2 + float into a float3).
- **DotProduct** (`Dot`), **CrossProduct** — inputs `A`, `B`.
- **Time** — no inputs; drives `Panner`/`Sine` for animation.
- **WorldPosition**, **VertexNormalWS**, **PixelNormalWS**, **CameraVectorWS** — geometry inputs, no props.

## `material_get`

Returns the shape `apply` accepts, *plus* read-only detail:

- **MaterialInstance** → `{ kind:"MaterialInstance", parent, scalars, vectors, textures, switches }` with the **effective** values (parent default unless overridden).
- **Material** → `{ kind:"Material", two_sided, parameters:{scalars,vectors,textures,switches}, nodes:[{id,type}] }`. **`parameters`** is the most useful field: it lists exactly what a MaterialInstance off this material can override.

⚠ **v1 limitation:** `material_get` on a Material lists nodes (id + type) but does **not** reconstruct `edges`. Material graphs are author-from-spec, not get-mutate-apply round-trip (unlike Blueprint). Keep the spec as your source of truth.

## Common error codes

Stable strings — branch on these (see SKILL.md for the shared set):

| Code | When |
|---|---|
| `MISSING_FIELD` | `path` absent, or `parent` absent when creating a MaterialInstance |
| `BAD_TYPE` | malformed spec, bad `path`, unknown `kind`, or an unknown node `type` (in `errors[]`) |
| `BAD_REFERENCE` | a `texture`/`parent` path didn't resolve |
| `CREATE_FAILED` | asset creation refused |
| `RESOURCE_NOT_FOUND` | `get` found no Material/MaterialInstance at the path |

Non-fatal, reported but apply still succeeds: **`edges_failed[]`** (a connection didn't land — check the pin names) and **`params_failed[]`** (an instance override named a parameter the parent doesn't expose).

## Worked example — master + instance

```jsonc
// 1) Master material with two exposed parameters.
material_apply({
  "kind":"Material", "path":"/Game/Mat/M_Painted",
  "nodes":[
    {"id":"base","type":"VectorParameter","parameter":"BaseColor","default":"(R=0.5,G=0.5,B=0.5,A=1)"},
    {"id":"rough","type":"ScalarParameter","parameter":"Roughness","default":0.5}
  ],
  "edges":[
    {"from":"base","to":"BaseColor"},
    {"from":"rough","to":"Roughness"}
  ],
  "compile":true, "save":true
})

// 2) Two cheap instances — no graph, no recompile.
material_apply({"kind":"MaterialInstance","path":"/Game/Mat/MI_Painted_Red",
  "parent":"/Game/Mat/M_Painted",
  "vectors":{"BaseColor":"(R=0.8,G=0.1,B=0.1,A=1)"}, "scalars":{"Roughness":0.3}, "save":true})

material_apply({"kind":"MaterialInstance","path":"/Game/Mat/MI_Painted_Blue",
  "parent":"/Game/Mat/M_Painted",
  "vectors":{"BaseColor":"(R=0.1,G=0.2,B=0.8,A=1)"}, "save":true})
```
