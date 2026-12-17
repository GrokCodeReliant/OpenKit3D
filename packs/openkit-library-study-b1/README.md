# Library and Study pieces
Nine original low-poly pieces for a scholar's library room: two 4 m modules (a bookcase wall and a herringbone wood floor) and seven props (a freestanding bookcase, a writing desk, a reading lectern, a scroll cabinet, an armchair, an orrery stand and a rolling ladder). The palette is warm walnut timber, parchment, and burgundy leather or brass.

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `lib_bookcase_wall_4m` | 2772 | 4.00 × 3.20 × 0.43 | 1 cell edge (4 m run) | Library wall module, 4.00 m wide and 3.20 m high: plinth, walnut wainscot (0.12 to 0.84 m) with four stiles at the bay centres and five raised panels holding burgundy leather insets, a chair rail, five pilasters (two half pilasters at the module edges and three full ones) on base blocks and under capitals, four recessed shelf bays 0.80 m wide that hold 177 books of varied thickness, height, depth and colour (upright rows, leaning books and flat stacks), and a cornice with a frieze carrying four leather diamonds, a cove crown and a cap. Bays alternate between four and three shelf levels, so shelf boards meet each pilaster at different heights. |
| `lib_wood_floor_4m` | 1644 | 4.00 × 0.20 × 4.00 | 1 cell | Herringbone parquet tile, 4.00 × 4.00 m and 0.20 m thick, walking surface at height 0: 136 boards of 0.25 × 0.50 m in three wood tones laid in an axis-aligned herringbone over a dark base slab, with 8 mm grooves. Boards at the tile edges run on as flush halves into the neighbouring tile, so the pattern continues at a 4 m pitch. The periodic layout meets as 256 T points per tile. |
| `lib_tall_bookcase` | 1892 | 1.80 × 2.25 × 0.50 | prop | Freestanding double-bay bookcase, 1.80 m wide and 2.25 m high: plinth, two sides and a middle divider, back panel, a left bay with five shelf levels and a right bay with four at different heights, a cornice with two leather plaques and a cove crown. Contents: 98 books (upright rows, leaning books, flat stacks), a hexagonal pile of 22 rolled scrolls in the lowest right shelf and three scrolls lying on the top left shelf. |
| `lib_study_desk` | 708 | 1.60 × 0.97 × 0.80 | prop | Carved scholar's writing desk, 1.60 × 0.80 m: bevelled walnut top at 0.79 m with a burgundy leather writing inlay, two pedestals (plinth foot, three drawers each with a raised inner panel and a turned knob, a carved side panel, corner brackets under the top), an apron drawer and a modesty panel. On top: an open hardcover book turned 12°, a stack of three tomes, an inkwell with a quill and a rolled sheet (highest point 0.97 m). |
| `lib_reading_lectern` | 428 | 0.63 × 1.34 × 0.63 | prop | Reading lectern, 1.34 m high: stepped octagonal foot (0.63 m flat to flat), turned column with a burgundy collar, a cradle block with one angled back strut, and a reading board tilted 28° with a lip along its low edge, carrying an open folio with a ribbon marker. |
| `lib_scroll_cabinet` | 1460 | 1.36 × 1.47 × 0.59 | prop | Tiered map-and-scroll cubby chest, 1.36 × 0.59 m and 1.47 m high: plinth, a lower tier of two rows (three cubbies, then two) under a step slab, a narrower upper tier of two rows set back, and a top slab. Divider positions alternate from row to row. Contents: 54 rolled parchment cylinders (hexagonal piles and upright bundles, some in burgundy) and 8 flat map sheets. |
| `lib_armchair` | 516 | 0.70 × 1.20 × 0.73 | prop | High-back library armchair, 0.70 × 0.73 m and 1.20 m high: square front legs that rise to the armrests, rear posts that rise to a shaped crest rail, seat frame, burgundy bevelled seat cushion, two back rails with a burgundy back cushion, one low side stretcher per side, curved armrests (a nine-point curve in side view) with rolled front ends, and six brass studs on the front rail. |
| `lib_orrery_stand` | 828 | 0.84 × 1.88 × 0.74 | prop | Tripod orrery stand, 0.84 m foot to foot and 1.88 m high: three splayed legs on foot pads meeting at a hub, a turned column, a brass cup, a faceted 16 × 8 globe of 0.22 m radius tilted 23.5° and carrying six raised land plates, an axis rod, and one brass ring tilted 23.5° from the vertical. |
| `lib_rolling_ladder` | 240 | 0.56 × 2.60 × 0.78 | prop | Leaning library ladder, 0.56 m wide and 2.6 m high including the hooks: two flat-ended rails leaning 12°, eight flat steps 0.49 m wide resting between the rails, brass foot plates, and two brass top hooks (cap strap, stalk, arm and down-turn, 0.135 m gap). |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The wall module is exactly 4.00 m wide and 3.20 m high; the floor tile is exactly 4.00 × 4.00 m. Both tile edge to edge at a 4 m pitch with zero triangle intersections (a row of three walls; 3 × 3 floor tiles).
- Pivots: bottom centre of the bounding box on every piece except the floor tile, which uses floor_top (walking surface at height 0, centred; the tile extends 0.20 m below). Props and walls stand on the floor surface at height 0.
- Facing: the front of each piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: bookcase wall 4m: the shelf side; tall bookcase: the open shelf side; study desk: the drawer and knee-space side; reading lectern: the reading side of the board; scroll cabinet: the open cubby side; armchair: the seat opening side; orrery stand: the side of the single front leg; rolling ladder: the step side. The floor tile has a top face as its single working surface. The raw FBX copy is the GLB copy turned 180° about the vertical. These are the raw exported frames; the engine import frame is measured in the engine test.
- Flat-shaded, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Every part is its own closed shell; parts overlap where they join and are left unwelded. Materials are flat colours stored as material values in both formats (FBX path_mode STRIP).
- Joints: every timber joint is a T or L joint. The wall, the freestanding bookcase and the scroll cabinet stagger shelf and divider positions between neighbours; the floor herringbone has 256 T points per tile. All joints meet as T or L joints on a run of three wall modules and across the periodic floor field.
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Static meshes. Each piece is a single unrigged, unanimated object.

