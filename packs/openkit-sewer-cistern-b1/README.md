# Sewer and Cistern pieces
Nine original low-poly medieval sewer pieces: four architecture modules (a tunnel wall with a blind alcove, an arched sluice culvert wall with a lowered grate, a walkway floor tile with a drainage channel and a chamfered cistern pillar) and five props (a plank footbridge, a riveted iron pipe, a sluice valve wheel, an octagonal floor drain grate and a gooseneck lantern post).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `sewer_tunnel_wall_4m` | 1884 | 4.00 × 3.46 × 0.76 | 1 cell edge | Damp dressed-stone sewer wall: six courses of ashlar in staggered running bond with paired end stones at both ends, a dark core behind the 16 mm joints and a recessed blind alcove (1.00 m wide, 0.96 m tall) with a projecting stone sill. Two iron mounting rings hang from plates on the front face, lichen patches sit on the lower courses and under the cornice, and a seventh course of heavy cornice stones projects 0.16 m along the top of the front. |
| `sewer_sluice_wall_4m` | 2528 | 4.00 × 3.10 × 0.87 | 1 cell edge | Arched drainage culvert wall: two piers of staggered ashlar frame a semicircular outfall arch 1.60 m wide. A front ring of nine wedge voussoirs with a wider keystone sits over a recessed, narrower stone ring (1.28 m wide) with stone liners down both jambs, an invert slab with a projecting apron and a dark core in the spandrels. A lowered iron grate hangs in the arch: one header bar with eleven vertical bars beneath it, pointed tips at 0.32 m. |
| `sewer_walkway_floor_4m` | 728 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m sewer floor tile: 14 heavy 0.20 m thick stone slabs in five staggered rows (the curb row runs along the channel), set over a dark core that shows in the 16 mm joints, and a recessed drainage channel 0.80 m wide and 0.12 m deep along the front edge with 3 floor slabs and lichen mounds. All joints meet as T joints on the logical stone layout of a 3 × 3 field of tiles. The top surface is at height 0. |
| `sewer_cistern_pillar` | 668 | 1.60 × 3.52 × 1.60 | prop | Heavy vault pier: a two-step chamfered plinth, a chamfered square shaft of four courses cut into half-drums (the cut turns by a quarter each course), a lichen band around the middle, a flared corbel capital in five lofted steps and a square abacus slab on top. |
| `sewer_plank_bridge` | 1948 | 3.44 × 0.64 × 1.24 | prop | Timber footbridge for a sewer channel: two heavy oak stringer beams on stone bearing pads with iron end straps, a deck of uneven oak planks laid across them (13 planks of varied width, length and height, each bolted at both stringers) and a low curb rail on each side resting on four small blocks. |
| `sewer_iron_pipe` | 1616 | 2.11 × 1.45 × 0.56 | prop | Riveted cast-iron drainage pipe: a straight run on two stone cradles with notched saddles, a flanged joint collar with bolts, a faceted 90° elbow bend rising into a vertical stub, and a bolted flange collar on top. Two rings of twelve rivets circle the run and one ring circles the stub. |
| `sewer_valve_wheel` | 1060 | 0.67 × 1.92 × 0.67 | prop | Iron sluice gate mechanism on a stone pedestal: an octagonal three-tier pedestal, a gearbox housing with a bonnet and a brass nameplate on the front, a vertical spindle with nine thread ridges, and a 6-spoke iron handwheel lying in the horizontal plane with spokes at 30, 90, 150, 210, 270 and 330 degrees around a brass hub, topped by a hex nut. |
| `sewer_drain_grate` | 948 | 1.20 × 0.14 × 1.20 | prop | Octagonal floor drain: a stone rim frame of eight wedge stones with a stepped inner ring of eight bent stones (joints staggered half a step), an iron seat ring, a dark pit floor and a cast-iron cover of eight parallel slotted bars running in one direction. Lichen mounds sit on the frame. |
| `sewer_lantern_post` | 860 | 0.67 × 2.48 × 1.26 | prop | Forged iron lamp stanchion: a two-tier octagonal stone plinth, an iron collar and square post with two collars, a curved gooseneck arm that rises and arcs 0.80 m forward, and a hanging 6-sided caged oil lantern (hex base plate, six vertical cage bars, a hex cap and a warm lamp glass). |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The walkway floor tile is exactly 4.00 × 4.00 m; the tunnel wall and the sluice wall are exactly 4.00 m wide; all three tile at a 4 m pitch. Heights: tunnel wall 3.46 m, sluice wall 3.10 m, floor tile 0.20 m thick, cistern pillar 3.52 m.
- Pivots: bottom centre on every piece except the walkway floor tile, which uses floor_top (walking surface at height 0, centred). Walls, pillars and props stand on the floor surface at height 0. The pivot of each piece is the centre of its bounding box on the ground plane.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: tunnel wall 4m: the face with the alcove, the iron rings and the projecting cornice; sluice wall 4m: the face with the full-depth front voussoir ring and the apron; walkway floor 4m: the edge with the recessed channel; valve wheel: the side of the brass nameplate; lantern post: the side the gooseneck arm reaches toward; cistern pillar: the side where the lichen band is thickest. The plank bridge, the iron pipe and the drain grate look alike from both sides. These are the raw exported frames; the engine import frame is still to be measured.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one sewer family (damp stone, dark wet stone, dark cast iron, lichen green, heavy oak, rust orange, warm brass, warm lamp glow).
| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `sewer_tunnel_wall_4m` | ashlar stones, cornice stones, alcove sill | dark core, iron plates, pins and rings | lichen patches | stone_damp, iron_dark, lichen_green | damp stone / dark iron / lichen green |
| `sewer_sluice_wall_4m` | ashlar stones, voussoirs, liners, invert slab | dark core, grate header and bars | lichen patches | stone_damp, iron_dark, lichen_green | damp stone / dark iron / lichen green |
| `sewer_walkway_floor_4m` | walkway slabs, curb stones, channel slabs | dark core | lichen mounds in the channel | stone_damp, iron_dark, lichen_green | damp stone / dark iron / lichen green |
| `sewer_cistern_pillar` | shaft half-drums | plinth steps, capital, abacus | lichen band | stone_damp, stone_dark, lichen_green | damp stone / dark wet stone / lichen green |
| `sewer_plank_bridge` | oak stringers, deck planks, curb rails and blocks | iron end straps, bolt heads | stone bearing pads | oak_timber, iron_dark, stone_damp | heavy oak / dark iron / damp stone |
| `sewer_iron_pipe` | iron pipe run, elbow and stub | stone cradles | rust flange collars, bolts and rivets | iron_dark, stone_damp, rust_orange | dark iron / damp stone / rust orange |
| `sewer_valve_wheel` | stone pedestal | iron gearbox, bonnet, spindle, rim, spokes, nut | brass nameplate and hub | stone_damp, iron_dark, brass_warm | damp stone / dark iron / warm brass |
| `sewer_drain_grate` | stone rim frame | iron seat ring, slotted bars, pit floor | lichen mounds | stone_damp, iron_dark, lichen_green | damp stone / dark iron / lichen green |
| `sewer_lantern_post` | stone plinth | iron post, arm, ring, cage bars, base plate, cap | warm lamp glass | stone_damp, iron_dark, lamp_glow | damp stone / dark iron / warm lamp glow |

