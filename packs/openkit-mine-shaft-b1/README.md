# Mine Shaft and Quarry pieces
Nine original low-poly pieces for an underground mine tunnel or a quarry: three 4 m modules (a timbered rock tunnel wall, a timber support arch and a straight rail section) and six props (a rail buffer, an ore cart, an ore vein cluster, an ore chute, a tool rack and a supply crate with a lantern and a bucket).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `mine_tunnel_wall_4m` | 928 | 4.00 × 3.20 × 1.16 | 1 cell edge | Tunnel wall module: a slate footing ledge, a faceted slate rock face with a stratified relief up to 0.17 m deep, two rough timber posts, a header beam over the top and a waler between the posts that butts into both. A diagonal ore vein of twenty amber crystals climbs the face, and four rubble chunks sit on the ledge. The rock profile is the same at both ends, so neighbours meet without a step. |
| `mine_support_arch_4m` | 692 | 4.00 × 3.20 × 1.24 | 1 cell edge | Timber tunnel arch: two post-and-lintel frames, front and back, tied by two stringers and standing on two sills that run along the tunnel. Each corner has one angled knee brace, iron gusset squares on the outer faces and copper bolt heads on the front frame. The centre is an open walk-through: 2.74 m between the posts, 2.78 m under the lintels, about 1.4 m between the brace tips. |
| `mine_rail_straight_4m` | 828 | 4.00 × 0.30 × 2.08 | 1 cell edge | Straight rail section: a gravel bed with a long gentle shoulder on the front side, eight timber ties at 0.50 m pitch, iron tie plates, two iron rails (0.90 m between rail centres, head top 0.30 m above the ground) and eighteen loose gravel stones. Ties and rails line up at the module ends, so sections continue at a 4 m pitch. |
| `mine_rail_buffer` | 632 | 2.78 × 0.92 × 1.87 | prop | End-of-line rail stop: three timber ties with a 1.28 m stub of the same twin rails, a bumper beam on two posts, an iron face plate with a row of five copper rivets, a copper cap on the front beam end and an iron cap on the back, and two angled timber struts that land on rear sleepers. Rail heads are at the same 0.30 m height as the rail section. |
| `mine_ore_cart` | 1540 | 1.86 × 1.34 × 1.12 | prop | Mine cart: a plank tub (three planks per side and end, a plank floor) with an iron rim band and a lower iron band, on four 12-sided flanged iron wheels and two axles, with an iron hitch lug at each end, a copper nameplate on the front side and a heap of copper ore chunks above the rim. Gauge 0.90 m between wheel centres, to match the rails. |
| `mine_ore_vein_cluster` | 686 | 2.30 × 1.05 × 1.91 | prop | Quarry rock with ore: a jagged slate boulder with two smaller rocks, two rust-stained stone slabs and loose pebbles, with four clusters of amber crystals growing out of it (23 hexagonal crystals, the tallest about 0.6 m). |
| `mine_ore_chute` | 846 | 1.38 × 2.05 × 2.31 | prop | Ore chute: a timber hopper (an open funnel with a rim, two timber hoops and a heap of copper ore in it) resting in a stacked timber frame on four sturdy legs with stretchers and knee braces, with a sloped spout that ends in a lip board over a spilled gravel mound with scattered stones and ore chunks. |
| `mine_tool_rack` | 648 | 1.89 × 1.55 × 1.07 | prop | Tool rack: two timber A-frames on ground ties, joined by a ridge pole and a low shelf, with four pegs. A single-head pickaxe rests on the upper pegs, a shovel on the lower pegs, and a two-turn coil of rope sits on the shelf. |
| `mine_supply_crate` | 1108 | 1.53 × 1.04 × 0.84 | prop | Supply crate: a plank crate on two skids, with horizontal slats, four corner battens, a five-slat lid and an iron hasp plate with a copper lock. An oil lantern (iron frame, amber glass, ring handle) stands on the lid and a wooden bucket with two iron hoops and an iron bail stands beside the crate. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The wall, the arch and the rail section are exactly 4.00 m wide (or long), 3.20 m tall for the wall and the arch, and all three tile end to end at a 4 m pitch.
- Pivots: bottom centre on every piece (lowest point at height 0, centred on width and depth). Walls and arches stand on the floor at height 0; the rail section's gravel bed rests on it and its rail heads reach 0.30 m.
- Facing: the front of each piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: tunnel wall 4m: the timbered face; support arch 4m: the frame with the copper bolt heads; rail straight 4m: the side with the long gravel shoulder; rail buffer: the side with the copper beam cap; ore cart: the side with the copper nameplate; ore vein cluster: the side with the tallest crystal cluster; ore chute: the spout side; tool rack: the side where the tools lie; supply crate: the side with the lock. These are the raw exported frames; no engine import frame has been measured yet.
- Flat-shaded closed meshes, one mesh object per file. Each model uses exactly 3 material slots, `Primary`, `Secondary` and `Accent`. Materials are flat colours only: no embedded or linked images in either format (FBX path_mode STRIP).
- Timber is built from straight members that meet in T and L joints. A check over 121 long members (205 touching pairs) found 0 members passing through one another.
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Static meshes only. Nothing is rigged or animated.

