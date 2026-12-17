# Harbor and Dockyard pieces (openkit-harbor-dock-b1)
Nine original low-poly pieces for a medieval harbor: a 4 m timber pier tile, a dock stair, a 4 m dressed-stone seawall segment, a mooring bollard, a cargo davit, a clinker rowboat, stacked crates, a barrel rack, and a dockside lantern post. Every piece ships as both GLB and FBX.

| Asset | Tris | Slots | Size m (width × height × depth) | Pivot | What it is |
|---|---:|---:|---|---|---|
| `harbor_dock_deck_4m` | 2792 | 3 | 4.00 × 2.00 × 4.00 | bottom centre | Modular 4 × 4 m timber pier tile: sixteen planks with iron spike heads on four joists, two headers, and four iron-banded round pilings with one diagonal brace on each side. Walking top at 2.00 m. |
| `harbor_dock_stairs` | 1396 | 3 | 2.00 × 3.03 × 4.00 | bottom centre | Ten-step timber dock stair, 2 m wide and 4 m long: sawtooth side stringers, two boards per tread, a top landing at 2.00 m, corner posts and a sloped handrail on each side, iron caps and bolt plates. Rise 0.20 m, going 0.40 m. |
| `harbor_seawall_4m` | 1736 | 3 | 4.00 × 2.00 × 0.80 | bottom centre | Modular 4 m dressed-stone seawall segment, 2.00 m high and 0.80 m thick: five battered courses in running bond (the lower two in darker wet stone), four coping stones, and an iron mooring ring on a staple plate. |
| `harbor_mooring_bollard` | 1876 | 3 | 0.96 × 1.06 × 0.96 | axis base | Thick timber piling bollard with a domed iron cap, an iron band, a hemp rope loop round the neck, and a two-layer rope coil on the ground with the tail running up to the loop. |
| `harbor_cargo_davit` | 1480 | 3 | 1.15 × 3.51 × 2.83 | axis base | Timber swing davit: octagonal pad, square mast with three raking struts, a one-sided jib with a knee brace and iron bands, a hand winch with rope turns and crank, a pulley block, a rope fall to an iron ring and hook, and a small slatted crate slung from the hook. |
| `harbor_rowboat_skiff` | 2380 | 3 | 1.35 × 0.88 × 3.75 | bottom centre | Clinker-planked timber skiff, 3.75 m long: five lapped strakes a side, keel and stem, a square transom, gunwale rails, three thwarts, iron oarlocks and bow eye, and a pair of oars shipped along the sides. |
| `harbor_cargo_crates` | 1048 | 3 | 1.16 × 1.44 × 0.91 | bottom centre | Two staggered slatted shipping crates (1.00 m and 0.74 m), the smaller resting on the larger: horizontal slats, corner battens, rim battens, lid boards and iron corner caps. |
| `harbor_barrel_rack` | 1888 | 3 | 1.41 × 0.81 × 0.96 | bottom centre | Two iron-hooped oak barrels lying side by side in two cradled chocks on a pair of ground sills. |
| `harbor_lantern_post` | 692 | 3 | 0.34 × 3.00 × 0.96 | axis base | Dockside timber post on a foot block with an iron foot strap and cap, a straight iron arm with a curved brace, and a hanging hexagonal iron-caged lantern with amber glass. |

## Conventions
- 1 unit = 1 metre, Y up. Base of every piece at y = 0 (the floor or water-line contact).
- Snap grid: 4 m. The deck tile is exactly 4.00 × 4.00 m in plan, the seawall exactly 4.00 m wide, and the stair exactly 2.00 × 4.00 m (half a cell wide). Deck walking top, stair landing and seawall top are all at 2.00 m, so the three line up; deck planks sit 1.5 to 5.5 mm under 2.00 m for a little unevenness, and the deck collider top is exactly 2.00 m.
- Pivots: bottom centre of the bounds on the deck, stair, seawall, skiff, crates and barrel rack. Axis base on the bollard, the davit and the lantern post: the mast or post axis is at x = z = 0, so they rotate about it; the davit jib reaches 2.26 m and the lantern hangs 0.62 m out from that axis.
- Facing, GLB (`glb/`, Y-up): the front of each piece faces +Z. Facing, raw FBX (`fbx/`, Y-up): the same front is written at −Z (the FBX mesh is the GLB mesh turned 180° about Y). Per piece: `harbor_dock_deck_4m`: no one-sided front (all four sides are framed alike); `harbor_dock_stairs`: bottom step toward the front, top landing at the back; `harbor_seawall_4m`: dressed face and mooring ring toward the front; flat face at the back; `harbor_mooring_bollard`: round; the rope tail runs toward the front; `harbor_cargo_davit`: jib, block and hook reach toward the front; `harbor_rowboat_skiff`: bow toward the front, transom at the back; `harbor_cargo_crates`: no one-sided front; `harbor_barrel_rack`: barrel axes run front to back; `harbor_lantern_post`: arm and lantern toward the front.
- Flat-shaded closed meshes, one mesh per file, at most 3 material slots per mesh (`Primary`, `Secondary`, `Accent`). The files carry slot colours only (no embedded or linked images; FBX path_mode STRIP). UVs are cube-projected at 1 m, so the optional `tex/` albedos tile at about 1 m.
- Static meshes only. Nothing is rigged or animated; the davit jib and the hook are part of the single davit mesh.
- Camera-fade use: each piece is one mesh with closed shells and up to three opaque slots, so a fade material can be swapped in per slot. No fade shader has been tested on these files.

