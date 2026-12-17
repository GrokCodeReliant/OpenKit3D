# Honest look: openkit-harbor-dock-b1

All observations come from Blender Workbench previews of the exported files (a 3/4 view per piece, straight top, side and front views, and a 35 mm perspective harbor layout). Nothing here has been seen under game-engine lighting.

## Reads well
- `harbor_dock_deck_4m`: layered plank, joist, header and piling read clearly as a pier tile; tiles butt cleanly on the 4 m grid, and the deck top lines up with the seawall top and the stair landing.
- `harbor_dock_stairs`: sawtooth stringers and open risers read as dock steps from any side; the handrails make the walking edge obvious.
- `harbor_seawall_4m`: battered courses, darker wet lower courses, coping stones and the ring read as a harbor wall; joints in neighbouring courses never line up.
- `harbor_mooring_bollard`, `harbor_barrel_rack`, `harbor_cargo_crates`, `harbor_lantern_post`: clear silhouettes at a glance; iron detail sits in its own slot so it can be tinted.
- `harbor_cargo_davit`: the winch, block, hook and slung crate make it read as cargo gear.
- `harbor_rowboat_skiff`: pointed bow, square transom, thwarts and oars read as a rowboat from 3/4 and top views.

## Still rough
- Flat shading everywhere; round parts (pilings, bollard, barrels, rope) show their facets up close.
- The deck tile has the same two darker planks on every copy, so a long pier shows a repeating stripe. Rotating alternate tiles by 90° breaks it up.
- The deck pilings end at y = 0. For deep water, sink the tile or extend the pilings in your scene.
- Every seawall segment has the same block layout, so a long run repeats every 4 m. Mirroring alternate segments helps.
- The bollard rope coil is a stack of separate rings, not a true spiral, and the rope tail is three straight links. Rope is most of its 1876 tris.
- The davit is one rigid mesh: the jib does not swing and the hook rope is a straight rod. Seen from far without the slung crate, a one-armed mast can look like a bare frame; the winch, block and crate are what mark it as cargo gear.
- The skiff hull lines are simple and its bottom is rounder than a working skiff. The clinker laps show up close but fade at distance. The oars rest across the thwart ends near the sides. The single convex collider fills the open interior.
- Crate slats show a dark inner core through the gaps; there is no stencil or rope handle.
- Barrel staves are not modelled one by one (14-sided body).
- Lantern glass is an opaque amber slot; it gives no light and has no emission.
- The optional `tex/` albedos follow cube-projected UVs at 1 m, so grain direction will not follow every board; the previews show slot colours only.
