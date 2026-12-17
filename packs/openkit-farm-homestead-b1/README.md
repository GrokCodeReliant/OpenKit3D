# Farm and Homestead pieces
Nine original low-poly pieces for a farmyard: a 4 m pasture fence module and eight props (a hay wagon, a stack of hay bales, a feed trough, a raised garden bed, a chicken coop, a fieldstone well, a grain millstone and a dairy corner).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `farm_fence_4m` | 888 | 4.00 × 1.14 × 0.56 | 1 module (4 m run) | Pasture fence module, exactly 4.00 m wide and 1.14 m high: three weathered pine posts (0.16 m square, softly bevelled tops; the end posts sit flush with the module edges at 1.06 m and 1.08 m, the centre post rises to 1.14 m) and four 0.07 m thick rails tenoned 0.03 m into the post faces. The rails on the −X span sit at 0.88 m and 0.50 m, the rails on the +X span 0.14 m lower at 0.74 m and 0.36 m, so every rail end meets its post as a T. Nine fieldstones rest at the post feet and twelve clusters of grass blades stand along the front side. |
| `farm_hay_wagon` | 1876 | 1.88 × 1.60 × 3.66 | prop | Four-wheeled flatbed hay wagon, 1.88 × 3.66 m and 1.60 m high: eight floor boards on two bed rails, four corner stakes (1.42 m) joined by three slat rails along each side plus a headboard and a tail panel, two bolsters on round axles with axle blocks, a reach pole, and a pull tongue ending in a swingletree with two iron end caps. Four 12-sided wheels (rear 0.92 m and front 0.72 m across the rim) each carry an iron tyre, an 8-sided hub with an iron cap and six flat spokes at 30°, 90°, 150°, 210°, 270° and 330°. A golden hay load is heaped toward the tongue end. |
| `farm_hay_bales` | 816 | 1.46 × 1.15 × 1.02 | prop | Stack of six golden straw bales (0.46 × 0.90 × 0.36 m each) in a 3 + 2 + 1 pyramid on two dunnage timbers. Every bale carries two twine bands and all twelve bands lie in parallel planes square to the long axis of the bales; the upper bales rest on the gaps below in a half-bale stagger. |
| `farm_feed_trough` | 408 | 2.04 × 0.75 × 0.76 | prop | Livestock feed trough, 2.04 m long, 0.76 m wide and 0.75 m high: two flared side boards, a floor board, two end boards, rim caps, four end legs that lean outward (two per end) tied by two low stretchers, four iron plates on the side boards and a golden grain fill with faceted grain heaps. |
| `farm_garden_bed` | 1716 | 2.00 × 0.63 × 1.00 | prop | Raised timber planter, 2.00 × 1.00 m and 0.63 m high with its crops: four corner posts to 0.46 m, three stacked boards on every side, dark soil with three trapezoid ridges, a front row of five cabbages, a back row of four smaller cabbages and nine root-crop leaf tufts on the middle ridge. |
| `farm_chicken_coop` | 860 | 1.75 × 1.47 × 1.68 | prop | Pitched-roof hen house, 1.75 × 1.68 m and 1.47 m high, raised on four 0.40 m legs: slatted pine walls with battens, a front pop-hole with jambs, lintel, sill and a dark interior panel, a golden thatch roof of two panels with a ridge cap and gable ends, a slatted ramp of five cleats running down to the ground at the front, and a nest box on the +X side with a sloped lid and a straw nest. |
| `farm_stone_well` | 1172 | 1.96 × 2.21 × 1.84 | prop | Fieldstone well, 1.96 × 1.84 m and 2.21 m high: a ring of 33 staggered stones in three courses (0.82 m high, outer radius about 0.75 m) around a filled shaft floor, two 0.12 m timber posts rising to 2.02 m, a ridge beam, a mossy two-panel shingle roof with four stepped courses per side, a windlass roller with two collars, and a banded wooden bucket hanging on a rope above the opening. |
| `farm_grain_millstone` | 712 | 1.72 × 1.34 × 1.43 | prop | Carved millstone leaning on a low timber stand, 1.72 × 1.43 m and 1.34 m high: a 1.40 m wide, 0.20 m thick disc with a chamfered rim, a dished face with a central eye and eight raised furrows set at 25° to the radius, resting on its rim and leaning back 22° against a rail between two uprights, with two sleepers, a chock, a golden grain heap and a wooden scoop. |
| `farm_dairy_cluster` | 1020 | 1.14 × 1.25 × 0.93 | prop | Dairy corner on a 1.14 × 0.93 m duckboard of eight slats on two battens: a 0.74 m butter churn with three tin bands, a lid and a dasher with a T handle (1.25 m overall), a tinned jug, a cream glazed jug, and a three-legged milking stool. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m. The fence module is exactly 4.00 m wide, and a row of modules tiles edge to edge at a 4 m pitch with zero triangle intersections (end posts are flush with the module edges, so two modules meet as a 0.32 m double post).
- Pivots: bottom centre of the bounding box on every piece, with the lowest point at height 0. Asymmetric pieces therefore sit off-centre around the pivot: the coop body sits left of the pivot because of its nest box, and the well posts lie on the X axis.
- Facing: the front of each piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up; the FBX copy is the GLB copy turned 180° about the vertical). Front means: fence 4m: the side with the grass blades; hay wagon: the pull tongue end; garden bed: the side of the five-cabbage row; chicken coop: the pop-hole and ramp side; grain millstone: the stone face and grain heap side; dairy cluster: the stool side. The hay bales, the feed trough and the well read the same from both long sides. These are the raw exported frames; the engine import frame will be measured at the engine test stage.
- Flat-shaded, one mesh object per file. Each model uses exactly 3 material slots, `Primary`, `Secondary` and `Accent`. Every part is its own closed shell; parts overlap where they join and stay unwelded. Materials are flat colours and image-free in both GLB and FBX (FBX path_mode STRIP).
- Every joint is a T or an L: posts take rails from the side, spokes sit at 30° offsets, bale bands run parallel, and the rails of the fence step 0.14 m between its two spans.
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- All meshes are static.

