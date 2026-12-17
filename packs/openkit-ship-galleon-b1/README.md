# Ship Deck & Galleon pieces
Nine original low-poly galleon pieces: two modules (a bulwark wall with a gunport and a planked deck tile) and seven props (a helm wheel, a deck cannon, a capstan, a mast base with a fife rail, a cargo hatch, a ship's bell frame and a sea chest).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `ship_bulwark_wall_4m` | 928 | 4.00 × 1.44 × 0.44 | 1 cell edge | Wooden galleon bulwark module, 4.00 m wide and 1.44 m tall, with the deck side as the front: a planked wall body around a recessed square gunport shutter, a four-part gunport frame (sill, two jambs and lintel), two full vertical hull ribs, half-width edge ribs that join neighbouring modules into one rib, a foot skirt, two horizontal wales on the outer face and a rounded cap rail along the top. The shutter carries two horizontal iron straps and a pull ring. Four iron ringbolts with hanging rings sit on the deck-side face. |
| `ship_deck_floor_4m` | 852 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m oak ship-deck tile, 0.20 m thick with its top at height 0: 16 longitudinal plank courses of 0.25 m with chamfered edges, laid over a dark pitch core with a pitch seam along every course. Seven butt-joint patterns alternate from course to course, so all plank butt joints on the layout of a 3 × 3 field of tiles meet the neighbouring course seam as T joints. |
| `ship_helm_wheel` | 1572 | 1.55 × 1.59 × 0.78 | prop | Helm steering stand: an oak deck plinth, a heavy timber stanchion with two triangular knees and a dark bearing block, a spindle that carries a 12-sided drum with flanges behind the stanchion and an 8-spoke ship's wheel in front of it. The wheel has a 24-sided rim, a hub with a brass cap and eight spokes set at 22.5° offsets, each ending in a turned rim handle. Beside the wheel stands a binnacle pedestal with two brass bands that carries a brass compass hood with a dark sight slot. |
| `ship_deck_cannon` | 1668 | 0.97 × 0.88 × 1.60 | prop | Naval cannon, 1.60 m long: a 12-sided cast-iron barrel with a cascabel knob, four wrought-iron reinforcing rings and a flared muzzle with a bore, mounted on a stepped oak truck carriage (two stepped cheeks, a bed, a front transom, a quoin wedge and two axletrees) with four solid 12-sided wooden truck wheels. Iron cap squares cover the trunnions; iron eyebolts sit on the cheeks and an iron pull ring on the front transom. |
| `ship_capstan` | 1676 | 2.60 × 1.06 × 2.28 | prop | Anchor capstan with six projecting wooden bars at 60° steps: a toothed iron deck pawl ring with 16 ratchet teeth, an octagonal oak drum with base, waist and head, three iron hoops and five hemp hawser turns wound around the waist. A hawser tail runs from the lowest turn over the deck toward the front. |
| `ship_mast_base` | 2280 | 1.55 × 3.00 × 1.56 | prop | Lower mast section, 3.00 m tall: a tapered 16-sided oak mast with three dark bands rises through a pinwheel partner collar of four beams and a conical mast coat. An octagonal fife rail on eight posts surrounds it and holds twelve wooden belaying pins; coiled rigging lines hang from three front pins and lie on the partners. |
| `ship_cargo_hatch` | 752 | 1.66 × 0.34 × 1.21 | prop | Raised oak deck hatch, 0.34 m tall: a coaming of four oak beams in a pinwheel with a cap rail, a dark hold floor, seven recessed ventilation slats that all run in one direction, and four iron lifting rings (two on the front coaming and one on each end). |
| `ship_bell_belfry` | 692 | 1.24 × 2.12 × 0.64 | prop | Ship's bell frame, 2.12 m tall: two oak posts on sills with front and back knees, brass plates on the post fronts, a curved timber canopy arch, a tarred yoke beam and a suspended cast-brass bell with a hanging clapper and a tarred lanyard that ends in a knot. |
| `ship_sea_chest` | 1276 | 1.21 × 1.02 × 0.55 | prop | Sailor's sea chest on a runner frame: an oak body with a curved lid, four vertical iron straps over the lid and body, a brass lock plate with a keyhole and rope end handles on iron eye plates. On top rest a hemp rope coil of three rings and a lantern with a tan glass, a dark cap and a bale ring. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The deck tile is exactly 4.00 × 4.00 m and the bulwark wall is exactly 4.00 m wide; both tile edge to edge at a 4 m pitch. Heights: bulwark wall 1.44 m, mast base 3.00 m, deck tile 0.20 m thick.
- Pivots: bottom centre on every piece except the deck tile, which uses floor_top (walking surface at height 0, centred). Walls and props stand on the deck surface at height 0.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: bulwark wall 4m: the deck side with the ribs and the gunport frame; helm wheel: the wheel side with the brass hub cap; deck cannon: the muzzle end; capstan: the side where the hawser tail runs out; mast base: the side with the hanging rope coils; cargo hatch: the side with two lifting rings; bell belfry: the side with the brass post plates and the lanyard; sea chest: the lock plate side. The deck tile looks the same from every side. These are the raw exported frames; engine import frames are still to be measured.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one galleon family (oak brown, deck oak, dark tarred timber, pitch black, cast-iron grey, wrought-iron grey, cast brass, hemp, tarred rope brown).
| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `ship_bulwark_wall_4m` | wall body pieces, shutter | gunport frame, ribs, skirt, wales, cap rail | shutter straps and pull ring, ringbolts and rings | oak timber, dark timber, cast iron | oak brown / dark timber / cast-iron grey |
| `ship_deck_floor_4m` | plank courses | pitch core and seams | this piece uses two slots | deck oak, pitch black | deck oak / pitch black |
| `ship_helm_wheel` | plinth, stanchion, knees, wheel rim, spokes and hub, binnacle pedestal | bearing block, spindle, drum, cap plate, sight slot | hub cap, stanchion plate, binnacle bands and hood | oak timber, dark timber, brass | oak brown / dark timber / cast brass |
| `ship_deck_cannon` | carriage, wheels | barrel, trunnion pin | reinforcing rings, cap squares, axle caps, eyebolts, pull ring | oak timber, cast iron, wrought iron | oak brown / cast-iron grey / wrought-iron grey |
| `ship_capstan` | drum, capstan bars | pawl ring, teeth, hoops | hawser turns and tail | oak timber, cast iron, hemp | oak brown / cast-iron grey / hemp |
| `ship_mast_base` | mast, fife rail, belaying pins | mast bands, partner beams, mast coat, rail posts | coiled rigging lines | oak timber, dark timber, hemp | oak brown / dark timber / hemp |
| `ship_cargo_hatch` | coaming, slats | cap rail, hold floor | lifting rings and staples | oak timber, dark timber, cast iron | oak brown / dark timber / cast-iron grey |
| `ship_bell_belfry` | posts, sills, knees, arch | yoke, clapper, lanyard | bell, post plates | oak timber, tarred rope, brass | oak brown / tarred brown-black / cast brass |
| `ship_sea_chest` | body, lid | runner frame, straps, keyhole, eye plates, lantern base and cap | lock plate, rope handles, lantern glass, rope coil | oak timber, cast iron, brass and hemp tan | oak brown / cast-iron grey / brass and hemp tan |

Texture files: `tex/mat_oak_timber_BaseColor.png`, `tex/mat_deck_oak_BaseColor.png`, `tex/mat_dark_timber_BaseColor.png`, `tex/mat_pitch_black_BaseColor.png`, `tex/mat_cast_iron_BaseColor.png`, `tex/mat_wrought_iron_BaseColor.png`, `tex/mat_brass_cast_BaseColor.png`, `tex/mat_hemp_rope_BaseColor.png`, `tex/mat_tarred_rope_BaseColor.png`, `tex/mat_brass_hemp_tan_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the deck tile is one solid 4 × 4 m box with its top at the walking surface; the plank courses and pitch seams sit inside the box.
- The bulwark wall uses one box over the wall body with its ribs and one over the cap rail. The helm wheel uses boxes over the plinth, the stanchion and the binnacle pedestal, hulls over the drum and over the wheel, and a lathe hull over the compass hood.
- The cannon uses one box over the carriage and wheels, one over the stepped cheeks and one hull over the barrel. The capstan uses a hull over the pawl ring, a hull over the drum and one hull per bar. The mast base uses a box over the partners, a hull over the mast and one hull per side of the octagonal fife rail.
- The cargo hatch uses four boxes over the coaming sides and one over the slatted cover. The bell frame uses one box per post with its sill, one hull over the arch and one lathe hull over the bell. The sea chest uses a box over the body, a hull over the lid, lathe hulls over the lantern and the rope coil, and one box per rope handle.

## Camera occlusion fade
The bulwark wall and the mast base are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer, reaching 1.44 m (wall) or 3.00 m (mast base), with one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall rows the way a fade would hide them. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. The Unity engine test is still to run on these files. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, triangles with area, coplanar parts kept apart), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling, part support, a measured plank-joint check on the deck tile, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: ten optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one ship deck layout (near wall rows hidden; everything shown with review-only props: a plain base block under the deck, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
