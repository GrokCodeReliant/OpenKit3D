# Look and limits

- Detail is in the geometry (chamfered cobbles, turned posts, carved panels, faceted fruit and sacks). Each slot is one flat colour per piece, so surfaces read clean unless you use the `tex/` albedos or your own textures.
- The plaza tile repeats exactly. Laid out in a field, every tile shows the same 77-cobble pattern, including its few dark and sandstone cobbles. All joints meet as T joints on the logical stone layout of a 3 x 3 field. The top and bottom edges are flush half courses without grooves, so two tiles stacked along the depth axis read as one course there; a faint line can still show at that edge under raking light.
- The tile's cobble tops are not perfectly level (up to 16 mm lower on some cobbles) but the collider top is flat at the walking surface.
- The stall's awning is a rigid, flat sloped panel: no sag, folds or fraying. The stripes run down the slope, the valance edge alternates between two lengths, and the same eight-stripe order starts ochre and ends terracotta, so a row of stalls keeps alternating across the joins. The back of the stall is open apart from the shelves.
- The stall's crates, jars and fruit are fixed. The counter is a closed box shape with no drawers or doors.
- The handcart is a static pose resting on its wheels and prop legs. Wheels are 16-sided, so the tyre shows facets up close. Spokes are square in section.
- Sacks are 8-sided, so facets are clear; the weave and the ties are not modelled, and the tied sack is one simple neck. The open sack's grain is a faceted dome.
- Rolled cloth bolts are 8-sided cylinders with plain ends and a wooden core; the rack drape is one flat slab with no folds.
- Produce is made of 20-triangle faceted fruit with no stalks or leaves; the fruit and bins are fixed in place and cannot be instanced separately.
- The counter's carving is geometric: turned posts, recessed panels, a brass rosette and two diamond plates. The ledger shows two plain page blocks in the `Primary` timber colour, with no writing. The scale's chains are thin 4-sided rods and its beam has one fixed tilt; the beam, pans and chains are too thin for a collider.
- The fountain's water is a flat solid in the `Accent` slot with no animation, spray or transparency. The octagon is 8-sided and the basin collider fills the water volume.
- The lantern's amber glass is only a flat colour; nothing glows unless you add emission or a light. The post pivot is the centre of the footing, not the post axis.
- UVs are 1 m cube projections, which suits the tiling albedos but is not a hand unwrap for decals.
- All observations above come from Blender Workbench previews of the exported files with neutral studio lighting. These files are on 3D ENGINE HOLD: nothing in this pack has been checked in a game engine, under game-engine lighting, or with a camera-fade shader.