## Colour slots
The slot names are the same on every file and the materials differ by piece.

| Asset | `Primary` | `Secondary` | `Accent` |
|---|---|---|---|
| `farm_fence_4m` | posts, rails | footing stones | grass blades |
| `farm_hay_wagon` | wagon timber | tyres, hub caps, end caps | hay load |
| `farm_hay_bales` | dunnage timbers | twine bands | bales |
| `farm_feed_trough` | boards, legs, stretchers | iron plates | grain |
| `farm_garden_bed` | frame | soil and ridges | cabbages and leaf tufts |
| `farm_chicken_coop` | walls, legs, ramp, nest box, ridge cap | pop-hole interior, hinges | thatch and nest straw |
| `farm_stone_well` | posts, beam, roller, bucket, rope | stones, collars, bucket bands | shingles |
| `farm_grain_millstone` | stand, chock, scoop | stone disc | grain heap |
| `farm_dairy_cluster` | duckboard, churn, lid, dasher, stool | tin bands, tinned jug | cream jug |

Texture files (optional): `tex/mat_pine_timber_weathered_BaseColor.png`, `tex/mat_fieldstone_warm_BaseColor.png`, `tex/mat_iron_dark_BaseColor.png`, `tex/mat_straw_golden_BaseColor.png`, `tex/mat_leaf_green_BaseColor.png`, `tex/mat_soil_dark_BaseColor.png`, `tex/mat_moss_shingle_BaseColor.png`, `tex/mat_cream_glaze_BaseColor.png` (512 × 512, tileable, soft mottled noise). Each matches the base colour of the slot it is named for; the twine and tin slots stay flat colours.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. Both formats carry the same geometry; the FBX copy is turned 180° about the vertical relative to the GLB copy (see Conventions).

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh). Every piece carries solid colliders.
- The fence is one solid 4.00 × 0.56 × 1.14 m box over posts, rails, footing stones and grass blades.
- The wagon uses one convex hull over the bed, stakes, bolsters and hay load, one convex hull per wheel (4) and one convex hull over the pull tongue and swingletree.
- The bale stack is one convex hull over the 3 + 2 + 1 pyramid, with the stepped gaps filled.
- The trough uses one convex hull over the filled body and one small hull per leg (4).
- The garden bed uses one solid box over the frame and soil up to the post tops and one convex hull over the crops above it.
- The coop uses one box over body, legs and roof, one hull over the front roof eave, one hull over the nest box with its lid and one hull over the ramp.
- The well uses one solid round shape over the stone ring (the shaft is filled), one box per timber post up to 1.8 m and one convex hull over the beam and roof above 1.8 m.
- The millstone uses one hull over the leaning stone with its chock, one box over the rail and uprights, one box per sleeper and one hull over the grain heap and scoop.
- The dairy corner uses one box over the duckboard, one solid round shape over the churn up to 0.85 m and one convex hull each for the dasher, the tinned jug, the cream jug and the stool.

## Camera occlusion fade
`farm_fence_4m` (1.14 m) and `farm_stone_well` (2.21 m) are single opaque meshes with three slots and one collider set each, so a camera fade can drive one renderer per module. On the well, the posts, beam and roof above 1.6 m are the tall parts that a fade removes while the stone ring stays visible. `MANIFEST.json` tags both with `occlusion_fade`. The layout preview hides the near fence row and the near well the way a fade would.

## Engine status
3D ENGINE HOLD. Engine import testing is queued for the pre-engine-test stage. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward-facing parts, clean triangles, distinct coplanar faces), a floating-part check, raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, collider size agreement, 4 m tiling with zero triangle intersections, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: eight optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one farmyard layout (near fence row and near well hidden; near row shown with review props that sit outside the pack: a ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: visual characteristics and known simplifications. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`. `CREDITS.md` and `LICENSE`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
