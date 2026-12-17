# Desert Oasis and Caravan Outpost pieces
Nine original low-poly pieces for a desert oasis courtyard and caravan outpost: two modules (an adobe wall and a sandstone flagstone floor tile) and seven props (a shade canopy, a water cistern, a spice cart, an amphora cluster, a caravan tent, an oil brazier and a date crate stack).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `desert_adobe_wall_4m` | 824 | 4.00 × 3.52 × 0.88 | 1 cell edge | Sun-baked adobe wall module, 4.00 m wide: a mudbrick body with a stepped parapet capped in sandstone coping, five round timber viga beam ends that pass through the wall (longer on the front face), a recessed round-headed niche with a dressed sandstone surround, and a row of fifteen dentil blocks under the parapet. A low sandstone plinth runs along the foot, and half-width sandstone pilasters stand at both ends, so two neighbouring modules form one full pilaster. |
| `desert_sandstone_floor_4m` | 1268 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m sandstone flagstone tile, 0.20 m thick with its walking surface at height 0: fourteen flagstones in four staggered courses over a sand-lime bed, mortar lanes 40 mm wide, and four octagonal turquoise rosettes in two point-symmetric pairs. Courses alternate between joints at the tile edge and slabs that run straight through the tile seam, so every joint on the layout of a 3 × 3 field of tiles meets as a T joint. |
| `desert_shade_canopy` | 648 | 4.10 × 3.04 × 3.44 | prop | Open caravan sun-shade: four corner timber posts on foot blocks, two eave beams and two end tie beams, a ridge beam carried on two short ridge posts, ten rafters, and two pitched linen cloth panels with six indigo stripes. A scalloped valence of fourteen indigo pennants hangs from the front eave and a plain indigo trim band closes the back eave. The frame between the posts is open from the ground up to 2.30 m. |
| `desert_water_cistern` | 776 | 2.40 × 1.02 × 2.45 | prop | Octagonal oasis well and basin: two stepped octagonal bases, an eight-sided basin wall with seven carved panels, a rim coping with eight dome studs, and a turquoise water disc recessed 0.14 m below the rim. A brass spout plate, pipe and downturned nozzle sit on the front facet. |
| `desert_spice_cart` | 1652 | 1.62 × 1.39 × 2.61 | prop | Wooden two-wheeled merchant handcart: twin wheels, each with a twelve-sided rim ring, a hub and six spokes in 60° steps; an axle with two bearing blocks; a plank bed with side rails, back planks and a low front board; two pull shafts with madder-red wrapped grips; five closed burlap sacks stacked on the back half of the bed and two open sacks heaped with red spice at the front. |
| `desert_amphora_cluster` | 2180 | 1.90 × 1.27 × 1.36 | prop | Six terracotta vessels on a low bevelled sandstone plinth: three twin-handled amphorae in three sizes and three tall twin-handled water jugs in three sizes, each with a foot, belly, neck and flared lip with a recessed mouth. Three vessels carry a dark glaze band. The bodies stand 0.09 m or more apart. |
| `desert_caravan_tent` | 1012 | 4.18 × 1.83 × 3.99 | prop | Low pitched nomad tent: a goat-hair woven shell over a ridge pole with turned ends, ten draped side panels (five per side) flaring to the ground, three madder-red woven bands over the roof, a closed back gable, and a front gable with an entrance opening between two timber door posts. A rolled entrance flap with two tie straps sits over the door, a red woven rug lies inside, and eight perimeter stakes carry guy ropes. |
| `desert_oil_brazier` | 564 | 1.31 × 1.34 × 1.13 | prop | Hexagonal sandstone pedestal fire bowl: a stepped hexagonal base, a tapering shaft with six raised carved panels, a brass collar, a flared bowl with a brass rim band, and an ember bed holding seven glowing ember lumps in the Accent slot. |
| `desert_date_crate_stack` | 1580 | 2.60 × 1.45 × 1.80 | prop | Five staggered slatted trade crates on a low woven mat: two crates side by side, a front crate with a heap of dates, a middle crate offset over the gap between the lower pair, and a top crate offset to one side with its own heap. Every face carries four horizontal slats, each crate has two rope bands, and the dark date core shows between the slats. The mat has three dark border cords along its front edge. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The floor tile is exactly 4.00 × 4.00 m and the adobe wall is exactly 4.00 m wide; both tile edge to edge at a 4 m pitch. Heights: wall 3.52 m, canopy 3.04 m, brazier 1.34 m, floor tile 0.20 m thick.
- Pivots: bottom centre on every piece except the floor tile, which uses floor_top (walking surface at height 0, centred). Walls and props stand on the floor surface at height 0.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: adobe wall 4m: the niche side with the longer viga ends and the dentil row; shade canopy: the side with the scalloped valence; water cistern: the side with the brass spout; spice cart: the pull-shaft end with the red grips; amphora cluster: the side with the glazed front vessels; caravan tent: the side with the entrance and the rolled flap; date crate stack: the side with the heaped front crate and the border cords. The sandstone floor 4m and oil brazier are balanced around their centre (point-symmetric rosettes on the tile and a six-fold repeat on the brazier), so any facing suits them. These are the raw exported frames; engine import frames are still to be measured.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one desert family (sandstone, dark sandstone, mudbrick, palm timber, turquoise, brass, terracotta, linen, indigo, goat hair, madder red, ember orange, burlap, date brown, clay glaze).

