# Dungeon Prison and Guardhouse pieces
Nine original low-poly pieces for a dungeon prison and its guardhouse: two modules (a heavy stone cell wall and a flagstone floor tile), a doorway frame with an iron gate, and six props (a bunk cot, a guard desk, a key rack cabinet, an iron brazier, a supply barrel rack and a wooden bench with a stool).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `prison_cell_wall_4m` | 1674 | 4.00 × 4.00 × 0.96 | 1 cell edge | Heavy ashlar dungeon wall module, 4.00 m wide and 4.00 m tall (0.96 m deep with its pilasters): a dark stone core faced with 32 dressed blocks on the front and 44 on the back in staggered courses, a round-arched barred window set in a shallow front recess with a dressed stone surround on both faces, nine vertical iron bars seated in the stone sill below and the stone arch above, two iron wall rings on iron plates, a half-width pilaster at each end (two neighbouring modules make one full pilaster) and a coping stone along the top. Every masonry joint meets as a T or an L. |
| `prison_flagstone_floor_4m` | 324 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m flagstone tile, 0.20 m thick with its top at height 0: 13 worn slabs in four staggered rows over a dark mortar bed, with a recessed drainage channel about 0.34 m wide and 9 to 10 cm deep along the front edge. Rows alternate between joints at the tile edge and slabs that run straight through the tile seam, so every joint on the layout of a 3 × 3 field of tiles meets as a T joint. Four slabs stand 8 mm lower for a worn look. |
| `prison_iron_gate_frame` | 816 | 1.92 × 2.79 × 0.50 | prop | Arched dressed-stone cell doorway frame, 1.92 m wide and 2.79 m tall: jambs in long-and-short work, a semicircular arch of nine wedge-shaped voussoirs with a raised keystone, and a recessed heavy iron gate with a bottom rail, an arched top rail, nine vertical bars and two thicker stiles seated in both rails, a brass lock plate with a keyhole slot and an iron pull ring on a mount. |
| `prison_bunk_cot` | 776 | 0.84 × 0.58 × 1.94 | prop | Rough-hewn timber cell cot, 0.84 m wide and 1.94 m long, on four sturdy legs: side and end rails, seven plank slats, four L-shaped iron corner straps wrapped round the legs and rails, and a rolled wool blanket at the head end. |
| `prison_guard_desk` | 568 | 1.60 × 1.18 × 0.84 | prop | Heavy oak warden desk, 1.60 m wide: a beveled top, a three-drawer pedestal with brass pulls, an end panel and a back panel, an open ledger with a dark cover, a banded iron lockbox with a brass hasp and padlock, and a brass inkwell with a lid. |
| `prison_key_rack_cabinet` | 920 | 0.94 × 2.06 × 0.45 | prop | Tall timber guardhouse cabinet, 2.06 m tall: plinth, side and back panels, a cornice with a brass nameplate, an open top shelf holding a hexagonal lantern, an open middle bay with five brass key-ring pegs and three hanging key tags, and a lower locked cupboard with two doors, iron strap hinges, brass knobs and a brass lock plate. |
| `prison_iron_brazier` | 580 | 0.98 × 0.96 × 0.82 | prop | Hexagonal forged-iron fire basket, 0.96 m tall, on three splayed feet at 120° steps with iron foot pads and two ring handles, filled with a charcoal bed topped with glowing coal embers and six ember lumps. |
| `prison_supply_barrel_rack` | 1432 | 1.44 × 0.74 × 1.03 | prop | A pair of iron-hooped oak water and ration barrels (12-sided, 0.54 m belly diameter, 0.90 m long) lying side by side with four hoops each and a brass tap at the front, resting on a notched timber cradle (two scalloped end bearers joined by a low tie rail), with a wooden ladle lying in the groove between the barrels. |
| `prison_wooden_bench` | 628 | 2.15 × 0.48 × 0.43 | prop | Heavy iron-bracketed oak guardhouse bench, 1.60 m long: a beveled seat, two slab legs, a stretcher, iron gusset brackets under the seat, an iron strap with two rivet caps over each leg and a row of six iron-capped nails along the front edge; a matching small three-legged prisoner stool with iron foot pads stands beside it. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The floor tile is exactly 4.00 × 4.00 m and the cell wall is exactly 4.00 m wide; both tile edge to edge at a 4 m pitch. Heights: cell wall 4.00 m, key rack cabinet 2.06 m, gate frame 2.79 m, floor tile 0.20 m thick.
- Pivots: bottom centre on every piece except the floor tile, which uses floor_top (walking surface at height 0, centred). Walls and props stand on the floor surface at height 0.
- Facing: the front of every piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: cell wall 4m: the recessed-window face with the two iron wall rings; flagstone floor 4m: the edge that carries the drainage channel; iron gate frame: the lock-plate side; bunk cot: the head end with the rolled blanket; guard desk: the drawer side; key rack cabinet: the door side; iron brazier: the side between the two front feet; supply barrel rack: the brass tap side; wooden bench: the row of nail caps. These are the raw exported frames; engine import frames are still to be measured.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one dungeon family (worn stone, dark core stone, forged iron, flagstone, hewn timber, heavy oak, brass, rust wool, ember orange).

| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `prison_cell_wall_4m` | ashlar blocks, window surrounds, pilasters | core wall, coping | window bars, wall rings and plates | worn stone, dark stone, forged iron | worn grey stone / dark core stone / forged iron |
| `prison_flagstone_floor_4m` | flagstone slabs | mortar bed, darker slabs | drainage channel floor | flagstone, dark stone | grey flagstone / dark mortar / damp teal |
| `prison_iron_gate_frame` | jambs, voussoirs, keystone | gate rails, bars, stiles, pull ring and mount, keyhole slot | lock plate | worn stone, forged iron, brass | dressed pale stone / forged iron / brass |
| `prison_bunk_cot` | legs, rails, slats | corner straps | rolled blanket | hewn timber, forged iron, rust wool | hewn timber / forged iron / rust-red wool |
| `prison_guard_desk` | top, pedestal, drawer fronts, panels, lockbox body | ledger cover, lockbox straps | drawer pulls, hasp, padlock, ledger pages, inkwell | heavy oak, forged iron, brass | heavy oak / forged iron / ochre brass |
| `prison_key_rack_cabinet` | plinth, panels, shelves, doors, cornice | strap hinges, lantern base, cap and ring, keyhole slot | pegs, key tags, knobs, lock plate, nameplate, lantern glass | hewn timber, forged iron, brass | hewn timber / forged iron / amber brass |
| `prison_iron_brazier` | basket, handles, legs | foot pads, charcoal bed | embers | forged iron, forged iron, ember glow | forged iron / charcoal / ember orange |
| `prison_supply_barrel_rack` | barrels, cradle, tie rail, ladle | hoops | taps | hewn timber, forged iron, brass | barrel oak / forged iron / brass |
| `prison_wooden_bench` | seat, legs, stretcher, stool | brackets, straps, stool foot pads | rivet caps, nail caps | heavy oak, forged iron, brass | heavy oak / forged iron / brass |

Texture files: `tex/mat_stone_worn_BaseColor.png`, `tex/mat_stone_core_BaseColor.png`, `tex/mat_iron_forged_BaseColor.png`, `tex/mat_flagstone_BaseColor.png`, `tex/mat_timber_hewn_BaseColor.png`, `tex/mat_oak_heavy_BaseColor.png`, `tex/mat_brass_BaseColor.png`, `tex/mat_wool_rust_BaseColor.png`, `tex/mat_ember_glow_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the floor tile is one solid 4 × 4 m box with its top at the walking surface; the slabs, mortar bed and drainage channel sit inside the box.
- The cell wall uses one box over the wall body with its ashlar facing, one box over each half-width pilaster and one box over the coping.
- The gate frame uses one box per jamb, five hulls over the arch (the keystone has its own) and one hull over the closed iron gate.
- The cot uses one box over the frame and slats, one box per leg and one hull over the rolled blanket. The desk uses one box over the top, one over the drawer pedestal, one over the end panel and one hull each over the ledger, the lockbox and the inkwell.
- The cabinet uses one box over the whole carcass and one box over the door knobs. The brazier uses one hull over the basket, handles and coal bed and one hull per foot.
- The barrel rack uses one hull per barrel with its hoops and tap and one box over the timber cradle. The bench uses one box over the seat and straps, one hull per end leg, one box over the row of nail caps and one hull over the stool.

## Camera occlusion fade
The cell wall and the gate frame are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer and one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall rows the way a fade would. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. The Unity engine test is still to run on these files. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, triangles with area, coplanar parts kept apart), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling, part support, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: nine optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one cell block layout (near wall rows hidden; everything shown with review-only props: a plain base block under the floor, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `CREDITS.md`: authorship and licence credit line.
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `LICENSE`: CC0 1.0 legal text. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
