# Sci-Fi Reactor & Engine Room pieces
Nine original low-poly engine-room pieces: two modules (an armoured bulkhead wall and a vented deck plate) and seven props (a fusion containment core, a coolant tank, a turbine generator, a control desk, a power conduit gantry arch, a battery rack and a pair of hazard drums).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `reactor_bulkhead_wall_4m` | 864 | 4.00 × 3.12 × 0.45 | 1 cell edge | Armoured engine-room bulkhead module, 4.00 m wide and 3.12 m tall, with the service side as the front: a steel body around a recessed service door with a four-part frame, three amber status lamps and a door handle, four vertical cooling conduit ribs with amber collars, half-width edge stanchions that join neighbouring modules into one stanchion, two back ribs, a foot skirt and a top cap. |
| `reactor_grate_floor_4m` | 1132 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m industrial deck plate, 0.20 m thick with its top at height 0: eight 0.5 m plate rows with chamfered edges over a dark void core, each row holding two parallel recessed vent slots. Four slot patterns alternate along the rows, so the short seams of one row end on the long seam to the next row and every seam on the layout of a 3 × 3 field of tiles meets as a T joint. |
| `reactor_fusion_core` | 796 | 1.85 × 1.96 × 1.86 | prop | Vertical containment core, 1.96 m tall: an octagonal stepped plinth of three tiers with three status lamps on the front, a collar, a glowing cyan plasma core cylinder with two glow rings, a cap base, a manifold ring with a top plug and six side stubs, and three outer structural cooling fins set at 120° steps. |
| `reactor_coolant_tank` | 1188 | 1.52 × 2.13 × 1.57 | prop | Pressurised vertical coolant cylinder, 2.13 m tall, standing on a cradle of three legs set at 120° steps: a 16-sided tank with chamfered ends, three ribbed pressure bands, a cradle ring, a top valve neck with an amber 6-spoke wheel (spokes at 60° steps) and a side gauge pipe with two feed stubs and a round gauge on the front. |
| `reactor_turbine_generator` | 1064 | 3.16 × 2.00 × 1.46 | prop | Horizontal turbine generator, 3.16 m long: two cylindrical steel housings on twin steel mounts with four flange rings, an exposed finned rotor drum with ten copper fins between them, shaft stubs at both ends, a side air-inlet cowling with a grille plate and three copper grille bars, and an exhaust manifold with a plenum and two exhaust stacks. |
| `reactor_control_desk` | 768 | 1.68 × 1.44 × 1.07 | prop | Angled twin-screen engineering console, 1.68 m wide and 1.44 m tall: two flared pedestals with four vent bars each, an angled desk top over a recessed knee space with a back panel, a cyan front edge trim, two tilted screens on stalks, a throttle lever with a round knob on the right, a bank of six indicator lamps on the left, a row of five toggles and a cable duct along the back. |
| `reactor_power_conduit_arch` | 756 | 2.76 × 3.08 × 0.84 | prop | Heavy overhead cable and pipe gantry arch, 2.76 m wide and 3.08 m tall, spanning a 2.00 m walkway: twin piers on footed plates with four bolts each, front ribs and knee gussets, a top beam, two conduit saddles, five bundled copper conduits (three lower, two upper) with flange discs on the lower three, and a lamp bar on the front. |
| `reactor_battery_rack` | 780 | 2.02 × 1.40 × 0.84 | prop | Industrial three-bay power cell rack, 2.02 m wide and 1.40 m tall: a base, four angled frame plates that lean back, a back plate, a top rail, three seat trays, three seated hexagonal green energy cells with two bands each, terminal caps with terminals, three front lamps and four heat fins on each outer side. |
| `reactor_hazard_drum` | 1544 | 1.80 × 1.08 × 1.01 | prop | Pair of ribbed industrial containment drums on a low beveled spill pallet: yellow 16-sided drums with three ribs, two red warning bands, a lid and a bung each, resting on a pallet with a raised rim, four side lift lugs (two at each end) and a red front placard. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The deck plate is exactly 4.00 × 4.00 m and the bulkhead wall is exactly 4.00 m wide; both tile edge to edge at a 4 m pitch. Heights: bulkhead wall 3.12 m, deck plate 0.20 m thick.
- Pivots: bottom centre on every piece except the deck plate, which uses floor_top (walking surface at height 0, centred). Walls and props stand on the deck surface at height 0.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: bulkhead wall 4m: the service side with the conduit ribs and the recessed door; fusion core: the side with the three plinth status lamps; coolant tank: the side with the round gauge; turbine generator: the side with the air-inlet cowling; control desk: the operator side facing the screens; power conduit arch: the side with the lamp bar on the top beam; battery rack: the open bay side with the front lamps; hazard drum: the side with the red placard. The deck plate looks the same from every side. These are the raw exported frames; engine import frames are still to be measured.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one engine-room family (armour steel, graphite, deck plate grey, void black, amber signal, plasma cyan, copper conduit, energy green, hazard yellow, warning red, coolant blue).

| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `reactor_bulkhead_wall_4m` | body plates | service door, frame, stanchions, top cap, skirt, back ribs, conduit ribs | status lamps, door handle, conduit collars | armor steel, graphite, amber signal | armour steel / graphite / amber |
| `reactor_grate_floor_4m` | deck plates | void core under the vent slots | this piece uses two slots | deck plate, void black | deck plate grey / void black |
| `reactor_fusion_core` | middle plinth tier, collar, manifold ring, cooling fins | base and top plinth tiers, cap base, top plug, side stubs | plasma core, glow rings, status lamps | armor steel, graphite, plasma cyan | armour steel / graphite / plasma cyan |
| `reactor_coolant_tank` | tank body | pressure bands, cradle ring and legs, valve neck, gauge pipe and bezel | valve wheel, gauge glass | coolant blue, graphite, amber signal | coolant blue / graphite / amber |
| `reactor_turbine_generator` | housings | mounts, flange rings, rotor drum, shaft stubs, plenum, stacks | rotor fins, air-inlet cowling, grille bars | armor steel, graphite, copper conduit | armour steel / graphite / copper |
| `reactor_control_desk` | pedestals, desk top | plinths, vent bars, back panel, screen bezels and stalks, lever, toggles, strip, duct | screen glass, indicator lamps, lever knob, front trim | armor steel, graphite, plasma cyan | armour steel / graphite / plasma cyan |
| `reactor_power_conduit_arch` | piers, top beam | feet, bolts, ribs, gussets, saddles, flange discs | bundled conduits, lamp bar | armor steel, graphite, copper conduit | armour steel / graphite / copper |
| `reactor_battery_rack` | frame plates, back plate, cell bands | base, trays, top rail, terminal caps, terminals, heat fins | energy cells, front lamps | armor steel, graphite, energy green | armour steel / graphite / energy green |
| `reactor_hazard_drum` | drums | pallet, rim, lugs, ribs, lids | warning bands, bungs, placard | hazard yellow, graphite, warning red | hazard yellow / graphite / warning red |

Texture files: `tex/mat_armor_steel_BaseColor.png`, `tex/mat_graphite_BaseColor.png`, `tex/mat_deck_plate_BaseColor.png`, `tex/mat_void_black_BaseColor.png`, `tex/mat_amber_signal_BaseColor.png`, `tex/mat_plasma_cyan_BaseColor.png`, `tex/mat_copper_conduit_BaseColor.png`, `tex/mat_energy_green_BaseColor.png`, `tex/mat_hazard_yellow_BaseColor.png`, `tex/mat_warning_red_BaseColor.png`, `tex/mat_coolant_blue_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the deck plate is one solid 4 × 4 m box with its top at the walking surface; the plate rows and vent slots sit inside the box.
- The bulkhead wall is one solid box over the whole module. The fusion core uses three stacked octagonal lathe hulls over the plinth, one hull over the containment column and one hull per cooling fin. The coolant tank uses a lathe hull over the tank body, one over the valve wheel, one hull per cradle leg and boxes over the gauge and its pipe.
- The turbine generator uses one hull over each housing group and one over the rotor drum. The control desk uses one box per pedestal, a hull over the angled desk top, a box over the cable duct and a hull over the twin screens.
- The conduit arch uses one box per pier, one per foot, one over the top beam and one hull over the conduit bundle; the 2.00 m walkway between the piers stays open. The battery rack uses a box over the base and a hull over the frame with its bays. The hazard drums use a box over the pallet, a hull over each pair of lift lugs and a lathe hull per drum.

## Camera occlusion fade
The bulkhead wall, the fusion core and the conduit arch are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer, reaching 3.12 m (wall), 1.96 m (core) or 3.08 m (arch), with one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall rows the way a fade would hide them. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. The Unity engine test is still to run on these files. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, triangles with area, coplanar parts kept apart), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling, part support, a measured plate-seam check on the deck plate, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: eleven optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one reactor room layout (near wall rows hidden; everything shown with review-only props: a plain base block under the deck, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `CREDITS.md`: authorship and licence credit line.
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.
- `LICENSE`: the CC0 1.0 legal text.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
