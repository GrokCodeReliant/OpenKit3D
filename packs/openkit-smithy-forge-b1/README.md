# Blacksmith & Forge Workshop (openkit-smithy-forge-b1)

Nine original low-poly pieces for a medieval-fantasy smithy: a stone forge hearth with a hood and flue, a 4 m stone chimney wall segment, an anvil on an oak stump, a quench trough, a double-chamber bellows on a stand, a tool rack, a coal bin, a hand-crank grindstone, and a heavy workbench with a vise. Every piece comes as GLB and FBX, with shared procedural textures.

Engine status: **3D ENGINE HOLD**. These files have not been through the Open Kit engine test yet. Local checks on the exported files passed: geometry, GLB, FBX, UV, pivot, scale and file checks (see Checks below).

| Asset | Tris | Size m (w × h × d) | Kind | What it is |
|---|---:|---|---|---|
| `smithy_forge_hearth` | 3250 | 2.00 × 3.60 × 1.36 | architectural | Coursed stone forge hearth with a nine-stone arched firebox, a recessed ember bed behind a stone sill and iron fire-bar, a chamfered hearth table, and an iron tuyere pipe on the left (−X) side for a bellows. Above it, a chimney breast, two iron canopy posts, an iron hood lip, a tapered stone hood with two weathering bands, and a flue stack with an open iron collar. Body and hood are separate mesh nodes. |
| `smithy_chimney_wall` | 3412 | 4.00 × 4.08 × 0.86 | architectural | Kit wall segment, 4.0 m wide and 3.2 m high, 0.5 m thick at the core, with running-bond ashlar on the front face, a plinth course, coping stones, a projecting chimney breast that steps back at a sloped weathering into a flue relief, and a flue stack with a cap and an open iron collar above the wall top. Two timber header beams sit on stone corbels either side of the breast, each with two iron straps. |
| `smithy_anvil_stump` | 1460 | 0.82 × 0.83 × 0.68 | prop | Horn-and-heel anvil (iron body, steel face, step, tapered horn, a hardy-hole plug in the heel) on four feet and a foot plate, held to a flared oak stump by two iron straps that run down the stump to the upper hoop, with bolt heads. The stump has two iron hoops. |
| `smithy_quench_trough` | 1584 | 1.36 × 0.65 × 0.66 | prop | Plank-built timber quench trough on two sled feet, with rim caps, two iron bands with rivet heads, iron angle irons on the four corners, iron ring handles on both ends, and a water surface about 10 cm below the rim. |
| `smithy_bellows_stand` | 2072 | 1.91 × 1.19 × 0.74 | prop | Double-chamber forge bellows: three teardrop timber boards with leather chambers between them, iron nail heads round the back of the boards, a timber nose block with iron hinge plates, and a tapered iron nozzle angled down toward +X. It sits on two timber A-frames with ground sills and rails. A pivot post with fork cheeks carries a timber lever with an iron end ferrule and a drop rod to the top board. |
| `smithy_tool_rack` | 1720 | 1.21 × 1.64 × 0.50 | prop | Standing two-post timber rack on sled feet with braces: a top rail with four iron hooks, three pairs of closed tongs and a fuller hanging from it, a middle shelf with two hammers and a punch, and a lower shelf of iron bar stock. |
| `smithy_coal_bin` | 2194 | 1.34 × 0.95 × 0.81 | prop | Slatted timber coal bunker: four corner posts, a slatted back, a low slatted front, sloped slatted sides with a top rail, a board floor, iron corner brackets on the front posts, a coal heap of overlapping lumps, and a coal shovel leaning on the right (+X) side. |
| `smithy_grindstone` | 1560 | 1.06 × 1.24 × 0.78 | prop | Hand-crank sharpening wheel: a chamfered 0.74 m whetstone wheel on an iron axle with hub washers, carried on timber bearing blocks over an open timber water trough, on a splayed four-leg timber frame with stretchers and one brace per side. Iron crank with a timber grip on the front (+Z) side. |
| `smithy_workbench` | 1432 | 1.84 × 1.08 × 0.76 | prop | Heavy timber bench with a three-plank top, legs, aprons, low stretchers and a lower shelf. An iron bench vise is bolted at the front left, with its screw and a tommy bar at the screw end. A stack of six iron ingots and a hammer sit on the top, and three more ingots lie on the shelf. |

## Material slots
Each mesh uses at most three slots, named `Primary`, `Secondary` and `Accent` so they can be re-themed. The GLB files embed their textures; the FBX files reference the same images in `tex/`.

