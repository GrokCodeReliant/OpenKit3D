# Wizard Observatory and Sanctum pieces
Nine original low-poly pieces for an arcane observatory and spell sanctum: two modules (a stone arch wall and a flagstone floor tile) and seven props (a brass telescope, an astrolabe stand, a chart table, a crystal pillar, a codex stand, a tome chest and a scrying basin).

| Asset | Tris | Size m (width × height × depth) | Footprint | What it is |
|---|---:|---|---|---|
| `arcane_arch_wall_4m` | 1188 | 4.00 × 4.00 × 1.07 | 1 cell edge | Stone arch wall module, 4.00 m wide and 4.00 m tall (1.07 m deep with its piers): a slate core faced with ashlar blocks in staggered courses on both sides, a tall lancet window with a stone surround on each face and one brass glazing bar, a brass trim band, a recessed wall shelf with a brass edge on two corbels, and a stepped buttress pier at each end. The piers are half width, so two neighbouring modules form one full pier. A coping stone runs along the top. Every joint in the masonry meets as a T or an L. |
| `arcane_tile_floor_4m` | 612 | 4.00 × 0.20 × 4.00 | 1 cell | Walkable 4 × 4 m flagstone tile, 0.20 m thick with its top at height 0: ten slate and stone slabs in four staggered running-bond rows over a mortar bed, with four hexagonal brass medallions (two large, two small) raised 12 mm above the slabs. Rows alternate between joints at the tile edge and joints inside the tile, so every joint on the layout of a 3 × 3 field of tiles meets as a T joint. |
| `arcane_brass_telescope` | 948 | 1.91 × 2.92 × 1.65 | prop | Brass refractor telescope on an equatorial mount, 2.92 m tall: a tripod of three splayed legs at 120° with brass collars and iron foot pads, a hexagonal hub and column, a tilted polar housing and declination shaft with a cylindrical counterweight, a saddle-mounted brass tube with dew shield, focuser and eyepiece, a glass objective lens in the Accent slot, and a finder scope on two bracket posts. |
| `arcane_astrolabe_stand` | 1336 | 1.07 × 2.42 × 1.07 | prop | Armillary astrolabe on an octagonal stone pedestal, 2.42 m tall: a stepped plinth, a tapering shaft with a brass plaque on the front facet, a graduated brass dial with a pointer needle and hub boss, and a stem that carries a tilted polar rod with a central globe, two finials and four nested bronze rings of different radii. Each ring leans at its own oblique angle and is held on three spokes at 120°. |
| `arcane_chart_table` | 1224 | 2.32 × 1.54 × 2.01 | prop | Hexagonal star-chart table: a timber hexagon top, a carved apron with raised panels and brass dentils on the front faces, six splayed legs with foot pads, an unrolled parchment chart with rolled ends and a dark border turned 10° on the top, a pair of brass dividers standing on the chart, and a small globe on a turned stand with a tilted axle ring. |
| `arcane_crystal_pillar` | 684 | 1.40 × 3.45 × 1.21 | prop | Stepped hexagonal focus pillar, 3.45 m tall: three steps, a tapering shaft with two brass bands and two rows of six raised panels, a flared cradle plate, six brass two-part claws curving inward, and a faceted amethyst crystal cluster made of one tall central crystal and six leaning shards. |
| `arcane_codex_stand` | 580 | 1.68 × 1.67 × 1.03 | prop | Timber lectern with a candle holder: a three-footed base (feet at 120° with brass shoes), a hexagonal hub, a turned column with a brass collar, a reading board sloped at 28° with a brass-edged front lip, a thick open grimoire (two covers, a spine, two page blocks, brass corner clasps), and a tall brass taper candle holder with a candle that stands beside the lectern. |
| `arcane_tome_chest` | 620 | 1.50 × 0.84 × 0.77 | prop | Arched-lid tome chest: an iron-shod plinth, a timber body, an arched lid with iron straps, four L-shaped brass corner clasps, a brass hasp plate with an iron padlock and shackle, and a side ledge on two corbels that carries three stacked leather tomes with brass clasps. |
| `arcane_scrying_basin` | 620 | 1.93 × 1.31 × 1.93 | prop | Scrying basin, 1.93 m wide: a stepped octagonal plinth, an eight-fluted tapering shaft, a wide shallow octagonal bowl with a thick rim, a bronze trim ring with eight brass studs, and a flat indigo water surface in the Accent slot. |

