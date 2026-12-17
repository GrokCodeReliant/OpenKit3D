# Woodland Glade and Garden pieces
Nine original low-poly pieces for a woodland glade and sanctuary garden: three architecture modules (a carved garden wall, a moss flagstone floor tile and a pointed-arch gateway) and six props (a tiered fountain, a stone bench, a lantern post, a waystone pillar, a fern planter and a footbridge).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `glade_garden_wall_4m` | 1916 | 4.00 × 1.97 × 0.81 | 1 cell edge | Garden wall module, 4.00 m wide and 1.98 m tall (0.81 m deep with its moss tufts and pillar feet): a base course with moss-tufted ledges, a core wall, a scalloped coping of four arcs, a framed sage relief panel on the front carrying seven carved leaves (a centre fan of three and a pair of side fans of two), moss patches, and a half-width fluted pillar at each end with six flutes, a square foot block, a capital and a gabled cap. The half pillars are half width, so two neighbouring modules form one full pillar. |
| `glade_moss_floor_4m` | 1446 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m moss garden tile, 0.20 m thick with its top at height 0: fifteen pale flagstones with chipped corners in four staggered rows over a moss turf bed, nine moss tufts in the joints, and four octagonal bronze studs (each with a small inner boss) in two point-symmetric pairs, standing 12 mm above the stones. Rows alternate between joints at the tile edge and stones that continue through the tile seam, so every joint on the layout of a 3 × 3 field of tiles meets as a T joint. |
| `glade_moon_archway` | 616 | 2.88 × 4.46 × 0.88 | prop | Pointed-arch garden gateway, 2.88 m wide and 4.46 m tall (0.88 m deep): a stepped plinth of two steps and a pier with an impost block on each side, ten curved voussoirs forming a lancet arch over a 1.60 m wide opening (2.00 m to the springing line, 3.30 m to the inner apex), alternate wedges 0.54 m and 0.58 m deep, a leaf-shaped finial cap on a hexagonal base, four leaf crockets on the arch, and moss tufts on the plinths. |
| `glade_fountain_basin` | 1156 | 2.99 × 2.34 × 2.99 | prop | Tiered octagonal fountain, 2.99 m wide and 2.34 m tall: an octagonal base step, a lower basin with a shallow turquoise water disc, a collar and an eight-fluted shaft, an upper octagonal bowl with a second turquoise water disc, an eight-fluted spout column ending in a fluted spout bowl with a water surface and a six-sided water plume, twelve moss tufts on the basin rim and a turquoise glazed medallion on the front of the lower basin. |
| `glade_stone_bench` | 552 | 1.72 × 0.56 × 0.56 | prop | Carved pale-stone garden bench, 1.72 m long and 0.57 m tall: two curved end legs (flared foot, narrow waist, flare up to the seat) with three carved leaves on each outer face, a stretcher, front and back aprons, a bevelled seat slab, a moss cushion pad with three moss tufts and one more at the end, and three bronze roundels on the front apron. |
| `glade_lantern_post` | 624 | 1.04 × 2.98 × 0.95 | prop | Garden lamp post, 2.98 m tall: a hexagonal stone plinth in three tiers, a slender timber post in nine segments that bows backward and curls forward into a hook, two bronze collars, a hook bead and a chain, and a hanging hexagonal lantern with amber glass, a cap, six corner bars, a base plate and a drop finial. |
| `glade_waystone_pillar` | 1366 | 1.96 × 3.66 × 1.70 | prop | Standing waystone, 3.66 m tall: three hexagonal stone steps and a tall tapering six-sided monolith with an angled faceted top. Each of the six faces carries three stacked chevron bands low on the stone and one slim vertical band high on it, carved 40 mm deep and filled with teal inlay that sits 12 mm below the surface. |
| `glade_fern_planter` | 1640 | 1.48 × 1.65 × 1.53 | prop | Fern planter, 1.65 m tall: a stepped octagonal pedestal of two steps, an eight-fluted urn body with a rim ring, a dark soil disc, and ten layered fern fronds (seven outer fronds that arch outward and droop at the tip, three upright inner fronds), each frond built from two flat feathered segments, and a small dark glazed tile on the front of the urn. |
| `glade_footbridge_span` | 1340 | 4.80 × 1.82 × 1.56 | prop | Arched timber-and-stone garden footbridge, 4.80 m long overall with a 3.60 m clear span: two stone abutments with caps, a curved stone arch beam under the deck, eighteen parallel deck planks that follow the 0.28 m arch rise, two curved top rails (twelve straight chords each) on ten vertical balusters per side, four newel posts with caps, and moss tufts on the abutments. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The floor tile is exactly 4.00 × 4.00 m and the garden wall is exactly 4.00 m wide; both tile edge to edge at a 4 m pitch. Heights: waystone 3.66 m, lantern post 2.98 m, fountain 2.34 m, wall 1.98 m, floor tile 0.20 m thick.
- Pivots: bottom centre on every piece except the floor tile, which uses floor_top (walking surface at height 0, centred). Walls and props stand on the floor surface at height 0.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: garden wall 4m: the side with the framed relief panel; stone bench: the side with the three bronze roundels; lantern post: the side the lantern hangs toward; fountain basin: the side with the turquoise medallion; fern planter: the side with the small dark tile. The moss floor 4m, moon archway, waystone pillar, footbridge span are balanced around their centre (bronze studs in point-symmetric pairs on the tile, a left-right mirrored gateway, a six-fold repeat on the waystone and a mirrored bridge), so any facing suits them. These are the raw exported frames; engine import frames are still to be measured.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh. The nine pieces total 10656 triangles.

