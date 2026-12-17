# Castle Courtyard and Battlement pieces
Nine original low-poly medieval fortress pieces for a castle courtyard: four modules (a crenelated battlement wall, a gatehouse with a raised portcullis, a rampart deck tile and a chamfered corner turret) and five props (a siege mantlet, a boulder rack, a shield and halberd rack, a banner stand and a guard brazier).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `castle_battlement_4m` | 1060 | 4.00 × 3.60 × 1.02 | 1 cell edge | Crenelated fortress wall: six courses of cut grey ashlar in running bond, paired quoin stones at both ends, a dark core behind the 16 mm joints and a through arrow slit at mid-height. The wall-walk top carries two coped merlons on the front half with a wide embrasure between them (half-width embrasures at each end complete the pattern in the next module). A crimson banner hangs from an iron rod on the front face and an iron torch bracket sits on the back face. |
| `castle_gatehouse_4m` | 1664 | 4.00 × 3.80 × 1.21 | 1 cell edge | Fortified gateway: two ashlar piers in staggered courses with offset end stones, a semicircular arch of nine wedge-shaped voussoirs with a wider keystone inside a rectangular outline, and a barrel-vaulted passage 1.60 m wide and 2.20 m high to the springing line. A raised iron portcullis hangs inside the arch: a header bar with seven vertical bars ending in points, tips at 2.05 m. Bronze studs on the front of the arch ring, a dark core behind the joints, and a flat roof with two coped merlons on each face. |
| `castle_rampart_walk_4m` | 436 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m rampart deck tile: 14 heavy 0.20 m thick ashlar blocks in five staggered rows, two of them dark slate, chamfered tile corners, set over a dark core that shows in the 16 mm joints. The end blocks span rows in offset pairs, so joints at the tile seams meet as T joints. The top surface is at height 0. |
| `castle_corner_turret_4m` | 3352 | 4.00 × 4.20 × 4.00 | 1 cell | Corner watch bastion with chamfered corners (octagonal plan, 4.00 × 4.00 m): a plinth ring, three courses of staggered ashlar that wrap the chamfers, a dark core, a corbelled top ring, a stone deck and twelve coped merlons (two on each straight face, one on each chamfer) with embrasures between them. A crimson banner hangs from an iron rod on the front face. |
| `castle_siege_mantlet` | 660 | 1.72 × 1.78 × 1.45 | prop | Heavy timber mobile shield: two upright stiles with six horizontal oak planks between them, two iron bands with bronze studs running between the stiles, leaning back about 14° on two rear struts that stand on iron shoes and are joined by a tie bar. |
| `castle_boulder_rack` | 1052 | 2.00 × 1.54 × 0.87 | prop | Low timber sledge for siege ammunition: two long runners joined by three tie timbers, four corner posts with iron straps, side and end rails, holding six carved grey stone boulders stacked 3-2-1. |
| `castle_shield_rack` | 1300 | 3.12 × 2.00 × 0.44 | prop | Freestanding armory rack: a sill beam, two posts, a backboard of six vertical planks over a dark backing panel and a top beam resting on the posts. It holds three plain heater shields (iron rim, crimson face) and three upright halberds (oak shaft, iron socket, spike and a one-sided blade) standing parallel on the sill. |
| `castle_banner_stand` | 428 | 1.62 × 3.13 × 1.12 | prop | Iron tripod with three weighted feet (two stacked discs each), a bronze hub collar and foot ring, a vertical pole with a bronze finial, an arm at the top and a tapered crimson pennant with a horizontal bronze trim band. |
| `castle_guard_brazier` | 706 | 1.38 × 1.08 × 1.03 | prop | Octagonal courtyard brazier: four stacked stone courses (base, two shaft courses, capital), an iron bowl with two iron hoops and two L-shaped side lugs, filled with a heap of dark charcoal and ember lumps. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The rampart deck tile and the corner turret are exactly 4.00 × 4.00 m; the battlement and the gatehouse are exactly 4.00 m wide; all four tile end to end at a 4 m pitch. Heights: battlement 3.60 m, gatehouse 3.80 m, turret 4.20 m, deck tile 0.20 m thick.
- Pivots: bottom centre on every piece except the rampart deck tile, which uses floor_top (walking surface at height 0, centred). Walls, the gatehouse, the turret and the props stand on the deck surface at height 0.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: battlement 4m: the banner face (the merlons stand on this half of the wall); gatehouse 4m: the face with the bronze studs on the arch ring; corner turret 4m: the face with the banner; siege mantlet: the banded timber face; shield rack: the face that carries the shields and halberds; banner stand: the side of the two forward legs (the pennant reads the same from both sides). The rampart deck tile, the boulder rack and the brazier have no one-sided front. These are the raw exported frames; no engine import frame has been measured yet.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one fortress family (ashlar grey stone, dark iron, heavy oak timber, crimson cloth, warm bronze, dark ember).
| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `castle_battlement_4m` | ashlar stones, merlons | dark core, rod, brackets, torch bracket | banner | ashlar, iron, crimson | ashlar grey / dark iron / crimson |
| `castle_gatehouse_4m` | ashlar stones, voussoirs, merlons | dark core, portcullis | studs | ashlar, iron, bronze | ashlar grey / dark iron / warm bronze |
| `castle_rampart_walk_4m` | ashlar blocks | two slate blocks, dark core | not used | ashlar, iron | ashlar grey / dark iron / (unused) |
| `castle_corner_turret_4m` | ring stones, deck, merlons | dark core, rod, brackets | banner | ashlar, iron, crimson | ashlar grey / dark iron / crimson |
| `castle_siege_mantlet` | oak stiles, planks, struts, tie bar | iron bands, shoes | studs | oak, iron, bronze | heavy oak / dark iron / warm bronze |
| `castle_boulder_rack` | boulders | oak timbers | iron straps | ashlar, oak, iron | ashlar grey / heavy oak / dark iron |
| `castle_shield_rack` | oak frame, planks, shafts | iron rims, sockets, heads, backing panel | shield faces | oak, iron, crimson | heavy oak / dark iron / crimson |
| `castle_banner_stand` | iron tripod, pole, arm | bronze hub, ring, finial, trim band | pennant | iron, bronze, crimson | dark iron / warm bronze / crimson |
| `castle_guard_brazier` | stone courses | iron bowl, hoops, lugs | charcoal and embers | ashlar, iron, ember | ashlar grey / dark iron / dark ember |