| Asset | Primary | Secondary | Accent |
|---|---|---|---|
| `smithy_forge_hearth` | stone | embers (emissive) | iron |
| `smithy_chimney_wall` | stone | timber | iron |
| `smithy_anvil_stump` | timber | iron | steel |
| `smithy_quench_trough` | timber | water | iron |
| `smithy_bellows_stand` | timber | leather | iron |
| `smithy_tool_rack` | timber | dark timber | iron |
| `smithy_coal_bin` | timber | coal | iron |
| `smithy_grindstone` | timber | whetstone | iron |
| `smithy_workbench` | timber | dark timber | iron |

Texture files (512 × 512, tileable, base colour): `tex/smithy_coal_BaseColor.png`, `tex/smithy_dark_timber_BaseColor.png`, `tex/smithy_ember_BaseColor.png`, `tex/smithy_iron_BaseColor.png`, `tex/smithy_leather_BaseColor.png`, `tex/smithy_steel_BaseColor.png`, `tex/smithy_stone_BaseColor.png`, `tex/smithy_timber_BaseColor.png`, `tex/smithy_water_BaseColor.png`, `tex/smithy_whetstone_BaseColor.png`. The ember texture is also used as the emissive map on the hearth's `Secondary` slot in the GLB.

## Conventions
- 1 unit = 1 metre, Y up. GLB uses glTF axes. The FBX files are binary FBX 7.4, Y-up, with UnitScaleFactor 100 (file unit = 1 m), and carry the same vertex positions as the GLB files.
- Pivot: bottom centre of each asset's bounds. X and Z are centred on the origin, and the lowest point sits at y = 0, so pieces stand on the floor.
- Facing, stated in the raw exported frame (the same in the GLB and the FBX files; +Z is the front):
  - `smithy_forge_hearth`: firebox arch and fire face +Z; tuyere on −X.
  - `smithy_chimney_wall`: masonry face, breast and beams face +Z; the −Z face is the plain core.
  - `smithy_anvil_stump`: horn toward −X, heel toward +X.
  - `smithy_quench_trough`: long sides face ±Z; ring handles on ±X.
  - `smithy_bellows_stand`: nozzle toward +X; lever end toward −X.
  - `smithy_tool_rack`: hooks, tools and shelf lips face +Z.
  - `smithy_coal_bin`: low front faces +Z; shovel on +X.
  - `smithy_grindstone`: wheel faces ±Z; crank on +Z.
  - `smithy_workbench`: vise at the front left (+Z, −X).
- Flat shaded, all triangles, one UV set (projected per part, about 1 UV unit per metre, so grain runs along each timber).
- The hearth is two mesh nodes in one file: `smithy_forge_hearth` (body, fire, table) and `smithy_forge_hearth_hood` (chimney breast, canopy posts, hood, flue). Both have no node transform.

## Colliders and camera fade
`colliders.json` lists simple solid collider shapes for every asset (boxes and cylinders, in metres, in the same frame as the meshes). The ember bed, the trough water and the coal heap are inside solid shapes. The wall segment has a solid box over its full 4.0 × 3.2 × 0.5 m slab plus the breast and flue.

For camera occlusion: every material is opaque, so a fade means swapping in a transparent or dithered material at runtime. The chimney wall is one closed mesh and is meant to fade as a whole. On the hearth, the hood node can be faded on its own while the fire stays visible.

## Import
- GLB: open `glb/<asset>.glb` directly; textures are inside the file.
- FBX: import `fbx/<asset>.fbx` at scale 1 with units in metres. Keep `tex/` next to `fbx/`; each FBX names its textures as `../tex/<file>.png`. Importers differ in how they handle FBX axes and units, so check facing and scale after import.

## Checks
Run on the exported files in this folder, outside any game engine: every GLB parsed directly (closed outward shells, no zero-area triangles, normals match winding, finite UVs, no visible coplanar overlaps, embedded textures), every FBX parsed directly and matched against its GLB (same triangle count, same vertex positions within 0.1 mm, Y-up metres, relative texture paths, at most three materials per model), tri caps (props up to 2,500, architectural pieces up to 3,500), floor contact at y = 0, centred pivots, collider shapes inside each asset's bounds, a scan of every file for path and name strings, and the file list and hashes below.

## Contents
- `glb/`: the nine models as GLB (textures embedded).
- `fbx/`: the same nine models as binary FBX.
- `tex/`: 10 base-colour textures used by the FBX files.
- `colliders.json`: collider shapes and fade notes per asset.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts and sizes, plus a true-scale line-up with a 1.8 m reference pole (the pole is only in the picture).
- `HONEST_LOOK.md`: what reads well and what is still rough. `CREDITS.md`: credits. `MANIFEST.json`: file list and per-asset measures. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
