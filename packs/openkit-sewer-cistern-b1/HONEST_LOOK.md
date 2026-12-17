# Look and limits

- The stone is cut ashlar: chamfered block faces, 16 mm joints and a dark core behind them. Each slot is one flat colour, so the blocks read clean and uniform unless you use the `tex/` albedos or your own textures.
- Masonry joints run in staggered courses. The tunnel wall and the sluice wall tile with every joint meeting as a T on the logical stone layout of three modules side by side (end stones span two courses in offset pairs). On the walkway floor tile every joint meets as a T on the logical stone layout of a 3 × 3 field of tiles: the curb row, the five slab rows and the channel slabs keep their joints at least 0.18 m apart from the joints of neighbouring rows.
- The walkway floor channel runs along the front edge of the tile. Laid in a field, each tile adds one 0.80 m channel, so tiles stacked in the depth direction form parallel channels with a walkway between them. The channel's far wall is the side face of the next tile's edge slabs; a single tile alone shows the channel floor with an open far side.
- The floor tile's collider is one solid box with its top at the walking surface, so the channel recess is a visual feature; characters walk over it at floor height unless you add your own channel collision.
- The blind alcove in the tunnel wall is 0.26 m deep. Its back is the dark core colour, so it reads as a dark recess.
- The sluice wall's arch has a full-depth front ring of nine voussoirs and a recessed, narrower ring behind it; the arch intrados is faceted (nine facets). The lowered grate is a header bar with eleven plain vertical bars ending in points, hanging 0.14 m apart; the bars sit in the front half of the arch.
- Lichen patches are thin irregular slabs standing 12 mm proud of the stone face (walls) or low mounds (floor, pillar band, drain frame); they carry one flat green colour.
- Every module repeats exactly. Laid in a field, each floor tile shows the same slab pattern and each wall module shows the same course pattern.
- The pillar shaft is built from half-drums; the cut turns by a quarter every course, and the lichen band is a slightly irregular lofted ring.
- The plank bridge deck has 13 planks of varied width, length and height (up to 8 mm difference); the planks are plain boxes with chamfered edges. The rails stand on four small blocks per side.
- The iron pipe is 12-sided, and its elbow is a seven-segment faceted bend; the rivets and bolts are small 6-sided studs. The pipe pieces overlap at the joints inside the collars.
- The valve wheel is a horizontal wheel on a vertical spindle; the threads are nine stacked ridges. The rim is a 20-sided torus.
- The drain grate bars are plain tapered bars with straight ends embedded in the iron seat ring; the slots show a dark pit floor.
- The lantern glass is a flat warm colour on a hex prism; nothing glows unless you add emission or a light. The gooseneck arm is an 8-sided tube following a faceted half circle.
- The pivot of the lantern post is the centre of its bounding box, so the post itself stands about 0.30 m behind the pivot, away from the side the arm reaches toward.
- UVs are 1 m cube projections, which suits the tiling albedos; decals need their own unwrap.
- All observations above come from Blender Workbench previews of the exported files with neutral studio lighting. These files are on 3D ENGINE HOLD: they are checked in Blender only, and a game-engine look, game-engine lighting and a camera-fade shader are still to be checked.