## Conventions
- 1 unit = 1 metre. Grid: 4 m cells. The floor tile is exactly 4.00 × 4.00 m and the arch wall is exactly 4.00 m wide; both tile edge to edge at a 4 m pitch. Heights: arch wall 4.00 m, crystal pillar 3.45 m, telescope 2.92 m, floor tile 0.20 m thick.
- Pivots: bottom centre on every piece except the floor tile, which uses floor_top (walking surface at height 0, centred). Walls and props stand on the floor surface at height 0.
- Facing: the front of each one-sided piece faces +Z in the GLB files and −Z in the raw FBX files (both Y-up). Front means: arch wall 4m: the shelf side with the brass band and the buttress piers; brass telescope: the objective-lens end of the tube; astrolabe stand: the side with the brass plaque and the pointer tip; chart table: the side with the brass dentils and the dividers; codex stand: the reading side with the brass-edged lip; tome chest: the padlock side. The tile floor 4m, crystal pillar, scrying basin are balanced around their centre (medallions in point-symmetric pairs on the tile, a six-fold repeat on the pillar and an eight-fold repeat on the basin), so any facing suits them. These are the raw exported frames; engine import frames are still to be measured.
- Flat-shaded closed meshes, one mesh object per file. Each model uses at most 3 material slots, named `Primary`, `Secondary` and `Accent`. Materials are flat colours (FBX path_mode STRIP).
- UVs use a 1 m cube projection, so the optional `tex/` albedos tile at 1 m on every face.
- Vertex positions are on a 0.1 mm grid.
- Every piece is a static mesh.

## Colour slots
Each model names its own slot colours; the palette is one arcane family (pale stone, blue slate, aged bronze, bright brass, dark walnut, parchment, dark iron, lens glass, amethyst, indigo).

| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` | Slot colours (Primary / Secondary / Accent) |
|---|---|---|---|---|---|
| `arcane_arch_wall_4m` | ashlar blocks, window surrounds, buttress piers | core wall, glazing, coping, shelf board, corbels | glazing bar, trim band, shelf edge, pier plaques | pale stone, blue slate, bright brass | pale stone / blue slate / bright brass |
| `arcane_tile_floor_4m` | slate slabs | stone slabs, mortar bed | hexagonal medallions | blue slate, pale stone, bright brass | blue slate / pale stone / bright brass |
| `arcane_brass_telescope` | tube, dew shield, polar housing, yoke head, finder tube, leg collars, hub cap | tripod legs, foot pads, hub, column, counterweight, saddle, tube rings, focuser, bracket posts | objective lens, finder lens | bright brass, dark iron, lens glass | bright brass / dark iron / lens glass blue |
| `arcane_astrolabe_stand` | octagonal pedestal | stem, nested rings, spokes | plaque, dial, needle, hub, polar rod, finials, central globe | pale stone, aged bronze, bright brass | pale stone / aged bronze / bright brass |
| `arcane_chart_table` | top, apron, panels, legs, chart border, globe stand and axle ring | parchment chart and rolls, globe | front dentils, dividers | dark walnut, parchment, bright brass | dark walnut / parchment / bright brass |
| `arcane_crystal_pillar` | steps, shaft, raised panels, cradle plate | brass bands, claws | crystal cluster | pale stone, aged bronze, amethyst crystal | pale stone / aged bronze / amethyst |
| `arcane_codex_stand` | feet, hub, column, board, grimoire covers and spine | grimoire page blocks, candle | foot shoes, column collar, board lip, grimoire clasps, candle holder, flame tip | dark walnut, parchment, bright brass | dark walnut / parchment / bright brass |
| `arcane_tome_chest` | body, lid, ledge, two tomes | plinth, straps, padlock, corbels, ledge lip, one tome | corner clasps, hasp plate, tome clasps | dark walnut, dark iron, bright brass | dark walnut / dark iron / bright brass |
| `arcane_scrying_basin` | plinth, fluted shaft, bowl | trim ring, rim studs | water surface | pale stone, aged bronze, indigo water | pale stone / aged bronze / indigo |

Texture files: `tex/mat_stone_pale_BaseColor.png`, `tex/mat_slate_blue_BaseColor.png`, `tex/mat_bronze_aged_BaseColor.png`, `tex/mat_brass_bright_BaseColor.png`, `tex/mat_walnut_dark_BaseColor.png`, `tex/mat_parchment_BaseColor.png`, `tex/mat_iron_dark_BaseColor.png`, `tex/mat_lens_glass_BaseColor.png`, `tex/mat_amethyst_crystal_BaseColor.png`, `tex/mat_indigo_water_BaseColor.png` (512 × 512, tileable, soft mottled noise).

## Import
Import `glb/<asset>.glb` or `fbx/<asset>.fbx` at scale factor 1. The two formats carry the same geometry; the FBX copy is turned 180° about the vertical axis relative to the GLB copy (see Conventions). Import settings for any particular engine are still to be tested.

## Collision
Collider specs are numbers in `MANIFEST.json` (`assets[].collider`, glTF axes: x right, y up, z toward the GLB front, metres, same pivot as the mesh).
- Walkable piece: the floor tile is one solid 4 × 4 m box with its top at the walking surface; the slabs, mortar lanes and medallions sit inside the box.
- The arch wall uses one box over the wall body and one box over each half buttress pier (the pier box covers the stepped pier and its brass plaque).
- The telescope uses a hull per tripod leg (foot pad included), one over the hub and column, one over the polar housing, declination shaft and counterweight, one over the tube with dew shield and eyepiece, and one over the finder. The astrolabe stand uses one hull over the pedestal and dial and one over the armillary sphere and rod.
- The chart table uses a hexagonal hull for the top, one for the apron, one per leg, one over the chart, one over the dividers and one over the globe. The crystal pillar uses one hull over the steps, shaft and plate and one over the claws and crystals.
- The codex stand uses a hull over the feet and hub, one over the column, board and grimoire, and one over the candle holder. The tome chest uses a box for the plinth and body, one hull over the lid, one over the hasp and padlock and one over the side ledge and tomes. The scrying basin uses one hull over the plinth and shaft and one over the bowl.

## Camera occlusion fade
The arch wall and the crystal pillar are tagged for camera occlusion fade: each is a single opaque mesh with three slots or fewer, reaching 4.00 m (wall) or 3.45 m (pillar), with one collider set, so a camera fade can drive one renderer per piece. The layout preview hides the near wall rows and the near pillar the way a fade would. A fade shader is still to be tested on them.

## Engine status
3D ENGINE HOLD. The Unity engine test is still to run on these files. Local checks passed: GLB and FBX re-import in Blender, an independent GLB binary parse (closed meshes, outward parts, triangles with area, coplanar parts kept apart), raw FBX vertex and transform read-back, triangle budgets, slot count, UVs, pivots, 4 m tiling, part support, an FBX string scan and a privacy scan. See `VALIDATION.json`.

## Contents
- `glb/`: the nine models as binary glTF.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: ten optional slot albedos.
- `CONTACT_SHEET.png`: preview of the nine assets with names, triangle counts, slot counts and sizes, and three views of one observatory layout (near wall rows hidden; everything shown with review-only props: a plain base block under the floor, a lower ground plane and a 1.8 m reference pole; and the collider specs).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider specs. `VALIDATION.json`: engine status and local check results. `SHA256SUMS`: hashes for `sha256sum -c`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome and optional.
