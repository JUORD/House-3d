# STEP 3 — Architectural geometry v3 validation

Status: **Geometry upgrade created and OBJ structure verified.** This remains an architectural concept model, not an engineered construction model.

Model: `models/blockout/STEP3_architectural-geometry-v3.obj`

## Verified file structure
- 928 vertices
- 696 quad faces
- 116 named objects
- Every face has four vertices.
- Every face index is within the valid range 1..928.
- The old four ground-floor and four upper-floor solid perimeter wall blocks have been removed from this version and replaced with segmented wall geometry.

## Geometry added
1. **Ground-floor exterior openings:** garage opening, front entrance, large front glazing, rear garden window, rear sliding opening, and side windows.
2. **Upper-floor exterior openings:** master-bedroom window, lounge window, ensuite window, and side window.
3. **Opening construction:** wall sections are segmented around the opening spans; window openings retain sill and lintel wall portions, while door openings remain clear to floor level.
4. **Window/slider frames:** simple geometric sill, head and jamb bars have been added to the main front/rear glazing.
5. **Staircase:** replaced the three crude stair mass blocks with 18 individual tread blocks and an intermediate landing, keeping the two flights within the planned stairwell envelope.
6. **Existing model preserved:** site, floor slabs, room partitions, terrace, garage approach, pool, garden, privacy walls and roof placeholder remain in the assembled model.

## Important limits still open
- Interior partitions still need a full door-opening and circulation pass.
- The garage door, entry door and sliding door are openings/placeholders; moving door leaves, hardware and tracks are not modeled.
- Stair riser heights, handrails, guardrails, landings and headroom need a code/structural review.
- Window glazing is not yet modeled as glass; the frames are simple box geometry.
- Wall junctions, lintels, beams, columns, waterproofing, drainage, ventilation and MEP systems are not engineered.
- No textures or decorative materials have been added, as requested.

## Next work inside Step 3
Continue developing interior door openings, wall junctions, detailed stair support/guards, and the roof/terrace edges before moving to textures.
