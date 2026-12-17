# Alchemy and Apothecary Workshop (openkit-alchemy-lab-b1)
Nine original low-poly pieces for a medieval-fantasy alchemy workshop: a distillation bench, a potion shelf, a mortar table, a cauldron on a tripod, a herb drying rack, a tome lectern, an ingredient cabinet, a crystal reagent stand, and a modular 4 m laboratory wall. Every piece ships as both GLB and FBX.

| Asset | Tris | Slots | Size m (width × height × depth) | Pivot | What it is |
|---|---:|---:|---|---|---|
| `alchemy_distill_bench` | 2288 | 3 | 1.60 × 1.59 × 0.80 | bottom centre | Heavy timber worktable (top at 0.88 m) with aprons, stretchers and a lower shelf. On top: a brass brazier under a brass boiler and still head, a beak pipe to a brass condenser tub wrapped in a two-and-a-half-turn coil, an outlet pipe to a round-bottom receiving flask on a brass ring, a tall-necked corked flask, and a brass rack of three corked vials. Two corked bottles and a brass pot sit on the lower shelf. |
| `alchemy_potion_shelf` | 2456 | 3 | 1.28 × 2.25 × 0.41 | bottom centre | Tall open apothecary rack: two uprights on feet, plank back, four shelves with front gallery rails, a top board and an arched crest board. Holds twenty-four bottles, jars and vial groups of six kinds (tall and squat faceted bottles, round flasks, groups of three corked vials, large and small stoneware jars), with two more jars on the top board. |
| `alchemy_mortar_table` | 1548 | 3 | 0.80 × 1.12 × 0.55 | bottom centre | Compact preparation table (top at 0.77 m) on four turned legs with aprons, stretchers and a lower shelf. On top: a carved stone mortar with its pestle, a brass balance with two hanging pans, three brass weights and three small stone bowls. A stone jar and a brass bowl sit on the lower shelf. |
| `alchemy_cauldron_tripod` | 2072 | 3 | 1.51 × 1.81 × 1.35 | bottom centre | Cast-iron cauldron with a brewing emerald surface and bubbles, hung by a bail handle from an S-hook and a seven-link chain under the apex cap of a three-legged iron tripod. Below: a ring of ten hearth stones round a heap of charcoal lumps and emerald embers. |
| `alchemy_herb_rack` | 2468 | 3 | 1.40 × 1.80 × 0.59 | bottom centre | Freestanding timber drying frame, 1.40 m wide: two end frames on foot sleds, two hanging poles and a ridge pole, ten twine-tied herb bundles hanging from the poles, and a rimmed lower tray with four leafy sprigs laid out to dry. |
| `alchemy_tome_lectern` | 808 | 3 | 0.66 × 1.19 × 0.55 | bottom centre | Timber reading lectern on a plinth: side panels, a sloped desk with a book ledge, a front rail and a lower shelf. An open leather-bound grimoire with curved page blocks and a ribbon lies on the desk; a leather scroll case, a tied scroll and two closed books sit on the lower shelf, and three more scrolls lie on the floor board. |
| `alchemy_ingredient_cabinet` | 2216 | 3 | 1.20 × 1.59 × 0.50 | bottom centre | Apothecary drawer chest: fourteen drawers in four staggered rows, each with a brass knob and a brass label plate, a counter board, three upper cubbies with six stoneware jars (lidded and banded), a top, a cornice with brass corner straps, and a plinth. |
| `alchemy_reagent_stand` | 1144 | 3 | 0.60 × 1.48 × 0.60 | bottom centre | Carved stone display pedestal: stepped base, eight-sided column with two brass bands and a flared capital, and a brass tray. A five-crystal cluster stands in a raised brass cup with three claws; two smaller clusters on rock lumps are held by two-prong brass clamps. |
| `alchemy_lab_wall_4m` | 2296 | 3 | 4.00 × 3.20 × 0.68 | wall back | Modular dressed-stone laboratory wall, 4.00 m wide and 3.20 m high: a dark-stone plinth course, staggered ashlar courses, a recessed round-arched alcove (1.20 m wide, 0.80 to 2.20 m) with seven voussoirs, a proud keystone, a stone sill and a small timber shelf, and a full-width timber header beam carrying a 3.70 m shelf on four brackets. |

## Conventions
- 1 unit = 1 metre, Y up. Base of every piece at y = 0 (floor contact).
- Tri budgets: props at most 2,500 tris, the wall at most 3,500. At most 3 material slots per mesh (`Primary`, `Secondary`, `Accent`).
- Wall grid: `alchemy_lab_wall_4m` is exactly 4.00 m wide and 3.20 m high, so segments butt end to end on a 4 m grid. Its pivot is on the flat back face (x centred, back face at z = 0), so a segment placed on a room boundary line sits fully inside the room. The wall is 0.45 m deep at the stone face and 0.48 m at the plinth; the header shelf reaches 0.68 m from the back face and its top is at 2.65 m.
- Pivots: bottom centre of the bounds on the eight props; wall back on the wall.
- Facing, GLB (`glb/`, Y-up): the front of each piece faces +Z. Facing, raw FBX (`fbx/`, Y-up): the same front is written at −Z (the FBX mesh is the GLB mesh turned 180° about Y). Per piece: `alchemy_distill_bench`: long side toward the front; the receiving flask sits front right of the still; `alchemy_potion_shelf`: open shelves toward the front; plank back at the back; `alchemy_mortar_table`: long side toward the front; bowls along the front edge; `alchemy_cauldron_tripod`: one tripod leg toward the back; bail handle runs left to right; `alchemy_herb_rack`: long side toward the front; `alchemy_tome_lectern`: desk slopes down toward the front; open lower shelf toward the front; `alchemy_ingredient_cabinet`: drawers and cubbies toward the front; `alchemy_reagent_stand`: square base; no one-sided front; `alchemy_lab_wall_4m`: dressed face, alcove and shelf toward the front; flat back face.
- Flat-shaded closed meshes, one mesh per file. The files carry slot colours only (no embedded or linked images; FBX path_mode STRIP). UVs are cube-projected at 1 m, so the optional `tex/` albedos tile at about 1 m.
- Static meshes only; nothing is rigged or animated.
- Camera occlusion fade: the wall is a single mesh with three opaque slots and closed shells, built as a flat-backed slab (core box) with the stone face, alcove, beam and shelf in front of it. Nothing sticks out behind the back face or past the 4.00 m ends, so a per-renderer or per-slot fade hides the whole segment cleanly. No fade shader has been tested on these files.

