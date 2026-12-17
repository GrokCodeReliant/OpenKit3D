# Sci-Fi Corridor and Station pieces
Nine original low-poly hard-surface pieces for a sci-fi corridor or station deck: four 4 m modules (a deck plate, a ribbed bulkhead wall, an airlock arch and a ceiling truss with a duct) and five props (a cargo crate, a control console, a canister rack, a hazard barrier and a wall locker).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `scifi_floor_deck_4m` | 1888 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m deck plate: gunmetal perimeter trim, two hull plates, and a centre band of three recessed grate bays with teal guide strips. The walking surface is at height 0 and the plate extends 0.20 m below. |
| `scifi_wall_bulkhead_4m` | 988 | 4.00 × 3.20 × 0.495 | 1 cell edge | Ribbed bulkhead wall: kick plate, header with a lip, two half ribs at the module edges and one centre rib with a teal light strip, inset hull panels on the left, a recessed service bay with three pipes, a junction box and two teal status lights on the right, and two cable conduits under the header on hangers. |
| `scifi_airlock_arch_4m` | 640 | 4.00 × 3.20 × 0.62 | 1 cell edge | Airlock arch frame with a chamfered (octagon-cornered) opening and a gunmetal collar. Both faces carry pilasters, a header band with a teal status light, and small side indicators. Clear opening 2.22 m wide at the floor and 2.61 m high at the centre, with no threshold. |
| `scifi_ceiling_duct_4m` | 912 | 4.00 × 0.78 × 1.06 | 1 cell | Overhead truss with two top chords, two bottom chords, vertical web posts, end flanges, a chamfered hull duct with four gunmetal ribs, underside louvres and a teal strip light. |
| `scifi_cargo_crate` | 748 | 1.24 × 0.81 × 0.80 | prop | Chamfered armoured storage crate on two skids, with eight corner bumpers, a lid seam band, recessed grip handles on both short ends, and an amber status strip with two amber tabs on the front. |
| `scifi_control_console` | 376 | 0.72 × 1.44 × 0.58 | prop | Standing deck terminal: plinth, chamfered pedestal with a teal light strip, a slanted keypad deck with staggered keys, and a raised display bezel around a teal screen plate. |
| `scifi_canister_rack` | 1352 | 1.24 × 1.58 × 0.52 | prop | Gunmetal frame with a solid back plate holding three upright hull canisters with teal bands, each feeding a manifold head with two teal gauge discs. |
| `scifi_hazard_barrier` | 504 | 1.64 × 0.88 × 0.32 | prop | Low barrier: a foot rail, two octagonal bollards with amber bands, and an angled bumper rail in alternating amber and gunmetal blocks. |
| `scifi_wall_locker` | 436 | 0.74 × 2.12 × 0.62 | prop | Tall chamfered crew locker with a plinth and crown, a door leaf with two recessed louvre vents, a vertical handle bar on stand-offs, a teal status light and a plain ID plate. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The deck plate, the bulkhead, the arch and the ceiling duct are each exactly 4.00 m wide and tile end to end at a 4 m pitch.
- Pivots: bottom centre on every piece except the deck plate, which uses floor_top (walking surface at height 0, centred). Walls and props stand on the deck surface at height 0. The bulkhead and the arch are 3.20 m tall; to hang the ceiling duct under a 3.20 m wall top, place it at height 2.42 m.
- Facing: the front (corridor side) of the bulkhead, the console, the locker, the crate's amber strip, the canister rack and the hazard barrier's angled rail faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). The deck plate and the ceiling duct have no one-sided front, and the arch is dressed the same on both faces. These are the raw exported frames; no engine import frame has been measured yet.
- Flat-shaded closed meshes, one mesh object per file. Each model uses exactly 3 material slots, `Primary`, `Secondary` and `Accent`. Materials are flat colours only: no embedded or linked images in either format (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Static meshes only. Nothing is rigged or animated. Doors, lids and the locker door do not open.

## Colour slots
| Asset | `Primary` (hull) | `Secondary` (gunmetal) | `Accent` | Suggested `tex/` |
|---|---|---|---|---|
| `scifi_floor_deck_4m` | deck plates, grate dividers | sub-plate, trim, grate slats | teal guide strips | hull, gunmetal, teal |
| `scifi_wall_bulkhead_4m` | kick plate, header, panels, pipes, conduits | core skin, ribs, lip, bay frame, hangers | teal rib light and status lights | hull, gunmetal, teal |
| `scifi_airlock_arch_4m` | frame, pilaster insets | collar, pilasters, header band | teal status and side lights | hull, gunmetal, teal |
| `scifi_ceiling_duct_4m` | duct | chords, posts, flanges, ribs, louvres | teal strip light | hull, gunmetal, teal |
| `scifi_cargo_crate` | body, lid, grip bars | skids, bumpers, seam band, handle pockets | amber strip and tabs | hull, gunmetal, amber |
| `scifi_control_console` | pedestal, cheek plates, bezel, keypad plate | plinth, head, keys | teal screen, light strip, one key | hull, gunmetal, teal |
| `scifi_canister_rack` | canisters | base, posts, back plate, manifold, feed pipes | teal bands and gauges | hull, gunmetal, teal |
| `scifi_hazard_barrier` | bollard columns | foot rail, bollard flanges, rail blocks | amber bands and rail blocks | hull, gunmetal, amber |
| `scifi_wall_locker` | body, door, louvre slats | plinth, crown, vent pockets, handle, ID plate | teal status light | hull, gunmetal, teal |

Texture files: `tex/mat_hull_brushed_BaseColor.png`, `tex/mat_gunmetal_BaseColor.png`, `tex/mat_teal_indicator_BaseColor.png`, `tex/mat_amber_indicator_BaseColor.png` (512 × 512, tileable). The hull and gunmetal albedos carry a brushed-metal streak along U.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine have not been tested yet.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh). The deck plate is one solid 4 × 4 m box with its top at the walking surface, so the grate bays are filled. The bulkhead, the ceiling duct, the crate, the canister rack and the locker are one solid box each. The arch uses two jamb boxes, a lintel box and two corner wedges, leaving the opening clear down to the floor. The console uses a box and one convex hull, and the hazard barrier uses four boxes with a real gap under the rail.

## Camera occlusion fade
The bulkhead, the arch and the ceiling duct are single opaque meshes with three slots and no geometry above 3.20 m (bulkhead, arch) or 0.78 m (duct), so a camera fade can drive one renderer per module. No fade shader has been tested on them yet.

## Engine status
3D ENGINE HOLD. No game-engine import test has been run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, no inward parts, no degenerate or coplanar same-facing overlaps), raw FBX vertex read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with zero intersections, FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: four optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts and sizes, and three views of one corridor layout (near wall row hidden, near wall row shown with a 1.8 m reference pole that is not part of the pack, and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