## Colour slots
Each slot holds a different material on different pieces (timber, slate, iron, gravel, copper, amber, rope), so read it from this table.

| Asset | `Primary` | `Secondary` | `Accent` | Colours (Primary, Secondary, Accent) |
|---|---|---|---|---|
| `mine_tunnel_wall_4m` | footing, rock face, rubble | posts, header, waler | ore crystals | slate, dark timber, amber |
| `mine_support_arch_4m` | posts, lintels, stringers, sills, braces | gusset squares | bolt heads, lintel strip | dark timber, iron, copper |
| `mine_rail_straight_4m` | ties | rails, tie plates | gravel bed and stones | dark timber, iron, warm gravel |
| `mine_rail_buffer` | ties, posts, beam, sleepers, struts | rails, face plate, back cap | rivets, front cap | dark timber, iron, copper |
| `mine_ore_cart` | tub planks, floor | bands, wheels, axles, lugs | ore chunks, nameplate | dark timber, iron, copper |
| `mine_ore_vein_cluster` | boulder, side rocks, pebbles | rust-stained slabs, pebbles | crystals | slate, rust-stained stone, amber |
| `mine_ore_chute` | legs, frame, hopper, spout | gravel mound and stones | ore chunks | dark timber, warm gravel, copper |
| `mine_tool_rack` | A-frames, ridge, shelf, pegs, handles | pick head, shovel blade | rope coil | dark timber, iron, hemp rope |
| `mine_supply_crate` | crate, lid, bucket | hasp, lantern frame, hoops, bail | lantern glass, lock | dark timber, iron, amber |

Texture files in `tex/`: `mat_timber_dark_BaseColor.png`, `mat_slate_rock_BaseColor.png`, `mat_iron_weathered_BaseColor.png`, `mat_gravel_warm_BaseColor.png`, `mat_ironstone_rust_BaseColor.png`, `mat_copper_warm_BaseColor.png`, `mat_amber_crystal_BaseColor.png` and `mat_hemp_rope_BaseColor.png` (512 × 512, tileable, soft mottled noise). Use the one that matches the colour named in the table for each slot.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine have not been tested yet.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the rail section has one solid box over its tie layer with the walkable top at 0.18 m (the gaps between the ties are filled), a convex shell over the gravel bed, and a thin box per rail (0.12 m above the walkable top).
- The wall uses a box for the footing ledge, one box over the whole rock face (taken to its most forward bump, so the relief and the crystals sit inside it), one box per post and one box for the header.
- The arch uses one box per sill, one box per post pair, one box over the two lintels and one convex hull per side over the two knee braces. The walk-through is open: 2.74 m wide at the floor and 2.78 m high under the lintels.
- The buffer uses a box over its ties, a box per rail stub, a box for the bumper beam and one convex hull per side over the post, rear sleeper and strut.
- The cart uses a box over the tub, a box per hitch lug, a convex hull per wheel and one over the ore heap above the rim. The cluster uses three convex hulls side by side. The chute uses a box per leg and three convex hulls (frame with hopper and ore, spout, mound). The rack uses three convex hulls (frames and shelf in the middle, one for each end of the tools and ridge). The crate uses a box, and a convex hull each for the lantern and the bucket.

## Camera occlusion fade
The wall and the arch are single opaque meshes with three slots, no geometry above 3.20 m, and one collider set each, so a camera fade can drive one renderer per module. Both are tagged `occlusion_fade` in `MANIFEST.json`. The layout preview hides the near wall row the way a fade would. No fade shader has been tested on them yet.

## Engine status
3D ENGINE HOLD. No game-engine import test has been run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, no inward parts, no degenerate or coplanar same-facing overlaps), a support check (every part sits on the floor or touches a supported part), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with zero intersections, FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: eight optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one mine tunnel layout (near wall row hidden; near wall row shown with review props that are not part of the pack: a plain earth floor block, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
