# Sci-Fi Medbay & Cryo pieces
Nine original low-poly starship medbay pieces: two modules (a sterile bulkhead wall and a cleanroom deck plate) and seven props (a cryo pod, an exam bed, a bio-scanner, a stasis tank, a supply cabinet, a diagnostic cart and a check-in desk).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `medbay_clean_wall_4m` | 740 | 4.00 × 3.40 × 0.48 | 1 cell edge | Sterile bulkhead module, 4.00 m wide and 3.40 m tall: two half-width end pilasters with armor plates and teal light strips, a lower armored kickplate with a chamfered top edge and two ribs, five raised panel plates in two staggered rows, a recessed status strip with seven teal light segments, an upper ventilation grille of eight parallel angled slats between frame posts, and a chamfered cornice with a teal light line. The back face carries two cable ducts with clamps. Neighbouring modules meet pilaster to pilaster. |
| `medbay_floor_tile_4m` | 1908 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m cleanroom deck plate, 0.20 m thick with its top at height 0: ten composite panels in four staggered rows, each a white panel with a raised steel inset and four hex bolt heads, over a steel core with two recessed channels that carry teal indicator strips. Rows alternate between joints at the tile edge and joints inside the tile (panels run straight through the seam), so all joints on the panel layout of a 3 × 3 field of tiles meet as T joints. |
| `medbay_cryo_pod` | 952 | 1.68 × 2.48 × 1.46 | prop | Upright hexagonal cryo-stasis chamber, 1.68 m corner to corner and 2.48 m tall, on a three-step hexagonal plinth: an equipment base with a collar ring, an ice-blue hexagonal glass chamber under a curved glass dome, six corner posts, a top ring and three canopy arches that meet in a crown cap. A coolant conduit with elbows, clamps and teal bands runs up each side. A front shelf carries a tilted readout console with a teal screen and three teal buttons. |
| `medbay_exam_bed` | 976 | 1.37 × 2.05 × 2.34 | prop | Articulated medical examination bed on a central hydraulic pedestal (two base plates and three telescoping stages with a teal band): contoured white pads in four segments (leg pad angled 12° down, flat seat, back pad raised 28°, headrest at 40°) with teal piping, two linkage pistons, and side safety rails (two posts and two bars per side) on mount blocks. A control pad with three teal buttons sits on the front of the base. A floor stand beside the head carries a swing arm with two joints and a downward diagnostic lamp with a teal lens. |
| `medbay_bio_scanner` | 1044 | 2.38 × 2.38 × 2.60 | prop | Walk-through arched full-body bio-scanner on a low platform (2.30 × 2.60 m with chamfered ends, 0.12 m high): front and rear arch frames, a tunnel shell, five inner sensor ribs in teal, a crown emitter, teal light strips on the front frame legs, a floor pad with two teal foot guides, and a telemetry stand on the right with a tilted screen that shows six trace bars. The opening is about 1.04 m wide at the ribs and 1.9 m tall. |
| `medbay_stasis_tank` | 1076 | 1.76 × 2.54 × 1.79 | prop | Cylindrical specimen stasis tank, 1.79 m wide and 2.54 m tall: a 12-sided two-tier base manifold with three side ports (at 30°, 150° and 270°), a hollow 16-sided specimen-green glass tube around a faceted capsule on a short rod, three vertical struts at 120° with two clamp brackets each, a collar, and a domed top cap with a vent nozzle and a teal tip. |
| `medbay_supply_cabinet` | 1456 | 0.94 × 2.02 × 0.55 | prop | Tall cleanroom medical supply locker, 0.94 × 0.55 × 2.02 m: plinth, white carcass with front posts, five recessed drawer fronts in three rows (divider positions are staggered between rows) with teal handles, an angled emblem plate that carries a teal hexagon badge between two teal chevrons, and an upper glass-front vial shelf with three shelves of 21 vials with teal caps behind a glass pane. A teal light line runs along the cornice; vent bars sit on the back. |
| `medbay_diag_cart` | 828 | 0.78 × 1.46 × 0.57 | prop | Wheeled mobile diagnostic cart, 0.78 × 0.57 × 1.46 m: four swivel casters on a chassis plate, a storage body with two drawers and teal handles, a tray shelf with a U-shaped rim that holds two teal probes, a rear column, an angled monitor with a teal screen and a hood visor, and a side handle bar on two stubs. |
| `medbay_triage_desk` | 584 | 2.53 × 1.45 × 1.54 | prop | Curved and angled medbay check-in workstation, 2.53 × 1.55 × 1.45 m: a faceted desk body with a teal light strip on each of its four front facets, a kick base and a desk top, a pedestal storage unit at the back with three drawers and teal handles, a bio-pad tray with a teal pad and a hexagon marker, and two angled readout screens on stalks turned toward each other. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The deck plate is exactly 4.00 × 4.00 m and the wall is exactly 4.00 m wide; both tile edge to edge at a 4 m pitch. Heights: wall 3.40 m, deck plate 0.20 m thick.
- Pivots: bottom centre on every piece except the deck plate, which uses floor_top (walking surface at height 0, centred). Walls and props stand on the deck surface at height 0.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: clean wall 4m: the face with the teal status strip and the grille; cryo pod: the console side; exam bed: the foot end with the control pad; bio scanner: the entry side with the teal light strips; stasis tank: the side with the teal valve tip; supply cabinet: the drawer face; diag cart: the drawer face; triage desk: the screen side. The deck plate looks the same from every side. These are the raw exported frames; engine import frames are still to be measured.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one clinical family (cleanroom white, sterile seafoam, clinical steel, graphite, indicator teal, cryo ice blue, specimen green).

| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `medbay_clean_wall_4m` | pilasters, body, panel plates, kick ribs, duct clamps | foot blocks, armor plates, kickplate, status bar, grille posts and slats, cornice, ducts | pilaster light strips, status segments, cornice light line | cleanroom white, clinical steel, teal | cleanroom white / clinical steel / indicator teal |
| `medbay_floor_tile_4m` | composite panels | core slab, panel insets, bolt heads | indicator strips | cleanroom white, clinical steel, teal | cleanroom white / clinical steel / indicator teal |
| `medbay_cryo_pod` | middle plinth step, equipment base, top ring, crown cap, conduits, console bezel | outer plinth step, upper plinth step, collar ring, corner posts, canopy arches, clamps, console shelf | glass chamber, dome, conduit bands, screen, buttons | cleanroom white, graphite, cryo ice | cleanroom white / graphite / cryo ice blue |
| `medbay_exam_bed` | base tier, middle stage, pads, rail bars, light stand column, arms, lamp housing | base plate, outer and top stages, control pad, bed frame, headrest, pistons, mount blocks, rail posts, stand plate, joints | stage band, buttons, piping, rail end caps, lamp lens | cleanroom white, clinical steel, teal | cleanroom white / clinical steel / indicator teal |
| `medbay_bio_scanner` | floor pad, arch frames, stand column, screen shell | platform, tunnel shell, crown emitter, stand foot, trace bars | foot guides, sensor ribs, front light strips, screen | cleanroom white, graphite, teal | cleanroom white / graphite / indicator teal |
| `medbay_stasis_tank` | upper base tier, port flanges, clamp brackets, dome | lower base tier, ports, rod, capsule, struts, collar, nozzle | glass tube, valve tips, nozzle tip | cleanroom white, graphite, specimen green | cleanroom white / graphite / specimen green |
| `medbay_supply_cabinet` | carcass, posts, bars, dividers, side walls | plinth, drawer fronts, shelves, vial bodies, glass pane, emblem plate, vent bars | handles, vial caps, hexagon badge, chevrons, cornice light line | cleanroom white, clinical steel, teal | cleanroom white / clinical steel / indicator teal |
| `medbay_diag_cart` | storage body, tray rim, column, monitor mount, handle bar | chassis, wheels, forks, drawer fronts, tray, collar, monitor frame, hood, stubs, probe holders | hub caps, handles, probes, screen | cleanroom white, graphite, teal | cleanroom white / graphite / indicator teal |
| `medbay_triage_desk` | desk body, pedestal, hexagon marker, stalks, hood visors | kick base, desk top, drawer fronts, tray, stalk feet, screen frames | facet light strips, drawer handles, bio pad, screens | cleanroom white, clinical steel, teal | cleanroom white / clinical steel / indicator teal |

Texture files: `tex/mat_cleanroom_white_BaseColor.png`, `tex/mat_sterile_seafoam_BaseColor.png`, `tex/mat_clinical_steel_BaseColor.png`, `tex/mat_graphite_BaseColor.png`, `tex/mat_teal_indicator_BaseColor.png`, `tex/mat_cryo_ice_BaseColor.png`, `tex/mat_specimen_green_BaseColor.png` (512 × 512, tileable, soft mottled noise). The model materials hold flat colours only.

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable pieces: the deck plate is one solid 4 × 4 m box with its top at the walking surface; the recessed channels and bolt heads sit inside the box. The bio-scanner platform is one solid box.
- The wall is one solid box over its full 4.00 × 0.48 m footprint; the supply cabinet is one solid box.
- The bio-scanner uses one box per arch leg so the opening stays clear, one hull over the arch crown and one over the telemetry stand.
- The cryo pod uses a hexagonal hull for the plinth, one hull over the chamber group and one thin hull per side conduit. The exam bed uses hulls over the base, the bed with its rails, the light arm and the light stand. The stasis tank uses three stacked hulls (base, glass and struts, cap). The diagnostic cart uses two hulls (lower body with casters and tray, column with monitor). The check-in desk uses hulls over the desk body, the pedestal and the screens.

## Camera occlusion fade
The wall and the supply cabinet are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer, reaching 3.40 m (wall) or 2.02 m (cabinet), with one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall rows the way a fade would. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. The Unity engine test is still to run on these files. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, triangles with area, coplanar parts kept apart), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling, part support, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: seven optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one medbay layout (near wall rows hidden; everything shown with review-only props: a plain base block under the deck, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
