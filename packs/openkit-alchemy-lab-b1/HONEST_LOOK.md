# Honest look: openkit-alchemy-lab-b1

All observations come from Blender Workbench previews of the exported files (a 3/4 view per piece, straight front, side, top and back views, and a 30 mm perspective workshop layout). Nothing here has been seen under game-engine lighting.

## Reads well
- `alchemy_distill_bench`: brazier, boiler, still head, coil and receiving flask read as one connected still from the 3/4 view; brass and emerald glass separate clearly from the oak.
- `alchemy_potion_shelf`: five bottle and jar shapes in two depths give each shelf a varied skyline; gallery rails and the crest board make it read as apothecary furniture.
- `alchemy_mortar_table`: mortar, pestle, balance and bowls read at a glance; turned legs give the table its own silhouette.
- `alchemy_cauldron_tripod`: tripod, chain, hook and bail read clearly; the emerald brew surface and hearth ring mark it as a working cauldron.
- `alchemy_herb_rack`: leaf-fan bundles read as hanging herbs from the front and 3/4 views; the tray sprigs add a second level.
- `alchemy_tome_lectern`, `alchemy_ingredient_cabinet`, `alchemy_reagent_stand`: strong, distinct silhouettes; the open book, staggered drawer rows and crystal clusters carry the theme.
- `alchemy_lab_wall_4m`: staggered courses, the arched alcove and the timber header read as a workshop wall; segments line up on the 4 m grid in the layout preview.

## Still rough
- Flat shading everywhere; round parts (flasks, cauldron, column, legs) show their facets up close.
- The emerald embers under the cauldron share the brew slot, so they are the same green as the brew and give no light or emission.
- Glass, brew and crystal are opaque slots; nothing is transparent.
- The condenser coil is a chain of straight links, and the still pipes are straight segments.
- Every wall segment has the same block layout and alcove, so a long run repeats every 4 m. Mirroring alternate segments helps. The wall has no corner piece; at an inside corner two segments overlap by the wall depth.
- The wall header shelf is left empty for dressing; the alcove shelf is a plain board.
- Herb leaves are thin flat blades; up close they look like cut card. A few leaf tips reach about 6 mm past the rack's foot sleds.
- The cauldron charcoal lumps sit up to 9 mm above the floor on top of each other; the hearth stones sit on the floor.
- The lectern book pages are solid blocks with a curved top; single pages are not modelled. The ribbon is a flat strip.
- The optional `tex/` albedos follow cube-projected UVs at 1 m, so grain direction will not follow every board; the previews show slot colours only.
