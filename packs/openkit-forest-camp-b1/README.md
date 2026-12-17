# Forest Camp and Wilderness Props (openkit-forest-camp-b1)
Nine original low-poly pieces for a fantasy or adventure wilderness camp: an A-frame tent, a campfire with a cooking spit, a half-log bench, a firewood rack with a chopping stump, a supply pack group, a trail signpost, a stone cairn, a water cask station, and a modular 4 m timber palisade. Every piece ships as both GLB and FBX.

| Asset | Tris | Slots | Size m (width × height × depth) | Pivot | What it is |
|---|---:|---:|---|---|---|
| `camp_tent_aframe` | 1956 | 3 | 2.34 × 1.47 × 3.44 | bottom centre | Pitched A-frame canvas tent, 2.0 m wide and 2.15 m long under the canvas, with a gentle sag along the ridge and the slopes, two stitched seam welts, a closed back wall and two front flaps pinned open. A timber ridge pole runs out past both ends on two uprights; guy lines run from the ridge-pole ends to two pegs, and six side pegs hold the hem loops. Inside: a ground sheet and a russet wool bedroll with its rolled head end tied by two canvas ties. |
| `camp_fire_spit` | 1624 | 3 | 1.71 × 1.00 × 1.43 | bottom centre | Ring of eleven field stones round a domed ash bed, five leaning logs with charred tips under a cast-iron cooking pot. The pot hangs by its bail from a hook on a horizontal spit pole that rests in two forked timber side posts. Two spare logs lie stacked beside the ring. |
| `camp_log_bench` | 636 | 3 | 1.81 × 0.45 × 0.56 | bottom centre | Hewn half-log bench, 1.80 m long with the seat face at 0.45 m: a bark-sided half log with a flat hewn top, a seasoning check along the seat and three bark knots, resting in the curved notches of two timber cradle blocks. Moss tufts sit on the block shoulders, at the block feet and on the bark. |
| `camp_woodpile_stump` | 2022 | 3 | 2.10 × 1.00 × 0.79 | bottom centre | Timber firewood rack (four posts, two ground rails and two top ties) stacked with nine rows of split firewood in alternating wedge orientations, beside a heavy chopping stump with three root flares, a pale cut top with a split line, and a steel splitting wedge driven into the top. Five wood chips lie on the ground. |
| `camp_supply_pack` | 2148 | 3 | 1.32 × 0.62 × 0.83 | bottom centre | Camp clutter group: a strapped canvas travel pack with a cinched top, top flap, front pocket, two buckled straps and shoulder straps, leaning on a slatted wooden supply crate with corner battens, a lid and a rope handle; a coil of rope on the lid; a rolled russet wool bedroll with two canvas ties in front; and a tied canvas sack beside the crate. |
| `camp_trail_signpost` | 644 | 3 | 1.52 × 2.16 × 0.62 | bottom centre | Weathered square timber trail post with a pyramid cap, set in a footing of nine field stones. Two blank arrow-tip boards: the upper one points right at 1.62 to 1.80 m; the lower one points left and is turned 25 degrees toward the back at 1.06 to 1.24 m. Each board starts at the side of the post, so neither board passes across it. Each board has a carved groove line and two peg heads. |
| `camp_stone_cairn` | 1188 | 3 | 1.45 × 0.92 × 1.39 | bottom centre | Trail-marker cairn: eight flat field stones of graduating size stacked with small offsets and tilts up to a pointed capstone, on a low moss mound ringed by nine dark stones. Two moss pads grow on the lower ledges and three loose pebbles lie nearby. |
| `camp_water_station` | 1820 | 3 | 1.14 × 0.71 × 0.94 | bottom centre | Banded oak water cask lying on two notched chocks on a rectangular rail frame, with four tinned-iron hoops and a tap (horizontal pipe, down spout and a side lever) over a tin cup on the ground. Beside it: a coiled-strand basket with a bow handle and a tin ladle resting in it. |
| `camp_palisade_4m` | 2456 | 3 | 4.00 × 2.40 × 0.35 | bottom centre | Modular camp palisade wall, exactly 4.00 m wide and 2.40 m high: sixteen upright bark logs of varied height with sharpened pale tips, rope lashings at two heights on the fourteen inner logs, and two hewn backing rails behind the logs. |

## Conventions
- 1 unit = 1 metre, Y up. Base of every piece at y = 0 (floor contact).
- Tri budgets: props at most 2,500 tris; the tent and the palisade at most 3,500. At most 3 material slots per mesh (`Primary`, `Secondary`, `Accent`).
- Palisade grid: `camp_palisade_4m` is exactly 4.00 m wide and 2.40 m high, so segments butt end to end on a 4 m grid. It is 0.35 m deep (logs in front, rails behind). Its pivot is the bottom centre of its bounds like every other piece, so to put the back face on a boundary line, move the segment 0.175 m toward the inside.
- Pivots: bottom centre of the bounds on all nine pieces (x and z centred, base at y = 0).
- Facing, GLB (`glb/`, Y-up): the front of each piece faces +Z. Facing, raw FBX (`fbx/`, Y-up): the same front is written at −Z (the FBX mesh is the GLB mesh turned 180° about Y). Per piece: `camp_tent_aframe`: door and open flaps toward the front; closed back wall at the back; ridge runs front to back; `camp_fire_spit`: spit pole runs left to right; spare logs at the back right; `camp_log_bench`: long side toward the front; seat usable from both sides; `camp_woodpile_stump`: wood ends toward the front; rack on the left, stump on the right; `camp_supply_pack`: pack front pocket and the bedroll toward the front; pack on the left, sack on the right; `camp_trail_signpost`: board faces toward the front and back; upper board points right, lower board points left and back; `camp_stone_cairn`: round; no one-sided front; `camp_water_station`: tap and cup toward the front; cask axis runs front to back; basket on the right; `camp_palisade_4m`: log faces toward the front; backing rails at the back.
- Flat-shaded closed meshes, one mesh per file. The files carry slot colours only (no embedded or linked images; FBX path_mode STRIP). UVs are cube-projected at 1 m, so the optional `tex/` albedos tile at about 1 m.
- Static meshes only; nothing is rigged or animated. The tent flaps are modelled pinned open.
- Camera occlusion fade: the tent and the palisade are each a single mesh with three opaque slots and closed shells. The palisade has nothing past its 4.00 m ends, and the tent's canvas, back wall and flaps are one mesh, so a per-renderer or per-slot fade hides either piece in one step. No fade shader has been tested on these files.