| Asset | `Primary` | `Secondary` | `Accent` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|
| `desert_adobe_wall_4m` | mudbrick body | plinth, pilasters, coping, niche surround, dentils | viga beam ends | mudbrick brown / sandstone / palm timber |
| `desert_sandstone_floor_4m` | light flagstones | dark flagstones, sand-lime bed | rosettes | sandstone / dark sandstone / turquoise |
| `desert_shade_canopy` | cloth panels | posts, beams, rafters, ridge | stripes, valence, trim band | linen / palm timber / indigo |
| `desert_water_cistern` | steps, basin wall, panels, rim, studs | water disc | spout plate, pipe, nozzle | sandstone / turquoise / brass |
| `desert_spice_cart` | wheels, axle, bed, rails, shafts | sacks | spice heaps, shaft grips | palm timber / burlap / madder red |
| `desert_amphora_cluster` | vessels and handles | plinth | glaze bands | terracotta / sandstone / dark clay glaze |
| `desert_caravan_tent` | shell, gables, drapes | ridge pole, door posts, stakes, ropes | woven bands, entrance flap, rug | goat hair / palm timber / madder red |
| `desert_oil_brazier` | pedestal, shaft, panels, bowl | collar, rim band | ember bed and lumps | sandstone / brass / ember orange |
| `desert_date_crate_stack` | floor boards and slats | mat, rope bands | date cores, heaps, border cords | palm timber / burlap / date brown |

Texture files: `tex/mat_sandstone_BaseColor.png`, `tex/mat_sandstone_dark_BaseColor.png`, `tex/mat_adobe_mudbrick_BaseColor.png`, `tex/mat_palm_timber_BaseColor.png`, `tex/mat_turquoise_BaseColor.png`, `tex/mat_brass_BaseColor.png`, `tex/mat_terracotta_BaseColor.png`, `tex/mat_linen_BaseColor.png`, `tex/mat_indigo_cloth_BaseColor.png`, `tex/mat_goat_hair_BaseColor.png`, `tex/mat_madder_red_BaseColor.png`, `tex/mat_ember_BaseColor.png`, `tex/mat_burlap_BaseColor.png`, `tex/mat_date_brown_BaseColor.png`, `tex/mat_clay_glaze_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the floor tile is one solid 4 × 4 m box with its top at the walking surface; the flagstones, mortar lanes and rosettes sit inside the box.
- The adobe wall uses one box over the wall body and plinth, one box over the two raised parapet steps, and one box over each half pilaster. The niche and the viga ends sit inside these boxes.
- The canopy uses one box per corner post and one hull over the beams, ridge, cloth and valence, so the space between the posts stays open below 2.30 m. The cistern uses a hull over the two steps, a hull over the basin wall, rim and water, and a slim hull over the spout.
- The cart uses one hull per wheel (axle end included), one hull over the bed, rails and sacks, and one slim hull per pull shaft. The amphora cluster uses one box over the plinth and one hull per vessel.
- The tent uses one hull over the shell, drapes, flap and door posts, and one slim hull per perimeter stake. The brazier uses one hull over the base and shaft and one hull over the bowl and ember bed. The crate stack uses one flat box over the mat and one solid box per crate.

## Camera occlusion fade
The adobe wall, the shade canopy and the caravan tent are tagged for camera occlusion fade: each is a single mesh with three slots or fewer, reaching 3.52 m (wall), 3.04 m (canopy) or 1.83 m (tent), with one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall rows the way a fade would. All other pieces stay fully opaque. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. The Unity engine test is still to run on these files. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, triangles with area, coplanar parts kept apart), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling, part support, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: fifteen optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one desert courtyard layout (near wall rows hidden; everything shown with display props: a plain base block under the floor, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `CREDITS.md`: authorship and licence note. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`. `LICENSE`: the CC0 1.0 text.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