## Colour slots
The slot names are the same on every file; the colours are set per piece.

| Asset | `Primary` | `Secondary` | `Accent` |
|---|---|---|---|
| `lib_bookcase_wall_4m` | frame, wainscot, shelves, dark books | parchment books | leather insets, diamonds, burgundy books |
| `lib_wood_floor_4m` | most boards | honey boards | base slab, a few deep brown boards |
| `lib_tall_bookcase` | case, shelves, dark books | parchment books and scrolls | burgundy books, plaques, scrolls |
| `lib_study_desk` | desk body, one tome | pages, one tome, rolled sheet, quill | leather inlay, knobs, book covers, one tome |
| `lib_reading_lectern` | foot, column, board, lip | folio pages | folio cover, collar, marker |
| `lib_scroll_cabinet` | carcass, shelves, dividers | parchment scrolls and map sheets | burgundy scrolls and map sheets |
| `lib_armchair` | legs, rails, arms, crest | brass studs | seat and back cushions |
| `lib_orrery_stand` | legs, hub, column, land plates | globe | cup, ring, rod, post |
| `lib_rolling_ladder` | rails | steps | foot plates, hooks |

Texture files (optional): `tex/mat_walnut_dark_BaseColor.png`, `tex/mat_timber_warm_BaseColor.png`, `tex/mat_oak_board_mid_BaseColor.png`, `tex/mat_honey_oak_BaseColor.png`, `tex/mat_parchment_warm_BaseColor.png`, `tex/mat_burgundy_leather_BaseColor.png`, `tex/mat_brass_brushed_BaseColor.png`, `tex/mat_base_deep_brown_BaseColor.png` (512 × 512, tileable, soft mottled noise). Each matches the base colour of the slot it is named for.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Engine-specific import settings are set during the engine test.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable: the floor tile is one solid 4 × 4 m box with its top at the walking surface, so the 8 mm grooves are covered.
- The wall uses one solid box over the body up to 2.80 m (the book bays are filled) and one box over the cornice above it. The freestanding bookcase uses one body box and one cornice box. The scroll cabinet uses one box per element (plinth, two tiers, step slab, top slab); cubbies and scrolls are filled.
- The desk uses a box for the top slab, one box per pedestal, one for the apron drawer and modesty panel, and two convex hulls over the book and the tomes with the inkwell; the knee space stays open. The lectern uses a solid foot shape, a hull over the column and cradle, and a hull over the angled board with the folio.
- The armchair uses one box for the legs, frame and seat, one box for the high back and one convex hull per armrest. The orrery uses one convex hull per leg, one for the column and cup, and one for the globe and ring. The ladder uses one convex hull per rail and one per hook; the steps rely on the rail hulls and the climbing rules of your game.

## Camera occlusion fade
`lib_bookcase_wall_4m` (3.20 m) and `lib_tall_bookcase` (2.25 m) are single opaque meshes with three slots and one collider set each, so a camera fade can drive one renderer per piece. `MANIFEST.json` tags both with `occlusion_fade`. The layout preview hides the near wall the way a fade would. Fade shaders are tested during the engine test.

## Engine status
3D ENGINE HOLD. Engine import testing is pending. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, clean non-degenerate triangles, distinct same-facing surfaces), a floating-part check, raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with zero intersections, FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: eight optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one library room layout (near wall hidden; near wall shown with review props that are part of the preview only: a ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: visual character and limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
