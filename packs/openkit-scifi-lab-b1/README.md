# Sci-Fi Medbay and Research Lab pieces
Nine original low-poly hard-surface pieces for an interior sci-fi medbay or research lab: two 4 m modules (a clean-room wall with a viewport and an overhead light gantry beam) and seven props (a stasis bed, a specimen tank, a lab bench, a sample handling arm, an instrument cart, a cold storage locker and a holo table).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `scifi_lab_wall_4m` | 924 | 4.00 × 3.20 × 0.44 | 1 cell edge | Clean-room laboratory wall: a gunmetal base plinth and top cap, hull cladding (two full-height side columns with a lower panel and a header panel between them), a recessed dark viewport pane set 6 cm back inside an armoured gunmetal frame (four bevelled bars, square corner blocks and a deeper sill), a lower utility rail on three stand-offs across the lower panel, three horizontal teal indicator bars, and two vertical service ribs on the back. |
| `scifi_light_gantry_4m` | 1672 | 4.00 × 0.54 × 0.66 | 1 cell span | Overhead sterile light gantry beam: a gunmetal top plate, hull side skirts with gunmetal stiffener ribs, gunmetal bottom rails, a hull soffit and three luminaire housings on the underside, each a four-bar gunmetal frame around a hull diffuser lens set 5 cm up with two lamp ribs above it, a horizontal teal indicator bar on the front skirt under each luminaire, and two hanger brackets with pinned lugs on top. |
| `scifi_stasis_pod` | 1048 | 2.32 × 1.82 × 1.29 | prop | Diagnostic stasis bed: a bolted gunmetal foot plate, an angled gunmetal pedestal with hull end plates, a hull tub, a contoured gunmetal sleep cradle with a raised head end between two hull side bolsters, a front telemetry bar carrying horizontal teal strips, teal status strips on both tub ends, and a hull canopy hood with gunmetal end ribs and a teal edge strip, shown raised on two rear hinges. |
| `scifi_specimen_tank` | 776 | 1.48 × 2.53 × 1.55 | prop | Upright containment chamber: a heavy eight-sided gunmetal plinth with two horizontal teal indicator bars on the front, gunmetal lower and upper collars, a central teal specimen column, eight vertical hull retaining ribs around it (an open rib cage), a hull sensor cap with a gunmetal sensor head and a thin teal band, and two gunmetal feed lines at the back. |
| `scifi_lab_bench` | 1320 | 2.00 × 1.39 × 0.91 | prop | Clean-room workstation: a recessed gunmetal toe kick, a hull cabinet with an open storage bay (shelf and a gunmetal sample case) on the left and two gunmetal doors with teal handle bars on the right, a gunmetal worktop with a raised rim around a recessed hull work surface, a teal indicator bar on the front edge, two angled displays with teal screens on their own feet and stems, and a sample rack holding two rows of five vials. |
| `scifi_sample_arm` | 1052 | 0.71 × 1.36 × 0.71 | prop | Laboratory sample handling arm in a fixed folded pose over its base: a bolted circular gunmetal flange with eight bolt heads, a hull base drum, a gunmetal turret with a teal band, a yoke, upper arm and forearm in hull with gunmetal joint knuckles and a side piston, a teal indicator bar on the forearm, and a wrist with a two-finger gripper pointing down and a teal status bar on the front of its palm. |
| `scifi_instrument_cart` | 2140 | 0.98 × 1.03 × 0.66 | prop | Two-tier rolling lab cart: four casters (solid wheels, forks and swivel plates), four gunmetal corner posts outside the tray corners with corner brackets, two hull trays with raised lips and teal front bars, a push handle on one end, a vial block with six teal-capped vials and a scanner pad with a teal strip on the top tray, and a closed instrument case on the bottom tray. |
| `scifi_cold_locker` | 980 | 0.94 × 2.20 × 0.88 | prop | Insulated cold storage cabinet: a gunmetal plinth, a hull body, a gunmetal top cooling unit with five fins, a thick chamfered hull door with a raised inner panel on a gunmetal gasket, a vertical gunmetal latch bar on two stand-offs, three hinges, a teal readout bar above the door and a teal status bar on it, horizontal cooling louvres below the door and small louvre grilles on both sides. |
| `scifi_holo_table` | 660 | 1.55 × 0.95 × 1.55 | prop | Octagonal briefing and analysis table: an eight-sided gunmetal base with a teal front bar, a tapered hull column, a hull table ring with a gunmetal edge band around a recessed gunmetal well, a teal emitter ring and a hull emitter lens in the well, and eight tilted gunmetal readout panels around the rim, each with a horizontal teal readout bar. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The wall and the gantry are exactly 4.00 m wide and tile end to end at a 4 m pitch. The wall is 3.20 m tall. Grid, slot names and palette follow the Open Kit sci-fi corridor and outpost sets, so the wall matches the corridor set's 3.20 m wall height.
- Pivots: bottom centre on every piece (centre of the bounding box in plan, lowest point at height 0). Props stand on a floor at height 0. The gantry's pivot is the bottom of its beam (0.54 m tall including the hanger brackets); raise it to the height you want, for example a 2.70 m beam bottom under a 3.20 m wall top.
- Facing: the front of each piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: the wall's viewport face, the gantry's front skirt with the teal bars (its luminaires face down), the stasis bed's telemetry bar side, the tank's plinth bars, the bench's doors and screens, the side the arm's gripper reaches toward, the cart's teal tray bars (the push handle is on its +X end), the locker's door, and the holo table's base bar. These are the raw exported frames; no engine import frame has been measured yet.
- Flat-shaded closed meshes, one mesh object per file. Each model uses exactly 3 material slots, `Primary`, `Secondary` and `Accent`. Materials are flat colours only: no embedded or linked images in either format (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Static meshes only. Nothing is rigged or animated: the stasis bed canopy is fixed in its raised pose, the arm is fixed in one folded pose, the cart wheels do not turn and the doors do not open.

## Colour slots
| Asset | `Primary` (hull) | `Secondary` (gunmetal) | `Accent` (teal) |
|---|---|---|---|
| `scifi_lab_wall_4m` | wall core, cladding panels | plinth, top cap, viewport frame and pane, rail, stand-offs, rear ribs | teal indicator bars |
| `scifi_light_gantry_4m` | side skirts, soffit, diffuser lenses, hanger pins | top plate, bottom rails, housing frames, lamp ribs, stiffener ribs, hanger brackets | teal indicator bars |
| `scifi_stasis_pod` | tub, side bolsters, pedestal end plates, canopy, bolt heads | foot plate, pedestal, cradle, telemetry bar, canopy end ribs, hinges | telemetry strips, end strips, canopy edge strip |
| `scifi_specimen_tank` | retaining ribs, sensor cap | plinth, collars, sensor head, feed lines | specimen column, sensor band, plinth bars |
| `scifi_lab_bench` | cabinet panels, deck, shelf, face-frame rail, work surface, vials | toe kick, doors, sample case, worktop and rim, display bodies, feet and stems, vial holder, vial caps (back row) | screens, handle bars, front bar, vial caps (front row), case bar |
| `scifi_sample_arm` | base drum, yoke cheeks, upper arm, forearm, wrist, finger pads, bolt heads, piston rod | flange, turret, yoke base, joint knuckles, piston, palm, fingers | turret band, forearm bar, palm bar |
| `scifi_instrument_cart` | forks, post caps, trays and lips, grip sleeve, vials | wheels, swivel plates, posts, corner brackets, handle, vial block, scanner pad, instrument case | tray bars, vial caps, scanner strip, case bar |
| `scifi_cold_locker` | body, door, inner door panel, louvre slats | plinth, cooling unit and fins, gasket, latch bar, stand-offs, hinges, louvre panel and cheeks, side grilles | readout bar, status bar |
| `scifi_holo_table` | column, table ring, emitter lens | base, well, edge band, readout panels | emitter ring, readout bars, base bar |

Texture files: `tex/mat_hull_brushed_BaseColor.png`, `tex/mat_gunmetal_BaseColor.png`, `tex/mat_teal_indicator_BaseColor.png` (512 × 512, tileable). The hull and gunmetal albedos carry a brushed-metal streak along U.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine have not been tested yet.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh). The wall, the gantry, the cart and the locker are one solid box each (the viewport recess and the gap between the cart trays are filled). The stasis bed uses a box for the foot plate and two convex hulls (pedestal and tub, raised canopy). The tank, the arm and the holo table use two convex hulls each (base, upper body). The bench uses a box over the cabinet and worktop and one convex hull over both displays.

## Camera occlusion fade
The wall and the gantry are single opaque meshes with three slots and one collider box each, so a camera fade can drive one renderer and one collider per module. The layout preview hides the near wall row and the overhead gantry row the way a fade would. No fade shader has been tested on them yet.

## Engine status
3D ENGINE HOLD. No game-engine import test has been run on these files yet. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, no inward parts, no degenerate or coplanar same-facing overlaps), a floating-part check, raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with zero intersections, FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: three optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one lab layout (near wall row and gantry row hidden, everything shown with a 1.8 m reference pole that is not part of the pack, and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `CREDITS.md`: authorship. `LICENSE`: CC0 1.0 text. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
