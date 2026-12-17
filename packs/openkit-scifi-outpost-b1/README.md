# Sci-Fi Landing Pad and Outpost pieces
Nine original low-poly hard-surface pieces for an exterior sci-fi landing pad or outpost: three 4 m modules (a landing pad deck plate, an angled blast deflector wall and a perimeter safety rail) and six props (a communications dish, a solar array, a twin tank skid, a floodlight tower, a supply pallet and a field generator).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `scifi_pad_deck_4m` | 2836 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m landing pad deck plate: a hull border band in bevelled blocks, four corner tie-down pockets each holding a bevelled lug with a low loop, hull deck plates with two offset armour seams on each outer strip, two parallel expansion channels with recessed amber joint fillers, and a centre marker well with an amber ring around a hull disc. Everything sits at or below the walking surface at height 0; the plate extends 0.20 m below. |
| `scifi_blast_wall_4m` | 684 | 4.00 × 2.80 × 1.72 | 1 cell edge | Angled jet-blast deflector wall: a bolted gunmetal base shoe, a sloped deflector slab faced with three hull armour panels (vertical seams only) and an amber band under a gunmetal top cap, and four rear buttress ribs (half ribs at the module edges). |
| `scifi_perimeter_rail_4m` | 360 | 4.00 × 1.10 × 0.34 | 1 cell edge | Outpost safety rail: a continuous kick curb, two angled bumper posts with amber bumper pads and bolt heads, solid hull infill panels that end at the post sides, and a chamfered top rail riding on the posts with a continuous amber reflector strip. |
| `scifi_comms_dish` | 1204 | 1.83 × 3.36 × 1.90 | prop | Communications relay dish: three tubular tripod legs on footed pads with a triangular brace ring, a collar and mast with a teal band, a turntable and gimbal yoke with a horizontal axle, a parabolic hull dish with a gunmetal rim band, and a single feed boom from the lower rim to a feed horn with a teal tip. |
| `scifi_solar_array` | 460 | 3.29 × 1.90 × 1.04 | prop | Dual-wing solar array: a heavy two-step pedestal, an octagonal column and bearing block, a torque tube, a gunmetal centre hub and two gunmetal wing frames each carrying five parallel teal cell strips, tilted 30° toward the front, with a hydraulic tilt strut under one wing. |
| `scifi_fuel_tank_skid` | 1896 | 2.90 × 1.31 × 2.48 | prop | Twin horizontal pressurised tanks on a bevelled steel skid: front and back rails, end beams and two transverse beams, V-notched cradles, gunmetal straps, amber end bands, top fill ports, corner lifting lugs, and a front valve manifold with two amber valve wheels, a header pipe, a support post and a pressure gauge. |
| `scifi_floodlight_tower` | 692 | 2.16 × 5.66 × 1.12 | prop | Outpost floodlight and beacon tower: a bolted base flange, a chamfered base housing with an access door and an amber status light, a tapered octagonal mast with two collars, an amber beacon at the head collar, and two hooded lamp heads with amber lenses on a V yoke, tilted 20° down toward the front. |
| `scifi_supply_pallet` | 1080 | 1.60 × 0.93 × 1.20 | prop | Ruggedised metal cargo pallet on three runners with a perimeter lip, carrying three chamfered field equipment cases (one stacked) with gunmetal end caps, front latches, amber straps and amber ID plates. |
| `scifi_field_generator` | 972 | 1.56 × 1.71 × 0.95 | prop | Portable field generator: a chamfered hull body on two skid runners with gunmetal end frames, louvred radiator slats on both ends, a recessed front readout (four-bar bezel around a teal screen set back), two teal status lights, an access panel with a latch, an exhaust stack with a teal band and a rain cap on three stays, an air inlet hood and three lifting eyes. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The deck plate is exactly 4.00 × 4.00 m; the blast wall and the rail are exactly 4.00 m wide. All three tile end to end at a 4 m pitch. Grid, slot names and palette follow the Open Kit sci-fi corridor set, so the deck plate sits level with that set's deck plate.
- Pivots: bottom centre on every piece except the deck plate, which uses floor_top (walking surface at height 0, centred). Walls, rails and props stand on the deck surface at height 0. The blast wall is 2.80 m tall and the rail 1.10 m tall.
- Facing: the front of each piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: the blast wall's angled panel face, the rail's bumper pads, the dish's aim (also tilted 30° up), the solar cells (also tilted 30° up), the tank skid's valve manifold, the floodlight lenses (also tilted 20° down), the pallet's ID plates and latches, and the generator's readout. The deck plate has no one-sided front. These are the raw exported frames; no engine import frame has been measured yet.
- Flat-shaded closed meshes, one mesh object per file. Each model uses exactly 3 material slots, `Primary`, `Secondary` and `Accent`. Materials are flat colours only: no embedded or linked images in either format (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Static meshes only. Nothing is rigged or animated; the dish, the solar wings, the lamp heads and the valve wheels do not move, and the cases do not open.

## Colour slots
| Asset | `Primary` (hull) | `Secondary` (gunmetal) | `Accent` | Suggested `tex/` |
|---|---|---|---|---|
| `scifi_pad_deck_4m` | border blocks, deck plates, lug bosses, marker disc | sub-plate, pocket frames, tie-down loops | amber marker ring and channel fillers | hull, gunmetal, amber |
| `scifi_blast_wall_4m` | armour panels, bolt heads | base shoe, slab, top cap, ribs | amber band | hull, gunmetal, amber |
| `scifi_perimeter_rail_4m` | infill panels, top rail, bolt heads | kick curb, posts | amber bumper pads and reflector strip | hull, gunmetal, amber |
| `scifi_comms_dish` | dish, mast, brace ring, foot caps, axle | legs, foot pads, collar, turntable, yoke, hub, rim band, boom, horn | teal mast band and horn tip | hull, gunmetal, teal |
| `scifi_solar_array` | pedestal step, column, strut barrel | pedestal base, bearing, torque tube, hub, wing frames, strut rod and clevis | teal cell strips | hull, gunmetal, teal |
| `scifi_fuel_tank_skid` | tanks, lifting lugs, valve stems, post, gauge | skid frame, cradles, straps, fill ports, feeds, header | amber end bands and valve wheels | hull, gunmetal, amber |
| `scifi_floodlight_tower` | base housing, mast, bolt heads, hoods, heat plates | flange, lid, door, collars, arms, lamp housings | amber status light, beacon and lenses | hull, gunmetal, amber |
| `scifi_supply_pallet` | runners, lip, cases | deck, end caps, latches | amber straps and ID plates | hull, gunmetal, amber |
| `scifi_field_generator` | body, louvre slats, access panel, stack | runners, end frames, fin pockets, bezel, latch, collar, rain cap, stays, hood, lifting eyes | teal screen, status lights, stack band | hull, gunmetal, teal |

Texture files: `tex/mat_hull_brushed_BaseColor.png`, `tex/mat_gunmetal_BaseColor.png`, `tex/mat_teal_indicator_BaseColor.png`, `tex/mat_amber_indicator_BaseColor.png` (512 × 512, tileable). The hull and gunmetal albedos carry a brushed-metal streak along U.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine have not been tested yet.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh). The deck plate is one solid 4 × 4 m box with its top at the walking surface, so the corner pockets, channels and marker well are filled. The blast wall uses a box for the base shoe and one convex hull over the slab, panels, cap and ribs. The rail is one solid box (curb, posts, panels and top rail). The dish uses three convex hulls (tripod, mast, dish head), the solar array two boxes and one hull, the tank skid a box and two hulls, the floodlight tower a box and three hulls, the pallet four boxes (pallet and one per case), and the generator a box and one hull. The solar array's thin tilt strut sits inside the wing hull's footprint but has no shell of its own.

## Camera occlusion fade
The blast wall and the rail are single opaque meshes with three slots, no geometry above 2.80 m (blast wall) or 1.10 m (rail), and one collider set each, so a camera fade can drive one renderer per module. The layout preview hides the near rail row the way a fade would. No fade shader has been tested on them yet.

## Engine status
3D ENGINE HOLD. No game-engine import test has been run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, no inward parts, no degenerate or coplanar same-facing overlaps), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with zero intersections, FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: four optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one landing pad layout (near rail row hidden, near rail row shown with a 1.8 m reference pole that is not part of the pack, and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