Texture files: `tex/mat_stone_damp_BaseColor.png`, `tex/mat_stone_dark_BaseColor.png`, `tex/mat_iron_dark_BaseColor.png`, `tex/mat_lichen_green_BaseColor.png`, `tex/mat_oak_timber_BaseColor.png`, `tex/mat_rust_orange_BaseColor.png`, `tex/mat_brass_warm_BaseColor.png`, `tex/mat_lamp_glow_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the walkway floor tile is one solid 4 × 4 m box with its top at the walking surface; the recessed channel and the joints are covered by the collider top.
- The tunnel wall uses one box for the wall body (the blind alcove is covered) and one box over the cornice ledge.
- The sluice wall uses boxes for the piers and the stepped haunches of the arch, one box over the crown, one over the grate header with its vertical bars (the arch mouth is closed by the grate) and one over the invert slab with its apron.
- The pillar uses three convex hulls (plinth, shaft, capital). The bridge uses a box per stringer, per bearing pad and per curb rail and one box over the deck. The pipe uses a box per cradle and convex shells over the run, the elbow and the stub. The valve wheel uses a hull over the pedestal, boxes over the gearbox and the spindle and a flat hull over the handwheel. The drain grate is one convex shell over the rim frame. The lantern post uses a hull over the plinth, a box over the post, a box over the bounding volume of the arm and a box over the lantern.

## Camera occlusion fade
The tunnel wall, the sluice wall and the cistern pillar are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer, all geometry at or below 3.46 m (tunnel wall), 3.10 m (sluice wall) or 3.52 m (pillar), and one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall row and the near side wall the way a fade would. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. Unity engine verification is pending for these files. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, intact triangles and coplanar faces separated between parts), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling with all neighbouring triangles separate, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: eight optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one sewer and cistern layout (near walls hidden; everything shown with review-only props: earth blocks under the floors, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
