# Honest look: openkit-forest-camp-b1

All observations come from Blender Workbench previews of the exported files (a 3/4 view per piece, straight front, side, top and back views, and a 30 mm perspective camp layout). Nothing here has been seen under game-engine lighting.

## Reads well
- `camp_tent_aframe`: the sagging ridge, seam welts, open flaps and the bedroll seen through the door read as a lived-in camp tent; the ridge pole running out past the canvas gives the classic A-frame silhouette.
- `camp_fire_spit`: stone ring, leaning logs, forked posts, spit pole and hanging pot read at a glance from every side.
- `camp_log_bench`: bark underside against the pale hewn seat and the notched cradles make the half log obvious.
- `camp_woodpile_stump`: alternating split wedges give the stack a convincing end-grain texture in geometry; the steel wedge in the stump top reads clearly.
- `camp_supply_pack`, `camp_water_station`: varied shapes (pack, crate, rope coil, bedroll, sack; cask, basket, ladle, cup) give each group a busy, believable silhouette.
- `camp_trail_signpost`, `camp_stone_cairn`: tall thin post with offset boards and a squat stacked cone are easy to tell apart at distance.
- `camp_palisade_4m`: varied log heights and pale sharpened tips break the skyline; segments line up on the 4 m grid in the layout preview.

## Still rough
- Flat shading everywhere; logs, stones, the cask and the pot show their facets up close.
- The fire has no flame or glow geometry: the ash bed and charred log tips share the dark iron slot with the pot. Add fire, smoke and light in the engine.
- Canvas is a solid 3.5 cm shell with no inner lining detail; the flaps are fixed in their open pose.
- Guy lines, hem loops and bedroll ties are thin (6 to 10 mm radius) and may shimmer at a distance without anti-aliasing.
- The tent back wall starts 4 mm above the ground, the stump root flares start 3 mm above the floor, and the two ground moss tufts by the bench feet start 3 mm above the floor; each overlaps the part it leans on.
- The two end logs of the palisade have no rope lashing, so the segment stays exactly 4.00 m wide. Every segment has the same log pattern, so a long run repeats every 4 m; mirroring alternate segments helps. There is no corner or gate piece.
- The signpost boards are blank (no lettering), so text has to be added as a decal or texture.
- The firewood pieces are plain wedges with no bark strip; about one in five uses the bark slot instead.
- The optional `tex/` albedos follow cube-projected UVs at 1 m, so grain direction will not follow every log or board; the previews show slot colours only.
