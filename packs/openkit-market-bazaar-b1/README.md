# Market and Bazaar pieces
Nine original low-poly pieces for a medieval town market square: two 4 m modules (a cobblestone plaza tile and an awning stall) and seven props (a vendor handcart, grain sacks on a pallet, a cloth rack, a produce stand, a merchant counter with a balance scale, an octagonal stone fountain and a lantern post).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `market_plaza_tile_4m` | 1552 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m plaza tile: 77 chamfered cobblestones (pale limestone, a few dark grey ones and a few warm sandstone ones) in staggered courses over a dark mortar slab. Courses are 0.40 m pitch with 30 mm grooves; the two end columns of each tile use their own course lines (offset 0.10 m and 0.30 m from the field courses) and the lowest and highest courses are 0.20 m half courses with flush, ungrooved edges, so every joint meets as a T. Cobble tops sit at height 0 or up to 16 mm lower; the tile extends 0.20 m below. |
| `market_awning_stall_4m` | 1164 | 4.00 × 3.03 × 2.34 | 1 cell edge (4 m run) | Market stall, 4.00 m wide module: a timber counter 0.96 m high (plain slab top, three front boards with four battens, end and rear panels), two open crates of terracotta fruit on the counter, a two-shelf rear unit with nine ochre jars, four posts (front 2.45 m, rear 3.03 m) with sloping side rails, and a sloped awning of eight 0.50 m stripes (ochre and terracotta) with a dagged valance that hangs 0.40 m beyond the front posts. The lowest valance edge is about 2.05 m above the ground. |
| `market_handcart` | 1084 | 1.63 × 1.14 × 2.27 | prop | Two-wheeled vendor pushcart: two 16-sided timber wheels (1.14 m across, iron tyre, 8-sided iron hub, eight spokes set at 22.5°) on an iron axle, a 1.0 × 1.15 m bed with floor boards, three-slat side boards, corner posts and terracotta front and rear boards, side rails that run on into handles with painted grip sleeves and a handle bar, and two prop legs with iron foot plates. The handle end is the front. |
| `market_grain_sacks` | 1020 | 1.23 × 0.80 × 1.03 | prop | Clustered burlap sacks on a 1.2 × 1.0 × 0.12 m pallet (three runners, six deck boards): six lying sacks stacked three, two and one, one tied standing sack, and one open sack at the front with a rolled cuff and a golden grain mound. |
| `market_fabric_stand` | 1136 | 1.94 × 1.73 × 0.97 | prop | Tiered wooden A-frame cloth rack: two A-shaped end frames (legs and tie bar) joined by a ridge board and two low stretchers, three tiers of ledges on each side with lips, eighteen rolled bolts of madder-red and ochre cloth with wooden core ends, and a short ochre drape over the ridge. |
| `market_produce_bins` | 1932 | 1.46 × 1.33 × 1.63 | prop | Angled produce stand: three slatted bins stepping up 0.30 m per tier, each tilted 10° toward the customer on a sloped shelf plank between two stair-stepped side panels, with a back guard board, a low rail and faceted fruit heaped in each bin (gold-green in the front bin, red in the middle bin, mostly red with some gold in the top bin). |
| `market_merchant_counter` | 1096 | 1.80 × 1.56 × 0.74 | prop | Carved trade counter, 1.80 × 0.74 m and 0.96 m high: plinth, four turned corner posts, a framed front with three recessed panels (brass rosette in the middle, brass diamond plates left and right), raised side panels, a back panel and a bevelled top slab. On top: a brass balance scale at the left (round base, one vertical pillar, one beam tilted about 7° with its right end low, two shallow pans on V chains, three weights in the low pan) and an open ledger at the right turned 14°. |
| `market_stone_fountain` | 708 | 2.62 × 1.46 × 2.62 | prop | Octagonal stone fountain, 2.62 m across the flats and 1.46 m high: stepped plinth, basin wall with eight carved dark panels and a rim band, a flat octagonal water surface at 0.50 m, and a central pedestal with a dark collar, a lower bowl and an upper bowl (each holding a flat water disc) and a short spout column. |
| `market_lantern_post` | 404 | 1.30 × 3.48 × 0.90 | prop | Timber-and-iron market street post: a 1.30 × 0.90 m plank footing (0.12 m high), a 0.16 m square post to 3.43 m with an iron shoe, two iron straps and a cap (3.48 m), one 0.94 m side arm at 2.90 m with a diagonal brace and an iron end cap, a hook rod and a hooded hexagonal lantern (amber glass, six iron corner bars, hood to 2.77 m, lowest edge 2.28 m). |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The plaza tile is exactly 4.00 × 4.00 m and the stall is exactly 4.00 m wide; both tile edge to edge at a 4 m pitch with zero triangle intersections (3 × 3 tiles; a row of three stalls).
- Pivots: bottom centre of the bounding box on every piece except the plaza tile, which uses floor_top (walking surface at height 0, centred; the tile extends 0.20 m below). Stalls and props stand on the tile surface at height 0. The stall pivot is the centre of its 4.00 × 2.34 m footprint, so the counter sits in front of the pivot and the rear shelves behind it. The lantern post pivot is the centre of its footing; the post itself stands 0.42 m from that pivot, on the side opposite the arm.
- Facing: the front of each piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: awning stall 4m: the counter and awning side (customers stand here); handcart: the handle end; grain sacks: the side with the open sack; fabric stand: the side with more ochre bolts; produce bins: the low side (the front bin); merchant counter: the carved front with the rosette. The plaza tile, the fountain and the lantern post have no one-sided front. The lantern arm reaches toward +X in the GLB files and −X in the raw FBX files (which are turned 180° about the vertical). These are the raw exported frames; no engine import frame has been measured yet.
- Flat-shaded, one mesh object per file. Each model uses exactly 3 material slots, `Primary`, `Secondary` and `Accent`. Every part is its own closed shell; parts overlap where they join and are not welded. Materials are flat colours only: no embedded or linked images in either format (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Static meshes only. Nothing is rigged or animated.

## Colour slots
The slot names are the same on every file but the materials differ by piece.

| Asset | `Primary` | `Secondary` | `Accent` |
|---|---|---|---|
| `market_plaza_tile_4m` | most cobbles | mortar slab, dark cobbles | sandstone cobbles |
| `market_awning_stall_4m` | frame, counter, shelves, crates | ochre stripes, jars | terracotta stripes, fruit |
| `market_handcart` | wheels, rails, bed, legs | tyres, hubs, axle, foot plates | painted boards and grips |
| `market_grain_sacks` | pallet | sacks | grain |
| `market_fabric_stand` | frame, ledges, bolt cores | madder-red cloth | ochre cloth and drape |
| `market_produce_bins` | bins, shelves, side panels | red fruit | gold-green fruit |
| `market_merchant_counter` | carcass, top, turned posts | ledger cover, weights, chains | brass scale, rosette, plates |
| `market_stone_fountain` | basin, plinth, pedestal | carved panels, bands, collar | water |
| `market_lantern_post` | footing, post, arm, brace | shoe, straps, bracket, lantern frame | amber glass |

Texture files (optional): `tex/mat_oak_timber_warm_BaseColor.png`, `tex/mat_cobble_pale_BaseColor.png`, `tex/mat_stone_dark_mortar_BaseColor.png`, `tex/mat_iron_dark_BaseColor.png`, `tex/mat_burlap_muted_BaseColor.png`, `tex/mat_awning_ochre_BaseColor.png`, `tex/mat_awning_terracotta_BaseColor.png`, `tex/mat_brass_BaseColor.png` (512 × 512, tileable, soft mottled noise). They match the base colours of the slots they are named for; fruit, madder cloth, water, grain, amber glass and dark leather have no texture file and stay flat.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine have not been tested yet.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable: the plaza tile is one solid 4 × 4 m box with its top at the walking surface, so the grooves and the slightly lower cobbles are covered.
- The stall uses one box for the counter, one box per post (up to 2.05 m, so the aisle under the awning stays open), one box over the rear shelves, and one convex hull over the awning cloth, valance and headers above 2.05 m.
- The cart uses one box over the filled bed, one convex hull per wheel and one convex hull per handle with its prop leg. The grain sacks use a pallet box and three convex hulls. The cloth rack and the produce stand are one convex hull each (the space between the ledges and under the bins is filled).
- The counter uses one box for the body and slab, a small hull over the scale base and pillar and a flat hull over the pivot boss and beam; the pans, chains and ledger are not covered.
- The fountain uses one solid octagonal shape over the whole basin (the water is filled) and one hull over the pedestal above the rim. The lantern post uses a footing box, a post box and two hulls over the arm root with its brace and over the arm tip with the hook and lantern (above 2.25 m).

## Camera occlusion fade
`market_awning_stall_4m` (3.03 m) and `market_lantern_post` (3.48 m) are single opaque meshes with three slots and one collider set each, so a camera fade can drive one renderer per module. On the stall everything above 2.05 m is cloth, headers or post tops. `MANIFEST.json` tags both with `occlusion_fade`. The layout preview hides the near row of two stalls and two posts the way a fade would. No fade shader has been tested on them yet.

## Engine status
3D ENGINE HOLD. No game-engine import test has been run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, no inward parts, no degenerate or coplanar same-facing overlaps), a floating-part check, raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with zero intersections, FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: eight optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one market square layout (near stall and post row hidden; near row shown with review props that are not part of the pack: a ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