## Colour slots
Each model names its own slot colours; the palette is one woodland family (pale stone, blue-grey stone, moss green, sage green, warm timber, bronze-brown, amber, turquoise, fern green, dark soil, warm bronze, teal).

| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `glade_garden_wall_4m` | base course, core, coping, pillars, relief frame, carved leaves | moss patches and tufts | relief panel | pale stone, moss turf, sage relief | pale stone / moss green / sage green |
| `glade_moss_floor_4m` | flagstones | moss turf bed and tufts | studs | pale stone, moss turf, bronze inlay | pale stone / moss green / warm bronze |
| `glade_moon_archway` | plinths, piers, imposts, voussoirs, finial base | moss tufts | finial leaf, crocket leaves | pale stone, moss turf, teal inlay | pale stone / moss green / teal |
| `glade_fountain_basin` | base step, basins, collar, shafts, bowls | moss tufts | water discs, plume, front medallion | pale stone, moss turf, turquoise water | pale stone / moss green / turquoise |
| `glade_stone_bench` | legs, stretcher, aprons, seat slab, carved leaves | cushion pad, moss tufts | front roundels | pale stone, moss turf, bronze inlay | pale stone / moss green / warm bronze |
| `glade_lantern_post` | plinth | post, collars, bead, chain, lantern cap, bars, plate, finial | lantern glass | pale stone, bronze wood, amber glass | pale stone / bronze-brown timber / amber |
| `glade_waystone_pillar` | monolith | steps | inlay in the carved bands | slate stone, pale stone, teal inlay | blue-grey stone / pale stone / teal |
| `glade_fern_planter` | pedestal, urn, rim | fern fronds | soil, front tile | pale stone, fern green, soil dark | pale stone / fern green / dark soil |
| `glade_footbridge_span` | abutments, caps, arch beam | planks, rails, balusters, newels | moss tufts | pale stone, timber warm, moss turf | pale stone / warm timber / moss green |

Texture files: `tex/mat_stone_pale_BaseColor.png`, `tex/mat_stone_slate_BaseColor.png`, `tex/mat_moss_turf_BaseColor.png`, `tex/mat_sage_relief_BaseColor.png`, `tex/mat_timber_warm_BaseColor.png`, `tex/mat_bronze_wood_BaseColor.png`, `tex/mat_amber_glass_BaseColor.png`, `tex/mat_turquoise_water_BaseColor.png`, `tex/mat_fern_green_BaseColor.png`, `tex/mat_soil_dark_BaseColor.png`, `tex/mat_bronze_inlay_BaseColor.png`, `tex/mat_teal_inlay_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the floor tile is one solid 4 × 4 m box with its top at the walking surface; the flagstones, turf, tufts and studs sit inside the box.
- The garden wall uses one hull over the wall body, coping and relief panel, and one hull over each half pillar. The archway uses one hull per pier with its plinth steps and impost, one hull per voussoir (ten) and one over the finial; the opening between the piers stays clear.
- The fountain uses a hull over the base step and lower basin, one over the collar and shaft, one over the upper bowl and one over the spout column and plume. The bench uses a hull per end leg, one over the seat and cushion and one over the stretcher and aprons.
- The lantern post uses a hull over the plinth, one over the lower post, one over the upper post and hook, and one over the lantern. The waystone uses one hull over the steps and one over the monolith; the carved bands sit inside the monolith hull.
- The fern planter uses a hull over the pedestal, one over the urn and rim, and one over the fern canopy. The footbridge uses one box per abutment, four hulls along the arched deck and three hulls along each side rail (the end slices also cover the newel posts).

## Camera occlusion fade
The garden wall, the archway, the lantern post and the waystone pillar are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer, with one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall row and the near lantern post the way a fade would. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. The Unity engine test is still to run on these files. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, triangles with area, coplanar parts kept apart), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling, part support, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: twelve optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one garden layout (near wall row and near lantern hidden; everything shown with preview-only props: a plain base block under the floor, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `README.md`: this file. `HONEST_LOOK.md`: known visual limits. `CREDITS.md`: attribution and the CC0 note. `LICENSE`: the CC0 1.0 text.
- `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