## Colour slots
| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` |
|---|---|---|---|---|
| `harbor_dock_deck_4m` | dock timber planks | wet timber: two planks, joists, headers, pilings, braces | iron spikes, bolt plates, piling bands | dock_timber, wet_timber, iron |
| `harbor_dock_stairs` | tread boards and handrails | wet timber stringers, posts, landing header | iron caps and bolt plates | dock_timber, wet_timber, iron |
| `harbor_seawall_4m` | dressed stone courses and coping | wet stone: lower courses, core, back face | iron ring and staple plate | stone, wet_stone, iron |
| `harbor_mooring_bollard` | timber piling | hemp rope | iron cap and band | dock_timber, rope, iron |
| `harbor_cargo_davit` | timber pad, mast, struts, jib, block, winch, slung crate | iron collars, bands, sheave, crank, ring, hook | hemp rope | dock_timber, iron, rope |
| `harbor_rowboat_skiff` | hull strakes and oars | wet timber keel, stem, transom, gunwales, thwarts, grips | iron oarlocks and bow eye | dock_timber, wet_timber, iron |
| `harbor_cargo_crates` | slats and battens | dark inner core and lid boards | iron corner caps | dock_timber, wet_timber, iron |
| `harbor_barrel_rack` | oak staves | wet timber heads, chocks, sills | iron hoops | oak, wet_timber, iron |
| `harbor_lantern_post` | timber post and foot block | iron strap, cap, arm, brace, lantern cage | amber lantern glass | dock_timber, iron, lantern_glass |

Texture files: `tex/mat_dock_timber_BaseColor.png`, `tex/mat_iron_BaseColor.png`, `tex/mat_lantern_glass_BaseColor.png`, `tex/mat_oak_BaseColor.png`, `tex/mat_rope_BaseColor.png`, `tex/mat_stone_BaseColor.png`, `tex/mat_wet_stone_BaseColor.png`, `tex/mat_wet_timber_BaseColor.png`. They are seamless 512 × 512 procedural albedos (weathered timber, wet timber, oak, iron, hemp rope, dressed stone, wet stone, amber glass).

## Colliders
Suggested collider shapes for every piece are listed in `MANIFEST.json` under each asset's `colliders`, in GLB axes (x right, y up, z front), metres. Box shells give centre and size; convex shells give their bounds and a short description. The deck has one solid box over the whole 4 × 4 m tile from 1.56 m to the 2.00 m walking top, plus one box per piling; the stair has one convex ramp under all ten steps up to the 2.00 m landing, plus one convex shell per side for the stringer, posts and handrail; the seawall is one solid 4.00 × 2.00 × 0.80 m box.

## Import
GLB: import `glb/<asset>.glb` at scale 1. FBX: import `fbx/<asset>.fbx` at scale 1; the FBX unit is set so that 1 unit = 1 m. Importer axis settings vary between engines and versions, so check facing against the Conventions section after import.

## Engine status
3D ENGINE HOLD. These files have not been through an engine test yet. Local checks on the exported files passed: Blender round-trip import of every GLB and FBX (tri counts, material slots, bounds, base at y = 0, grid widths, closed shells), an independent binary parse of every GLB, a raw read of every FBX vertex array (frame and facing), and a file-list and privacy scan of the pack folder. Behaviour in any game engine, under engine lighting, with colliders built in an engine, or with a camera-fade shader has not been checked.

## Contents
- `glb/`: the nine models as GLB.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: 8 optional tiling slot albedos.
- `CONTACT_SHEET.png`: preview of the nine pieces with names and tri counts, plus a harbor layout built from them (three seawall segments, three deck tiles, the stair and the props; the water, sea-bed and quay planes in that view are preview dressing).
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider shapes. `SHA256SUMS`: hashes for `sha256sum -c`. `CREDITS.md`, `LICENSE`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
