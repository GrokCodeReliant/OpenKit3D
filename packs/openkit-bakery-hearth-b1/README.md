# Bakery and Hearth Kitchen pieces
Nine original low-poly pieces for a village bakery and hearth kitchen: two modules (a brick oven wall with a domed baking hearth and a terracotta and flagstone floor tile) and seven props (a baker's worktable, a bread cooling rack, a kneading trough, a flour sack and barrel cluster, a pot and ladle rack, a butcher block and a pantry cupboard).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `bake_hearth_wall_4m` | 2300 | 4.00 × 3.67 × 1.81 | 1 cell edge | Bakery oven wall, 4.00 m wide: a plaster wall body between a four-course brick wainscot and a two-course brick cornice (running bond, stones cut flush at the module seams), a stone rail and coping, and a domed baking hearth on a stone plinth. The oven is a brick half-dome with three stone belts, an arched brick mouth with a recessed glowing ember panel and ember lumps on the hearth, a recessed arched firewood niche below holding fifteen logs, and a tapered brick chimney hood on two stone posts that leads into a flue with a stone cap. |
| `bake_tile_floor_4m` | 732 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m bakery floor tile, 0.20 m thick: 36 terracotta and flagstone pieces in six staggered courses over a dark mortar bed that shows in the 16 mm joints. Stones that cross a tile seam are cut into flush halves, so every joint meets as a T joint, inside the tile and across the seams. The top surface is at height 0. |
| `bake_worktable` | 728 | 2.15 × 1.49 × 0.84 | prop | Heavy flour-dusted oak baker's prep table: a 1.60 × 0.84 m top on four legs with aprons, a lower shelf of six slats on two rails, flour drifts, a dough mound and a rolling pin with two handle ends on the top, and a wooden peel resting on the right edge with its blade on the floor. |
| `bake_bread_rack` | 1464 | 0.91 × 1.86 × 0.62 | prop | Tall freestanding wooden cooling rack: four posts on two feet, a top frame and four slatted tiers (six slats each). Tier 1 holds three round boules, tier 2 eight hearth rolls, tier 3 two braided loaves, and tier 4 two boules and a smaller round loaf. |
| `bake_kneading_trough` | 312 | 1.44 × 0.97 × 0.68 | prop | Deep trapezoid wooden dough trough: a bottom board and four inclined boards, an iron band around the middle, and a rising dough batch that domes above the rim. It stands on two A-frame trestles (two splayed legs, a low rung and a cap plate each) joined by a long stretcher. |
| `bake_flour_cluster` | 1344 | 2.03 × 0.81 × 0.81 | prop | Grouped larder supplies: two tied burlap flour sacks (one upright, one leaning on it), an open wooden flour barrel with three hoops, a flour fill and a scoop resting over the rim, a covered earthenware jar, and a small spill of flour on the floor. |
| `bake_pot_rack` | 1272 | 1.53 × 1.92 × 0.68 | prop | Freestanding oak frame (four posts, two feet, two top beams) with an overhead iron rail carrying three copper skillets and three iron ladles on hooks, and a lower oak shelf with a copper stockpot, iron lid and two side lugs. |
| `bake_butcher_block` | 376 | 0.69 × 1.10 × 0.99 | prop | Thick end-grain 12-sided timber chopping block with an iron hoop, on three tapered legs set 120° apart. A broad steel cleaver with a walnut handle is lodged in the top, three wood flecks lie on the top, and a walnut cutting board leans against the front of the block. |
| `bake_pantry_cupboard` | 2084 | 1.24 × 2.14 × 0.49 | prop | Tall rustic larder cupboard: a lower body with two recessed, framed doors and ceramic knobs, a counter, a cornice and two open upper shelves. The counter carries three stacked pies and two pitchers, the middle shelf seven spice jars, and the top shelf three pitchers and two stacked plates. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The floor tile is exactly 4.00 × 4.00 m and 0.20 m thick; the oven wall is exactly 4.00 m wide and 3.67 m high (the flue cap is the highest point). Both tile end to end at a 4 m pitch, and neighbouring copies touch along their shared faces.
- Pivots: bottom centre on every piece except the floor tile, which uses floor_top (walking surface at height 0, centred). The wall and the props stand on the tile surface at height 0.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: hearth wall 4m: the oven face (hearth, mouth and hood project toward the front); worktable: the long side nearest the rolling pin and peel; bread rack: the long side facing the front row of loaves; flour cluster: the side where the covered jar stands; pot rack: the side the skillet faces and ladle bowls turn toward; butcher block: the side with the leaning cutting board; pantry cupboard: the face with the recessed doors and open shelves. The floor tile and the kneading trough read the same from every side. These are the raw exported frames; engine import frames are measured in the engine test.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one warm bakery family (brick red, cream plaster, terracotta, flagstone grey, oak and walnut, dark iron, copper, golden crust, burlap, glowing ember).
| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `bake_hearth_wall_4m` | brick, firewood | plaster, stone, dome belts, hood posts | glowing embers | brick, plaster, ember | warm brick red / cream plaster and stone / glowing ember orange |
| `bake_tile_floor_4m` | terracotta pieces | flagstone pieces | mortar bed | terracotta, flagstone, iron | terracotta / flagstone grey / dark mortar brown |
| `bake_worktable` | oak table | flour and dough | walnut pin and peel | oak, plaster, crust | light oak / flour cream / walnut |
| `bake_bread_rack` | pine frame and slats | golden bread | dark-crust bread | oak, crust | pale pine / golden crust / dark crust |
| `bake_kneading_trough` | oak boards and trestles | dough | iron band | oak, plaster, iron | mid oak / dough cream / dark iron |
| `bake_flour_cluster` | burlap sacks, flour | barrel, hoops, scoop, sack ties | earthenware jar | burlap, oak, copper | burlap tan / barrel brown / earthenware red-brown |
| `bake_pot_rack` | oak frame and shelf | iron rail, hooks, ladles, lid | copper skillets and stockpot | oak, iron, copper | dark oak / dark iron / copper |
| `bake_butcher_block` | end-grain timber, legs | steel cleaver blade, iron hoop | walnut handle, board and flecks | oak, iron | end-grain timber / steel grey / walnut |
| `bake_pantry_cupboard` | larder wood | ceramic jars, pitchers, plates, knobs | pie crusts | oak, plaster, crust | larder brown / ceramic cream / golden pie crust |

Texture files: `tex/mat_brick_red_BaseColor.png`, `tex/mat_plaster_cream_BaseColor.png`, `tex/mat_ember_glow_BaseColor.png`, `tex/mat_terracotta_warm_BaseColor.png`, `tex/mat_flagstone_grey_BaseColor.png`, `tex/mat_oak_warm_BaseColor.png`, `tex/mat_iron_dark_BaseColor.png`, `tex/mat_copper_warm_BaseColor.png`, `tex/mat_crust_golden_BaseColor.png`, `tex/mat_burlap_tan_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are covered by the engine test.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the floor tile is one solid 4 × 4 m box with its top at the walking surface; the recessed joints are covered by the collider top.
- The oven wall uses boxes for the wall body, the coping and the wainscot, the plinth (its firewood niche is covered), the hearth slab, the surround, the hood posts, the flue and its cap, plus convex hulls over the dome and the hood.
- The worktable uses a box for the top, one box per leg, one box over the lower shelf and a hull over the leaning peel. The bread rack uses a box over the feet, one box per post, one per tier and one over the top frame. The kneading trough uses a box for the bottom board, a hull over the boards and dough, and boxes for the cap plates and trestles.
- The flour cluster uses one hull per sack, one over the barrel, one over the scoop handle and one over the jar. The pot rack uses boxes for feet, beams, posts and the lower shelf and one hull over the stockpot. The butcher block uses a hull over the block, one hull per leg, one over the cleaver and one over the board. The pantry cupboard uses boxes for the lower body, counter, side panels, cornice, back panel and shelves, and hulls over the pies and pitchers.

## Camera occlusion fade
The oven wall and the pantry cupboard are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer, with one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall modules and the pantry cupboard the way a fade would. A fade shader is part of the engine test.

## Engine status
3D ENGINE HOLD. The Unity engine test has not run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, clean non-overlapping faces), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: ten optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one bakery room layout (near wall modules and pantry cupboard hidden; everything shown with review-only props: a plain earth block under the floor, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