## Colour slots
| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` |
|---|---|---|---|---|
| `camp_tent_aframe` | canvas, seam welts, flaps, ground sheet, guy lines, hem loops, bedroll ties and lining | timber poles and pegs | russet wool bedroll | canvas, camp_timber, wool |
| `camp_fire_spit` | timber logs, side posts, forks and spit pole | field stones | iron pot, bail and hook; ash bed and charred log tips | camp_timber, field_stone, iron |
| `camp_log_bench` | bark half log, knots and seasoning check | hewn seat face, end grain and cradle blocks | moss tufts | bark, hewn_wood, moss |
| `camp_woodpile_stump` | split firewood, stump top and wood chips | rack timber, bark-faced pieces, stump body, roots and split line | steel wedge | hewn_wood, bark, steel |
| `camp_supply_pack` | canvas pack, sack, bedroll ties and lining, rope coil and crate handle | timber crate | russet wool bedroll, leather straps and buckles, sack tie | canvas, camp_timber, wool |
| `camp_trail_signpost` | dark timber post, cap, groove lines and peg heads | sun-bleached arrow boards | field stone footing | dark_timber, grey_boards, field_stone |
| `camp_stone_cairn` | stacked field stones | moss mound and moss pads | dark ring stones, one stacked stone, capstone and pebbles | field_stone, moss, dark_stone |
| `camp_water_station` | oak cask, chocks and rail frame | tinned-iron hoops, tap, ladle and cup | basket, bands and handle | camp_timber, tin, wicker |
| `camp_palisade_4m` | bark logs and backing rails | sharpened log tips | rope lashings | bark, hewn_wood, rope |

Texture files: `tex/mat_bark_BaseColor.png`, `tex/mat_camp_timber_BaseColor.png`, `tex/mat_canvas_BaseColor.png`, `tex/mat_dark_stone_BaseColor.png`, `tex/mat_dark_timber_BaseColor.png`, `tex/mat_field_stone_BaseColor.png`, `tex/mat_grey_boards_BaseColor.png`, `tex/mat_hewn_wood_BaseColor.png`, `tex/mat_iron_BaseColor.png`, `tex/mat_moss_BaseColor.png`, `tex/mat_rope_BaseColor.png`, `tex/mat_steel_BaseColor.png`, `tex/mat_tin_BaseColor.png`, `tex/mat_wicker_BaseColor.png`, `tex/mat_wool_BaseColor.png`. They are seamless 512 × 512 procedural albedos (canvas, bark, hewn wood, camp timber, dark timber, grey boards, field stone, dark stone, moss, iron, steel, tin, wool, wicker, rope).

## Colliders
Suggested collider shapes for every piece are listed in `MANIFEST.json` under each asset's `colliders`, in GLB axes (x right, y up, z front), metres. Box shells give centre and size; convex shells give their bounds. The tent uses one convex shell over the canvas; the fire uses a low cylinder over the ring, a box per forked post, a box along the spit and a convex shell round the pot; the bench and the palisade use one box each; the woodpile uses a box for the rack and a cylinder for the stump; the supply group uses a box for the crate, a convex shell for the pack, a box for the bedroll and a cylinder for the sack; the signpost uses a post box and a low cylinder over the footing; the cairn uses a low cylinder and a tapered cone; the water station uses a box over the cask and stand and a cylinder for the basket. Small dressing (pegs, guy lines, chips, pebbles, ladle handle) has no collider.

## Import
GLB: import `glb/<asset>.glb` at scale 1. FBX: import `fbx/<asset>.fbx` at scale 1; the FBX unit is set so that 1 unit = 1 m. Other importers may need different settings, so check facing against the Conventions section after import.

## Engine status
3D ENGINE HOLD. These files have not been through an engine test yet. Local checks on the exported files passed: Blender round-trip import of every GLB and FBX (tri counts, material slots, bounds, base at y = 0, centred pivots, palisade width and height, closed shells), an independent binary parse of every GLB (closed edges, outward parts, no degenerate triangles, no coplanar same-facing overlaps between parts), a floating-part check, a raw read of every FBX vertex array (frame and facing), and a file-list and privacy scan of the pack folder. Behaviour in any game engine, under engine lighting, with colliders built in an engine, or with a camera-fade shader has not been checked.

## Contents
- `glb/`: the nine models as GLB.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: 15 optional tiling slot albedos.
- `CONTACT_SHEET.png`: an assembled forest camp preview (three palisade segments and one of each prop; the ground plane is preview dressing) above a 3 × 3 grid of the nine pieces with names, tri counts, slot counts and sizes.
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider shapes. `VALIDATION.json`: local check results. `SHA256SUMS`: hashes for `sha256sum -c`. `CREDITS.md`, `LICENSE`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
