# Sci-Fi Cargo Bay and Hangar pieces
Nine original low-poly hard-surface pieces for an industrial sci-fi cargo bay or hangar: three 4 m modules (a bulkhead wall, a loading-bay deck plate and an overhead crane rail with a hoist trolley) and six props (a shipping container, a hover pallet, a drum rack, a bollard pair, a manifest kiosk and a loading ramp).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `scifi_cargo_wall_4m` | 968 | 4.00 × 3.20 × 0.42 | 1 cell edge | Heavy hangar bulkhead wall: a gunmetal base plinth and top cap, hull cladding in two full-height side columns (each carrying a gunmetal rib) and three panel rows between them whose vertical seams are staggered so every seam meets in a T joint, a lower row with gunmetal bump bars and amber hazard stripes, a middle row with three gunmetal stiffener ribs, a header row with gunmetal louvre slats and a thin amber stripe under the cap, and two gunmetal service ribs on the back. |
| `scifi_cargo_floor_4m` | 1124 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable loading-bay deck plate, 4 × 4 m with its walking surface at height 0 and the plate extending 0.20 m below: a gunmetal sub-plate under hull plates with staggered seams, a hull border strip on every edge, two recessed tie-down channels that end short of the cell edge (each holding three gunmetal cleats), amber bay-edge strips along the front and back edges, and an open pocket in every corner holding an amber quarter disc (four neighbouring cells make one full disc). |
| `scifi_cargo_crane_4m` | 768 | 4.00 × 1.48 × 0.55 | 1 cell span | Overhead I-beam crane rail, 4 m along X: hull top and bottom flanges around a hull web, paired gunmetal web stiffeners (one on each side of the web), amber hazard dashes on the web front, and a hoist trolley with two gunmetal hanger plates, four gunmetal wheels on the lower flange, a hull hoist housing with an amber front band and two gunmetal ribs, a cable, an amber hook block and a gunmetal hook. |
| `scifi_cargo_container` | 1440 | 1.25 × 1.31 × 2.44 | prop | Armoured shipping container: a chamfered hull body standing on four gunmetal corner lock castings, four matching castings on top, gunmetal bottom and top side rails, nine vertical gunmetal ribs and two amber marker plates on each long side, three gunmetal roof stiffeners, a door end with two hull door leaves, four gunmetal lock rods with end brackets and an amber stripe on each leaf, and two gunmetal ribs on the rear end. |
| `scifi_cargo_hover_pallet` | 1184 | 1.60 × 0.32 × 1.32 | prop | Low-profile cargo sled: a hull deck slab on four round gunmetal thruster pods, each with an amber band, gunmetal bumpers and amber deck edge stripes along the front and back edges, three gunmetal grip strips along the deck, and a gunmetal tie-down rail on three posts along each of the front and back edges. |
| `scifi_cargo_drum_rack` | 2384 | 1.76 × 1.06 × 0.76 | prop | Steel-frame pallet with three drums: three gunmetal skids under a hull pallet deck, three hull drums each with two gunmetal hoops, an amber content band, a gunmetal top rim, an amber pressure cap and a small gunmetal vent stub, and a gunmetal frame of eight posts (four corners and two between the drums on each long side) under a rectangular top rail. |
| `scifi_cargo_bollard` | 524 | 1.56 × 0.98 × 0.52 | prop | Safety bollard pair on a shared base: a gunmetal base plate with a gunmetal shoe and four bolt heads under each post, two tapered hull posts with a top that slopes down toward the front and a wide amber hazard band, and two gunmetal guard rails running between the posts (one low, one high). |
| `scifi_cargo_terminal` | 464 | 0.60 × 1.49 × 0.61 | prop | Freight manifest kiosk: a gunmetal plinth, a hull pedestal with side ribs, an amber front stripe, a printout slot and a rear cable conduit, a keypad deck tilted 22° carrying staggered rows of hull keys (two amber), a short neck, and a gunmetal monitor housing tilted back 15° with an amber screen, a hull hood (top visor and two cheeks) and an amber beacon on top. |
| `scifi_cargo_ramp` | 252 | 1.60 × 0.40 × 2.00 | prop | Low-angle loading ramp rising about 7.4° toward the back: a hull sloped deck wedge, ten gunmetal anti-slip ribs spanning the deck width, a gunmetal curb rail on each side with amber dashes on top, an amber toe stripe at the low end, and a gunmetal hinge lip at the high end. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The wall, the deck plate and the crane rail are exactly 4.00 m wide (the deck plate is 4.00 × 4.00 m) and tile end to end at a 4 m pitch. The wall is 3.20 m tall. Grid, slot names and palette follow the Open Kit sci-fi corridor, outpost and lab sets (hull grey, dark gunmetal, safety amber), so the wall matches their 3.20 m wall height.
- Pivots: bottom centre on every piece (centre of the bounding box in plan, lowest point at height 0) except the deck plate, which uses a floor-top pivot: its walking surface is at height 0 and the plate extends 0.20 m below, centred in plan. Walls and props stand on that surface at height 0. The crane rail's pivot is the bottom of its hook; the rail is 1.48 m tall including the trolley and hook, so placing the pivot at 1.72 m puts the beam top flush with a 3.20 m wall top.
- Facing: the front of each piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: wall, the ribbed, amber-striped bay face; deck plate, none (the same on every side); crane rail, the side with the amber web dashes and the amber housing band; container, the door end; hover pallet, none (the front and back edges are the same); drum rack, none (the front and back are the same); bollard pair, the side toward which the post tops slope down; kiosk, the keypad and screen side; ramp, the low entry end.
- Flat-shaded closed meshes, one mesh object per file. Each model uses exactly 3 material slots, `Primary`, `Secondary` and `Accent`. Materials are flat colours only: no embedded or linked images in either format (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Static meshes only. Nothing is rigged or animated: the crane trolley is fixed at one position on the rail, the container doors and the drum caps do not open, and the pallet thrusters do not move.
- Panel seams on the wall and the deck plate are staggered and meet in T joints, so two modules placed side by side show one plain vertical seam at the module joint.

## Colour slots
| Asset | `Primary` (hull grey) | `Secondary` (gunmetal) | `Accent` (amber) |
|---|---|---|---|
| `scifi_cargo_wall_4m` | wall core, cladding panels and columns | plinth, top cap, ribs, bump bars, louvre slats, rear ribs | hazard stripes, header stripe |
| `scifi_cargo_floor_4m` | deck plates, border strips, channel end caps | sub-plate, tie-down cleats | bay-edge strips, corner quarter discs |
| `scifi_cargo_crane_4m` | flanges, web, hoist housing | web stiffeners, hanger plates, wheels, housing ribs, cable, hook | web dashes, housing band, hook block |
| `scifi_cargo_container` | body, door leaves | castings, side rails, side ribs, roof stiffeners, lock rods and brackets, rear ribs | side marker plates, door stripes |
| `scifi_cargo_hover_pallet` | deck slab | thruster pods, bumpers, grip strips, rail posts and rails | pod bands, deck edge stripes |
| `scifi_cargo_drum_rack` | pallet deck, drum bodies | skids, hoops, top rims, vent stubs, frame posts and rails | content bands, pressure caps |
| `scifi_cargo_bollard` | posts | base plate, shoes, bolt heads, guard rails | hazard bands |
| `scifi_cargo_terminal` | pedestal, keys, neck, hood | plinth, side ribs, printout slot, conduit, keypad deck, monitor housing | front stripe, two keys, screen, beacon |
| `scifi_cargo_ramp` | deck wedge | anti-slip ribs, curb rails, hinge lip | toe stripe, curb dashes |

Texture files: `tex/mat_hull_brushed_BaseColor.png`, `tex/mat_gunmetal_BaseColor.png`, `tex/mat_amber_indicator_BaseColor.png` (512 × 512, tileable). The hull and gunmetal albedos carry a brushed-metal streak along U.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine have not been tested yet.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh). The wall, the container, the pallet, the drum rack and the bollard pair are one solid box each (recesses and gaps are filled). The deck plate is one solid walkable box with its top face at height 0. The crane rail uses one box over the beam and one convex hull over the trolley and hook. The kiosk uses a box for the plinth and pedestal and a convex hull for the keypad, neck and monitor. The ramp uses a convex wedge over the sloped deck (about 7.4° walkable slope, top at the rib tops) and one convex wedge over each side curb.

## Camera occlusion fade
The wall and the crane rail are single opaque meshes with three slots and fixed colliders, so a camera fade can drive one renderer per module. Both are tagged for occlusion fade: fade the wall when it sits between the camera and the bay, and the rail when it hangs over the camera's line of sight. The layout preview hides the near wall row and the overhead crane row the way a fade would. No fade shader has been tested on them yet.

## Engine status
3D ENGINE HOLD. No game-engine import test has been run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, no inward parts, no degenerate or coplanar same-facing overlaps), a floating-part check, raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with zero intersections (a 3 × 3 block for the deck plate), FBX string scan, and a privacy scan of the pack folder. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: three optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one cargo bay layout (near wall row and crane row hidden, everything shown with a 1.8 m reference pole that is not part of the pack, and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `CREDITS.md`: authorship. `LICENSE`: CC0 1.0 text. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
