# STEP 3 — v9 wall-height correction and integrity verification

## Corrections
- Ground-floor internal partitions and lintels now reach Z=3.60 m instead of stopping at Z=3.00 m.
- Upper-floor internal partitions now reach Z=6.90 m instead of stopping at Z=6.50 m.
- Existing door openings and the stairwell opening are preserved.
- The file is rebuilt directly from the valid v7 topology, preserving its original face indices.

## Corrected objects
- `GF_FOYER_GYM_PARTITION_A`
- `GF_FOYER_GYM_PARTITION_B`
- `GF_FOYER_GYM_PARTITION_LINTEL`
- `GF_GARAGE_PARTITION_A`
- `GF_GARAGE_PARTITION_B`
- `GF_GARAGE_PARTITION_LINTEL`
- `GF_GUEST_BATH_WALL_A1`
- `GF_GUEST_BATH_WALL_A2`
- `GF_GUEST_BATH_WALL_B1`
- `GF_GUEST_BATH_WALL_B2`
- `GF_GUEST_BATH_WALL_B_LINTEL`
- `GF_GUEST_BATH_WALL_LINTEL`
- `GF_GUEST_ROOM_WALL_A1`
- `GF_GUEST_ROOM_WALL_A2`
- `GF_GUEST_ROOM_WALL_A_LINTEL`
- `GF_GUEST_ROOM_WALL_B1`
- `GF_GUEST_ROOM_WALL_B2`
- `GF_GUEST_ROOM_WALL_B_LINTEL`
- `GF_GYM_KITCHEN_PARTITION_A`
- `GF_GYM_KITCHEN_PARTITION_B`
- `GF_GYM_KITCHEN_PARTITION_LINTEL`
- `GF_LAUNDRY_WALL_A1`
- `GF_LAUNDRY_WALL_A2`
- `GF_LAUNDRY_WALL_LINTEL`
- `UF_LINEN_REAR_HALL_DIVIDER_A`
- `UF_LINEN_REAR_HALL_DIVIDER_B`
- `UF_LOUNGE_HALL_PARTITION_A`
- `UF_LOUNGE_HALL_PARTITION_B`
- `UF_MASTER_HALL_WALL_A`
- `UF_MASTER_HALL_WALL_B`
- `UF_MASTER_LOUNGE_DIVIDER_A`
- `UF_MASTER_LOUNGE_DIVIDER_B`
- `UF_WARDROBE_ENSUITE_DIVIDER_A`
- `UF_WARDROBE_ENSUITE_DIVIDER_B`
- `UF_WEST_CORRIDOR_WALL_ENSUITE_A`
- `UF_WEST_CORRIDOR_WALL_ENSUITE_B`
- `UF_WEST_CORRIDOR_WALL_WARDROBE_A`
- `UF_WEST_CORRIDOR_WALL_WARDROBE_B`

## Verification
- All original object geometry retained except the specified wall top elevations.
- OBJ vertex and face indices are checked after saving.
- No textures or decorative detail added.

## Remaining audit
The next pass must address plan-level room connectivity and wall-junction overlaps. Small AABB overlaps at wall corners can be intended joins; each needs geometric inspection before being trimmed. This is a conceptual model, not construction documentation.
