# Look and limits

What reads well
- The hearth reads as a forge from across a room: the arched firebox with radiating stones, the glowing ember bed set back behind the sill, and the tapered hood on iron canopy posts. The tuyere pipe on the left side lines up with the bellows nozzle when the two are placed side by side.
- The anvil has a clear horn, waist, heel and steel face, and the iron straps tie it to the stump.
- The bellows has a readable teardrop shape with leather chambers, a lever on a pivot post and an iron nozzle.
- The tool rack, coal bin, grindstone and workbench have clear silhouettes and layered parts (rails, shelves, brackets, hubs, a vise, ingots), and the coal heap reads as lumps rather than a flat fill.
- The chimney wall tiles side by side at 4 m and reads as coursed stone with a projecting breast and timber headers.

What is still rough
- Everything is flat shaded with chamfered edges; there is no baked ambient occlusion, normal map or soot. The stone and timber are cleaner than a working smithy.
- The hood is a smooth tapered stone mass with two bands; it has no coursed blocks on its sloped faces.
- The wall's −Z face is the plain core with texture only; it is meant to face outward or into another room, not to be seen close up.
- Small iron parts (tongs, hooks, rivets, nail heads) are thin and simple and lose detail from far away. The tongs are closed, with their reins side by side.
- The grindstone trough is open and empty. The quench water is a flat box top. The ember bed is lumps with an emissive texture; there is no fire or smoke effect.
- The coal shovel blade is a thin flat plate.
- An independent parse of the GLB files reports coplanar same-facing overlaps only on downward-facing faces where parts sit on the floor or on each other (for example the anvil feet on the foot plate and the bin posts on the floor). They face down and are not seen. No other coplanar same-facing overlaps were found.
- Textures are 512 × 512 and tile about once per metre, so repetition shows on the 4 m wall.

How this was checked
- All views come from a small software previewer that renders the exported GLB files with one key light, a sky fill and shadows. Nothing in this pack has been checked under game-engine lighting, with an on-screen camera-fade shader, or in a game engine at all. See the README for engine status.
