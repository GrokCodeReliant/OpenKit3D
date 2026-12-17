# Sci-Fi Command Bridge pieces
Nine original low-poly starship command bridge pieces: two modules (an armored viewport bulkhead and a command deck plate) and seven props (a captain chair, a helm console, a holo table, a comm station, a tactical pillar, a crew seat and a server rack).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `bridge_viewport_wall_4m` | 932 | 4.00 × 3.60 × 0.83 | 1 cell edge | Armored bulkhead module, 4.00 m wide and 3.60 m tall: two half-width edge pillars with armor plates, a lower console wall with ten vertical ribs and cyan light strips, a console shelf, and a sill and header joined by four canted mullions that lean inward toward the top. Five cyan glass panes fill the bays between the mullions. A ceiling fascia with an angled lip carries a cyan light strip. The back face carries four cable runs with clamps. Neighbouring modules meet pillar to pillar. |
| `bridge_deck_plate_4m` | 816 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m command deck plate, 0.20 m thick with its top at height 0: ten raised tread panels in four staggered rows, parallel anti-slip ridges on every panel, and three recessed service channels with amber conduit strips. The rows alternate between joints at the tile edge and joints inside the tile, so all joints on the panel layout of a 3 × 3 field of tiles meet as T joints. |
| `bridge_captain_chair` | 508 | 1.48 × 1.90 × 1.53 | prop | Elevated command chair on a two-tier octagonal swivel plinth: a navy seat with side bolsters, an armored backrest leaning back 14° with an outer shell, a headrest with an amber band, two angled side wings, dual armrests that each carry a tilted mini-console with an amber display and an amber front edge, and an angled footrest plate on two struts. |
| `bridge_helm_console` | 452 | 2.88 × 1.32 × 1.03 | prop | Wide dual-operator helm workstation on a faceted curved plan (2.88 m wide): foot plate, pedestal stem, console body and desk top. Three slanted display hoods with cyan screens and visors sit on the middle facets, a button panel sits on each end facet, and two throttle levers with cyan grips stand on slotted bases at the operator positions. |
| `bridge_holo_table` | 1136 | 2.11 × 1.67 × 2.22 | prop | Hexagonal tactical projection table, 2.11 m from corner to corner: a hex top with a raised rim and a cyan inlay, a hub column, six heavy splayed legs with foot pads at 60° steps, and six projector emitters on the rim corners with heads tilted toward the centre. A central plinth carries a spindle, a stacked pair of faceted five-point stars, an orbit ring on three spokes and two diamond-shaped satellites. |
| `bridge_comm_station` | 628 | 2.34 × 2.40 × 0.80 | prop | Upright communications and sensor desk: a slanted-front desk with a row of seven cyan sensor keys, a side storage bay with a door, vents and a handle, and a riser that carries three angled monitors (a centre screen and two wings turned 28°). An antenna mast stands at the rear right of the desk with a collar, three transceiver arms angled upward on one side, a faceted dish and a finial. |
| `bridge_tactical_pillar` | 752 | 1.15 × 3.20 × 1.15 | prop | Freestanding bridge support stanchion, 3.20 m tall: a two-tier armored octagonal base collar, a hexagonal shaft and a top collar. Three angled status screens (one large on the front face and two smaller on the flanking faces) each sit over a lamp bar. Four cable conduits with clamps run up the shaft corners. |
| `bridge_crew_seat` | 428 | 0.84 × 1.05 × 0.81 | prop | Compact low-back bridge station swivel chair: a five-spoke star base (five legs at 72° with casters), a hub and gas column, a contoured seat pan with raised side bolsters and an amber front piping, and a contoured backrest made of a centre panel and two angled wings on a support post. |
| `bridge_server_rack` | 768 | 0.91 × 2.26 × 0.95 | prop | Tall armored bridge data core cabinet: a plinth, a body with four armor ribs on each side, three louver bays (tilted slats inside frame strips), door bands with amber status lamps, an angled status bar bezel with a lamp row, and a heavy top cable trunk with three outgoing cables and clamps. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The deck plate is exactly 4.00 × 4.00 m and the viewport wall is exactly 4.00 m wide; both tile edge to edge at a 4 m pitch. Heights: viewport wall 3.60 m, tactical pillar 3.20 m, deck plate 0.20 m thick.
- Pivots: bottom centre on every piece except the deck plate, which uses floor_top (walking surface at height 0, centred). Walls and props stand on the deck surface at height 0.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: viewport wall 4m: the console face with the cyan light strips (shelf side); captain chair: the footrest side; helm console: the operator side that carries the display hoods; comm station: the slanted desk face under the monitors; tactical pillar: the face with the large screen; crew seat: the seat front with the amber piping; server rack: the louver face. The deck plate and the holo table look the same from every side. These are the raw exported frames; engine import frames are still to be measured.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one starship family (hull blue-grey, dark gunmetal, deck grey, command navy, brushed silver, display cyan, service amber).
| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `bridge_viewport_wall_4m` | pillars, body, ribs, sill, header, mullions, fascia, clamps | armor plates, skirt, lip, shelf, brackets, cable runs | glass panes, light strips | hull plate, gunmetal, cyan | hull blue-grey / dark gunmetal / display cyan |
| `bridge_deck_plate_4m` | tread panels | core, ridges | service conduit strips | deck grey, gunmetal, amber | deck grey / dark gunmetal / service amber |
| `bridge_captain_chair` | seat, backrest, headrest, upper plinth tier | lower plinth tier, column, shell, wings, armrests, footrest | headrest band, armrest edges, footrest strip, console displays | navy, silver, amber | command navy / brushed silver / service amber |
| `bridge_helm_console` | pedestal stem, console body, lever handles | foot plate, desk top, hoods, visors, lever bases | screens, buttons, lever grips and tracks | hull plate, gunmetal, cyan | hull blue-grey / dark gunmetal / display cyan |
| `bridge_holo_table` | table top, legs | hub, rim, foot pads, emitters, plinth, spindle, spokes | inlay, emitter lenses, star, ring, satellites | hull plate, gunmetal, cyan | hull blue-grey / dark gunmetal / display cyan |
| `bridge_comm_station` | desk body, storage door, bay top, collar | plinth, desk top, bay, riser, monitor frames, mast, arms, dish | monitor screens, sensor keys, bay handle, arm tips | hull plate, gunmetal, cyan | hull blue-grey / dark gunmetal / display cyan |
| `bridge_tactical_pillar` | base ring, shaft, clamps | armor collar, top collar, screen frames, lamp bars, conduits | screens, lamps | hull plate, gunmetal, cyan | hull blue-grey / dark gunmetal / display cyan |
| `bridge_crew_seat` | casters, collar, seat pan, bolsters, backrest | legs, hub, column, support post | front piping | navy, silver, amber | command navy / brushed silver / service amber |
| `bridge_server_rack` | cabinet body, door bands, cable tubes | plinth, side ribs, bay frames, slats, bezel, trunk, clamps | status lamps, bezel lamp row | hull plate, gunmetal, amber | hull blue-grey / dark gunmetal / service amber |

