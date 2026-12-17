# Medieval Tavern and Inn Interiors
Nine original low-poly pieces for a medieval tavern or inn interior: a 2 m bar counter module, a trestle table, a matching bench, a high-back chair, a keg stand, a stone hearth, a wall-mounted tankard rack, a coat and pack stand, and a 4 m half-timbered wall module.

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `tavern_bar_counter_2m` | 1524 | 2.00 × 1.08 × 0.76 | 2 m module | Heavy timber bar counter: oak top with a dark bead under the overhang, a paneled front of four stiles and rails framing three raised dark panels, a recessed plinth, an iron foot rail on four brackets, iron studs on the stiles, and two open under-shelves plus a top rail on the rear (serving) side. |
| `tavern_trestle_table` | 768 | 2.40 × 0.77 × 0.80 | prop | Long banquet trestle table: three oak top planks on two cleats, two angled A-frame trestles on chamfered floor runners with a tie between the legs, a central stretcher joining the trestles, oak pegs through the stretcher and the apex, and iron apex plates. |
| `tavern_bench` | 632 | 2.00 × 0.47 × 0.31 | prop | Plank-seat bench sized for the trestle table: one oak seat plank on two dark slab legs with arched feet, a stretcher, two under-seat aprons, peg heads on the seat, iron angle plates on the legs and iron end bands on the seat. |
| `tavern_chair` | 944 | 0.47 × 1.16 × 0.48 | prop | High-back tavern chair: tapered oak legs, raked back posts with turned finials, a plank seat on four mortised seat rails, side and front stretchers, a lower back rail and an arched crest rail framing four upright slats, iron corner straps and iron studs on the front rail. |
| `tavern_keg_stand` | 2392 | 0.82 × 1.19 × 0.94 | prop | Timber tap cradle on two floor runners with four posts and four notched saddle rails, holding two iron-hooped ale kegs one above the other. Each keg has a turned wooden spigot with a downturned spout, and a hooped drip bucket stands under the lower spigot. |
| `tavern_hearth_fireplace` | 2844 | 2.72 × 3.20 × 1.25 | against a wall | Wide dressed-stone fireplace: a stone hearth slab, coursed ashlar jambs, a round arch of seven voussoirs with a proud keystone, stone corbels under an oak mantel beam with iron straps and three iron pot hooks, a coursed chimney breast up to 3.20 m, a cast-iron fireback, two iron fire dogs carrying five logs on an ash bed, and a stacked log pile on the hearth slab. |
| `tavern_tankard_shelf` | 2044 | 1.40 × 0.95 × 0.26 | wall mounted | Two-tier oak wall rack: shaped end boards, two shelves, two back rails, a hanging board and a plate-stop rod, stocked with six pewter tankards, three stoneware jugs and two leaning stoneware plates. |
| `tavern_coat_stand` | 1088 | 0.72 × 1.88 × 0.83 | prop | Tall turned oak coat and pack stand: a turned post with a finial on a dark hub, a three-legged foot with pads, two tiers of three upswept pegs with knobs, and iron collars at the hub and at both peg tiers. |
| `tavern_wall_timber_4m` | 1012 | 4.00 × 3.20 × 0.23 | 1 cell edge | Half-timbered wall module: lime-plaster core, dark oak skirting, a wainscot of ten vertical oak boards on a dark backer, a moulded dado rail, half posts at both module edges, a centre post, a top plate, one diagonal brace in each bay (both rising to the right), and oak peg heads at the joints. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The wall module is exactly 4.00 m wide and 3.20 m tall and tiles end to end at a 4 m pitch; its edge half posts meet the next module's half posts with a 4 mm gap. The bar counter is exactly 2.00 m wide and tiles at a 2 m pitch.
- Pivots: bottom centre of the bounding box on every piece (lowest point at height 0, centred in width and depth). Floor pieces stand on height 0 with no floating or sunken parts.
- The tankard rack is wall mounted: its pivot is the bottom of the end boards. Raise it to the mounting height you want (the preview uses 1.25 m) and set its back against the wall face.
- The coat stand's three-legged foot is not symmetric about its post, so the post stands at x = -0.100 m, z = +0.000 m from the pivot (GLB frame).
- Facing: the front of the bar counter (paneled customer side), the chair, the keg stand (spigots), the hearth, the tankard rack and the wall faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). The trestle table, the bench and the coat stand have no one-sided front. These are the raw exported frames; no engine import frame has been measured yet.
- Flat-shaded closed meshes, one mesh object per file. Each model uses exactly 3 material slots, `Primary`, `Secondary` and `Accent`. Materials are flat colours only: no embedded or linked images in either format (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Static meshes only. Nothing is rigged or animated. Taps, kegs and the fire are not interactive parts.

## Colour slots
| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` |
|---|---|---|---|---|
| `tavern_bar_counter_2m` | oak: top, end panels, stiles, rails, under-shelves | dark oak: plinth, back board, raised panels, bead | iron: foot rail, brackets, studs | oak, dark oak, iron |
| `tavern_trestle_table` | oak: top planks, pegs | dark oak: cleats, legs, runners, tie, stretcher | iron: apex plates and nails | oak, dark oak, iron |
| `tavern_bench` | oak: seat | dark oak: slab legs, stretcher, aprons, peg heads | iron: angle plates, end bands | oak, dark oak, iron |
| `tavern_chair` | oak: legs, posts, seat, slats | dark oak: rails, stretchers, crest rail, finials | iron: corner straps, studs | oak, dark oak, iron |
| `tavern_keg_stand` | oak: runners, saddle rails, kegs, bucket | dark oak: posts, spigots | iron: keg and bucket hoops | oak, dark oak, iron |
| `tavern_hearth_fireplace` | sandstone: slab, core, ashlars, voussoirs, corbels, chimney breast | oak: mantel beam, logs | iron: fireback, fire dogs, ash bed, straps, pot hooks | sandstone, oak, iron |
| `tavern_tankard_shelf` | oak: end boards, shelves, rails, rod | stoneware: jugs, plates | pewter: tankards | oak, stoneware, pewter |
| `tavern_coat_stand` | oak: post | dark oak: hub, legs, feet, pegs | iron: collars | oak, dark oak, iron |
| `tavern_wall_timber_4m` | lime plaster: core | dark oak: skirting, backer, dado, posts, plate, braces | oak: wainscot boards, peg heads | lime plaster, dark oak, oak |

Texture files: `tex/mat_dark_oak_BaseColor.png`, `tex/mat_iron_BaseColor.png`, `tex/mat_lime_plaster_BaseColor.png`, `tex/mat_oak_BaseColor.png`, `tex/mat_pewter_BaseColor.png`, `tex/mat_sandstone_BaseColor.png`, `tex/mat_stoneware_BaseColor.png` (512 × 512, tileable, procedural noise). The two oak albedos carry a grain streak along U.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine have not been tested yet.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh). Every union of shells matches the visual bounds to within 2 cm.

- `tavern_bar_counter_2m`: one box over the counter body and top, one box around the foot rail.
- `tavern_trestle_table`: one box for the top, one box for each A-frame trestle and one box for the stretcher. The space under the top is a real gap.
- `tavern_bench`: one box for the seat and aprons, one box for each slab leg and one box for the stretcher.
- `tavern_chair`: one box for the seat and legs, one box for the back.
- `tavern_keg_stand`: one box over the frame and both kegs, one box over the spigots and one box for the drip bucket.
- `tavern_hearth_fireplace`: a low box for the hearth slab, one solid box over the stone breast, mantel and chimney breast (the fire opening is filled), and one box for the log pile.
- `tavern_tankard_shelf`: one solid box over the rack and its contents.
- `tavern_coat_stand`: a convex hull over the tripod foot, a slim box for the post and a convex hull over the two peg tiers.
- `tavern_wall_timber_4m`: one solid box over the full 4 m module.

## Camera occlusion fade
The wall module and the hearth are each a single opaque mesh with three slots, one object per file, and no geometry above 3.20 m, so a camera fade can drive one renderer per piece. The wall's dressing sits on the front face only; its back is plain plaster. The wall uses one solid collider box, so fading its renderer does not change collision. No fade shader has been tested on them yet.

## Engine status
3D ENGINE HOLD. No game-engine import test has been run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, no inward parts, no degenerate or coplanar same-facing overlaps), raw FBX vertex read-back, triangle budgets, slot count, UVs, pivots and floor contact, 4 m wall tiling and 2 m counter tiling with zero intersections, FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: seven optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and one assembled tavern room built from them (near wall row hidden as a camera fade would; the grey floor plane and a white 1.8 m reference pole are not part of the pack).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