Texture files: `tex/mat_ashlar_grey_BaseColor.png`, `tex/mat_iron_dark_BaseColor.png`, `tex/mat_oak_heavy_BaseColor.png`, `tex/mat_crimson_cloth_BaseColor.png`, `tex/mat_bronze_warm_BaseColor.png`, `tex/mat_ember_charcoal_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the rampart deck tile is one solid 4 × 4 m box with its top at the walking surface; the recessed joints are covered by the collider top.
- The battlement uses one box for the wall body (the arrow slit is covered), one box per merlon, and one thin box each over the hanging banner and the torch bracket. The gaps between the merlons are open.
- The gatehouse uses one box per pier, a stepped set of boxes around the arch haunches, one box over the crown and one box per merlon. The passage is open: 1.60 m wide between the jambs and 2.20 m high to the springing line, with the portcullis bar tips hanging at 2.05 m.
- The turret uses three convex hulls (plinth, shaft, corbelled top) and one hull per merlon.
- The mantlet uses a hull over the panel, a thin hull over each iron band with its studs, and hulls over the struts and shoes. The boulder rack uses a box for the sledge, boxes for the posts and rails and one convex hull over the six boulders. The shield rack uses boxes for the sill, posts, backboard and top beam, one box over the shields and one over the halberds. The banner stand uses a hull per foot, a box over the pole and arm and a thin hull over the pennant. The brazier uses convex shells for the base, the shaft with its capital and the filled bowl, and a thin box over the lugs.

## Camera occlusion fade
The battlement, the gatehouse and the corner turret are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer, no geometry above 3.60 m (battlement), 3.80 m (gatehouse) or 4.20 m (turret), and one collider set, so a camera fade can drive one renderer per module. The layout preview hides the near wall row and the two near turrets the way a fade would. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. The Unity engine test has not run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, no degenerate or coplanar same-facing overlaps), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with zero intersections, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: six optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one castle courtyard layout (near wall row and near turrets hidden; everything shown with review-only props: a plain earth block under the deck, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
