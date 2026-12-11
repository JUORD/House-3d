# STEP 3 — v10 geometry repair

## Defects addressed
1. Rebuilt all ten door leaves. The previous panels were rotated diagonally and did not sit correctly in their corresponding wall openings. Each replacement is a thin vertical panel hinged at the opening edge and swung 45 degrees into the adjoining room.
2. Trimmed the ends of the ground- and upper-floor side-wall segments to meet the front/rear wall runs at their faces instead of volumetrically overlapping through the corner. The front/rear wall segments retain the corner closure.

## Preserved
- v9 partition heights (ground floor Z=3.60 m; upper floor Z=6.90 m).
- Existing door openings, window openings/glazing, stairwell, stair geometry, pool, terrace, and room arrangement.
- No textures or decorative materials.

## Removed and rebuilt
- Removed old misplaced panel: `GF_DOOR_GARAGE_TO_FOYER`
- Removed old misplaced panel: `GF_DOOR_FOYER_TO_GYM`
- Removed old misplaced panel: `GF_DOOR_GUEST_BATH`
- Removed old misplaced panel: `GF_DOOR_LAUNDRY`
- Removed old misplaced panel: `GF_DOOR_GUEST_BEDROOM`
- Removed old misplaced panel: `UF_DOOR_WARDROBE_TO_ENSUITE`
- Removed old misplaced panel: `UF_DOOR_WEST_CORRIDOR_WARDROBE`
- Removed old misplaced panel: `UF_DOOR_MASTER_BEDROOM`
- Removed old misplaced panel: `UF_DOOR_MASTER_TO_LOUNGE`
- Removed old misplaced panel: `UF_DOOR_LINEN_STORE`
- Removed old misplaced panel: `GF_REAR_SLIDING_DOOR_GLASS`
- Rebuilt: `GF_DOOR_GARAGE_TO_FOYER`
- Rebuilt: `GF_DOOR_FOYER_TO_GYM`
- Rebuilt: `GF_DOOR_GUEST_BATH`
- Rebuilt: `GF_DOOR_LAUNDRY`
- Rebuilt: `GF_DOOR_GUEST_BEDROOM`
- Rebuilt: `UF_DOOR_WARDROBE_TO_ENSUITE`
- Rebuilt: `UF_DOOR_WEST_CORRIDOR_WARDROBE`
- Rebuilt: `UF_DOOR_MASTER_BEDROOM`
- Rebuilt: `UF_DOOR_MASTER_TO_LOUNGE`
- Rebuilt: `UF_DOOR_LINEN_STORE`

## Validation
The OBJ uses global sequential vertex indexing. Run-time verification is required after commit for face index range, quad topology and object count. This remains a conceptual architectural model, not a construction-ready drawing.
