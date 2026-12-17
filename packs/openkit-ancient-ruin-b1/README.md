# Ancient Ruin and Temple Exterior pieces
Nine original low-poly weathered stone pieces for an outdoor ruin or temple courtyard: four 4 m modules (a flagstone terrace tile, a broken ashlar wall, a ruined arch gate and a temple stair) and five props (a broken fluted column, a fallen column drum, a brazier pedestal, a banded monolith and a fallen lintel).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `ruin_flagstone_4m` | 1268 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m terrace tile: 21 chipped limestone and dark basalt slabs in staggered rows with slightly slanted joints, set over a moss bed that shows in recessed seams about 36 mm wide, on a basalt sub-base. The end slabs span two rows in offset pairs, so joints at the tile seams meet as T joints. Slab tops sit at height 0 or up to 18 mm lower; the tile extends 0.20 m below. |
| `ruin_wall_broken_4m` | 1974 | 4.00 × 2.80 × 0.75 | 1 cell edge | Broken ashlar wall: a basalt footing in three blocks, five courses of chipped limestone ashlar in running bond with offset quoin stones at both ends, a dark mortar core behind the joints, and a broken top that stands full height (2.80 m) on the left, dips to the third course in the middle and stands four courses high on the right. Broken stone tops, moss tufts on the footing ledge and the low tops, and moss patches low on the front. |
| `ruin_arch_gate_4m` | 3342 | 4.00 × 3.60 × 0.96 | 1 cell edge | Ruined arch gate: two stepped piers (basalt plinths, three limestone courses, projecting impost blocks), a semicircular arch of nine chipped voussoirs with a proud keystone, spandrel stones, a dark core behind the joints, and a two-band cornice broken away on the right. Opening 2.00 m between the plinths, springing at 1.97 m, soffit crown at 2.97 m. |
| `ruin_stone_steps_4m` | 1676 | 4.00 × 1.00 × 2.00 | 1 cell edge | Temple stair: five chipped limestone steps (0.20 m risers, 0.40 m treads) laid in staggered blocks between two cheek walls with sloped basalt coping. Walkable width 3.30 m between the cheek walls; the top step is level with the coping at 1.00 m. Moss in the tread corners and on two risers. |
| `ruin_column_broken` | 1250 | 1.30 × 3.10 × 1.30 | prop | Fluted column on a stepped square plinth (basalt bottom step, two limestone steps, a round base moulding): sixteen flutes, a slight taper, three drums with chamfered joints, and the top drum broken off in a jagged fracture that peaks at 3.10 m. Moss along the front step ledges. |
| `ruin_column_drum` | 560 | 1.91 × 0.72 × 1.17 | prop | Fallen fluted column drum lying on its side, one end chamfered and the other broken in a jagged fracture, with six small limestone and basalt rubble chips around it, moss on its upper front flank and a moss patch on the ground in front. |
| `ruin_brazier_pedestal` | 1100 | 1.03 × 1.36 × 1.03 | prop | Tiered octagonal brazier pedestal: a basalt base, two chipped limestone tiers, an octagonal shaft with a basalt band, a stepped capital, and a shallow aged-bronze fire bowl on a bronze collar with four rim lugs, holding a cold ash mound. |
| `ruin_monolith_obelisk` | 872 | 1.24 × 3.86 × 1.24 | prop | Tapered four-sided standing monolith with chamfered corners on a three-step base (basalt bottom step), carved with four recessed horizontal bands lined with dark basalt, and topped by a low pointed cap at 3.86 m. Moss on the front base steps and a patch low on the front face. |
| `ruin_fallen_lintel` | 608 | 3.15 × 1.09 × 1.13 | prop | Heavy carved limestone lintel with two raised fascia bands and a broken end, lying tilted about 10.5° and turned 12° over a tall basalt block and a low limestone block. Moss on the lintel top and on both blocks, three loose chips and a ground moss patch. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The flagstone tile is exactly 4.00 × 4.00 m; the wall, the arch gate and the stair are exactly 4.00 m wide, and all four tile end to end at a 4 m pitch. The stair is 2.00 m deep and 1.00 m high.
- Pivots: bottom centre on every piece except the flagstone tile, which uses floor_top (walking surface at height 0, centred). Walls, the arch, the stair and the props stand on the tile surface at height 0. The wall is 2.80 m tall and the arch gate 3.60 m.
- Facing: the front of each piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: wall broken 4m: the mossy face; arch gate 4m: the mossy face; stone steps 4m: the bottom step (you climb toward the back); column broken: the mossy side of the plinth; column drum: the mossy flank; monolith obelisk: the mossy side of the base; fallen lintel: the fascia side of the lintel. The flagstone tile and the brazier pedestal have no one-sided front. These are the raw exported frames; no engine import frame has been measured yet.
- Flat-shaded closed meshes, one mesh object per file. Each model uses exactly 3 material slots, `Primary`, `Secondary` and `Accent`. Materials are flat colours only: no embedded or linked images in either format (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Static meshes only. Nothing is rigged or animated.

## Colour slots
| Asset | `Primary` (weathered limestone) | `Secondary` (dark basalt) | `Accent` | Suggested `tex/` |
|---|---|---|---|---|
| `ruin_flagstone_4m` | most slabs | three slabs, sub-base | moss bed in the seams | limestone, basalt, moss |
| `ruin_wall_broken_4m` | ashlar stones | footing, mortar core | moss tufts and patches | limestone, basalt, moss |
| `ruin_arch_gate_4m` | pier stones, imposts, voussoirs, spandrels, cornice | plinths, core | moss tufts and patches | limestone, basalt, moss |
| `ruin_stone_steps_4m` | step blocks, cheek walls | coping | moss tufts and riser patches | limestone, basalt, moss |
| `ruin_column_broken` | upper plinth steps, base moulding, shaft drums | bottom step | moss on the step ledges | limestone, basalt, moss |
| `ruin_column_drum` | drum, three chips | three chips | moss on the drum and the ground | limestone, basalt, moss |
| `ruin_brazier_pedestal` | tiers, shaft, capital, ash mound | base, shaft band | bronze collar, bowl and lugs | limestone, basalt, bronze |
| `ruin_monolith_obelisk` | upper base steps, shaft, cap | bottom step, band linings | moss tufts and patch | limestone, basalt, moss |
| `ruin_fallen_lintel` | lintel, low block, two chips | tall block, one chip | moss on the lintel, blocks and ground | limestone, basalt, moss |

Texture files: `tex/mat_limestone_weathered_BaseColor.png`, `tex/mat_basalt_dark_BaseColor.png`, `tex/mat_moss_BaseColor.png`, `tex/mat_bronze_aged_BaseColor.png` (512 × 512, tileable, soft mottled noise). The `Accent` slot is moss on eight pieces and aged bronze on the brazier pedestal.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine have not been tested yet.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable pieces: the flagstone tile is one solid 4 × 4 m box with its top at the walking surface, so the seams and the slightly sunken slabs are covered. The stair is five solid stacked boxes, one per step (0.20 m risers), and one convex hull per cheek wall with its coping.
- The wall uses a box for the footing, a box for the three full courses and one box per surviving stone of the two broken upper courses, so the low gap in its broken top stays open.
- The arch gate uses one box per pier (plinth, shaft and impost), one convex hull over each arch haunch with its spandrel, one over the keystone and crown, and one over the broken cornice. The doorway is open: about 1.96 m wide between the impost blocks and 1.95 m high to the springing line, with no collider in it.
- The column uses two boxes and a hull, the drum three hulls (drum, and the chips at each end), the brazier two hulls (the bowl is filled), the monolith two boxes and a hull (the band recesses are filled), and the lintel one hull per block, one over the lintel and small hulls over the loose chips.

## Camera occlusion fade
The wall and the arch gate are single opaque meshes with three slots, no geometry above 2.80 m (wall) or 3.60 m (arch gate), and one collider set each, so a camera fade can drive one renderer per module. The layout preview hides the near wall row the way a fade would. No fade shader has been tested on them yet.

## Engine status
3D ENGINE HOLD. No game-engine import test has been run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, no inward parts, no degenerate or coplanar same-facing overlaps), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with zero intersections, FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: four optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one ruin courtyard layout (near wall row hidden; near wall row shown with review props that are not part of the pack: a plain earth block under the terrace, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