## Colour slots
| Asset | `Primary` | `Secondary` | `Accent` | Suggested `tex/` |
|---|---|---|---|---|
| `alchemy_distill_bench` | oak table, corks | brass brazier, boiler, still head, pipes, coil, tub, rings, rack, pot | emerald glass flasks, vials and bottles | oak_timber, brass, emerald_glass |
| `alchemy_potion_shelf` | oak frame, shelves, rails, crest, corks | stoneware jars | emerald glass bottles, flasks and vials | oak_timber, stoneware, emerald_glass |
| `alchemy_mortar_table` | oak table | stone mortar, pestle, bowls and jar | brass balance, pans, weights and bowl | oak_timber, sandstone, brass |
| `alchemy_cauldron_tripod` | iron tripod, chain, hook, bail, cauldron, charcoal | hearth stones | emerald brew surface, bubbles and embers | iron, sandstone, brew |
| `alchemy_herb_rack` | oak frame, poles and tray | herb leaves and sprigs | twine ties and hangers | oak_timber, herb, twine |
| `alchemy_tome_lectern` | oak lectern | parchment pages and scrolls | leather covers, scroll case, ribbon and ties | oak_timber, parchment, leather |
| `alchemy_ingredient_cabinet` | oak chest and drawers | brass knobs, label plates, jar bands and corner straps | stoneware jars | oak_timber, brass, stoneware |
| `alchemy_reagent_stand` | carved stone pedestal and rock lumps | brass bands, tray, cup, claws and clamps | crystal clusters | sandstone, brass, crystal |
| `alchemy_lab_wall_4m` | dressed stone courses, voussoirs, spandrels | dark stone plinth course, sill and rubble core (alcove back) | oak header beam, brackets, shelves | sandstone, dark_stone, oak_timber |

Texture files: `tex/mat_brass_BaseColor.png`, `tex/mat_brew_BaseColor.png`, `tex/mat_crystal_BaseColor.png`, `tex/mat_dark_stone_BaseColor.png`, `tex/mat_emerald_glass_BaseColor.png`, `tex/mat_herb_BaseColor.png`, `tex/mat_iron_BaseColor.png`, `tex/mat_leather_BaseColor.png`, `tex/mat_oak_timber_BaseColor.png`, `tex/mat_parchment_BaseColor.png`, `tex/mat_sandstone_BaseColor.png`, `tex/mat_stoneware_BaseColor.png`, `tex/mat_twine_BaseColor.png`. They are seamless 512 × 512 procedural albedos (oak, sandstone, dark stone, brass, iron, emerald glass, stoneware, herb, twine, parchment, leather, crystal, brew).

## Colliders
Suggested collider shapes for every piece are listed in `MANIFEST.json` under each asset's `colliders`, in GLB axes (x right, y up, z front), metres. Box shells give centre and size; convex shells give their bounds. The tables, cabinet, shelf and rack use one box for the furniture body, with convex shells over the dressing on the two tables and the lectern; the cauldron uses a low 10-sided cylinder over the hearth ring and a 12-sided cylinder round the pot; the reagent stand uses a base box, an 8-sided column and a convex shell over the tray and crystals; the wall uses one box for the body (alcove filled) and one box for the header shelf.

## Import
GLB: import `glb/<asset>.glb` at scale 1. FBX: import `fbx/<asset>.fbx` at scale 1; the FBX unit is set so that 1 unit = 1 m. Other importers may need different settings, so check facing against the Conventions section after import.

## Engine status
3D ENGINE HOLD. These files have not been through an engine test yet. Local checks on the exported files passed: Blender round-trip import of every GLB and FBX (tri counts, material slots, bounds, base at y = 0, wall width, height and back face, closed shells), an independent binary parse of every GLB (closed edges, outward parts, no degenerate triangles, no coplanar same-facing overlaps between parts), a floating-part check, a raw read of every FBX vertex array (frame and facing), and a file-list and privacy scan of the pack folder. Behaviour in any game engine, under engine lighting, with colliders built in an engine, or with a camera-fade shader has not been checked.

## Contents
- `glb/`: the nine models as GLB.
- `fbx/`: the same nine models as binary FBX.
- `tex/`: 13 optional tiling slot albedos.
- `CONTACT_SHEET.png`: an assembled workshop preview (three wall segments and one of each prop; the floor plane is preview dressing) above a 3 × 3 grid of the nine pieces with names, tri counts, slot counts and sizes.
- `HONEST_LOOK.md`: known visual limits. `MANIFEST.json`: file list, per-asset measures and collider shapes. `VALIDATION.json`: local check results. `SHA256SUMS`: hashes for `sha256sum -c`. `CREDITS.md`, `LICENSE`.

## License
CC0 1.0 Universal (public domain dedication). See `LICENSE`. Credit is welcome but not required.