Texture files: `tex/mat_hull_plate_BaseColor.png`, `tex/mat_steel_dark_BaseColor.png`, `tex/mat_deck_grey_BaseColor.png`, `tex/mat_navy_command_BaseColor.png`, `tex/mat_silver_alloy_BaseColor.png`, `tex/mat_cyan_display_BaseColor.png`, `tex/mat_amber_service_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the deck plate is one solid 4 × 4 m box with its top at the walking surface; the recessed channels and tread ridges sit inside the box.
- The viewport wall uses one box over the wall body, one over the console shelf, two over the ceiling fascia (front lip and back lip) and one thin box over the back cable runs.
- The captain chair uses an octagonal hull over the plinth, one hull over the seat group and one over the footrest. The helm console uses hulls over the foot plate, stem and body, and one hull per display hood. The holo table uses a hexagonal hull for the top, one for the hub, one per leg (foot pad included), one over the hologram group and one per emitter.
- The comm station uses boxes for the desk and the bay, one hull per monitor, a thin box over the mast and one hull each over the arms and the dish. The tactical pillar uses a hull per base, shaft and top collar and one per screen. The crew seat uses a pentagonal hull over the base, one over the seat and one over the backrest. The server rack uses one box for the cabinet and one for the trunk.

## Camera occlusion fade
The viewport wall and the tactical pillar are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer, reaching 3.60 m (wall) or 3.20 m (pillar), with one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall rows the way a fade would. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. The Unity engine test is still to run on these files. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, triangles with area, coplanar parts kept apart), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling, part support, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: seven optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one command bridge layout (near wall rows hidden; everything shown with review-only props: a plain base block under the deck, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
