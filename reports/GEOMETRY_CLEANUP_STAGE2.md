# Geometry cleanup — Stage 2/10

## Issue detected
Signed-volume inspection found 18 closed mesh objects with inward-facing polygon winding. These included ten door leaves, two stair rail top pieces, and six landscape leaf clusters. Inward winding can cause incorrect back-face culling, lighting, and normal generation in some renderers.

## Repair applied
- Reversed the vertex/UV corner order of every face in the 18 affected objects.
- Kept each vertex and its matching UV index paired.
- Did not move, scale, delete, or add geometry.
- Did not change object names, material assignments, or architectural dimensions.

## Objects repaired
- `STAIR_RAIL_1_TOP` (previous signed volume -0.017917 m³)
- `STAIR_RAIL_2_TOP` (previous signed volume -0.017917 m³)
- `GF_DOOR_GARAGE_TO_FOYER` (previous signed volume -0.074488 m³)
- `GF_DOOR_FOYER_TO_GYM` (previous signed volume -0.074488 m³)
- `GF_DOOR_GUEST_BATH` (previous signed volume -0.074488 m³)
- `GF_DOOR_LAUNDRY` (previous signed volume -0.074488 m³)
- `GF_DOOR_GUEST_BEDROOM` (previous signed volume -0.074488 m³)
- `UF_DOOR_WARDROBE_TO_ENSUITE` (previous signed volume -0.074488 m³)
- `UF_DOOR_WEST_CORRIDOR_WARDROBE` (previous signed volume -0.074488 m³)
- `UF_DOOR_MASTER_BEDROOM` (previous signed volume -0.074488 m³)
- `UF_DOOR_MASTER_TO_LOUNGE` (previous signed volume -0.074488 m³)
- `UF_DOOR_LINEN_STORE` (previous signed volume -0.074488 m³)
- `LANDSCAPE_LEAF_CLUSTER_00` (previous signed volume -0.003863 m³)
- `LANDSCAPE_LEAF_CLUSTER_01` (previous signed volume -0.003852 m³)
- `LANDSCAPE_LEAF_CLUSTER_02` (previous signed volume -0.00383 m³)
- `LANDSCAPE_LEAF_CLUSTER_03` (previous signed volume -0.003819 m³)
- `LANDSCAPE_LEAF_CLUSTER_04` (previous signed volume -0.003843 m³)
- `LANDSCAPE_LEAF_CLUSTER_05` (previous signed volume -0.003828 m³)

## Validation baseline
- Source: STEP4_materials-furniture-v11.obj (SHA bdb6c85eeca444d55fdd0fc5cb867fb80273e75d)
- Output: models/furnished/STEP4_materials-furniture-v12.obj
- Objects repaired: 18
- Faces rewritten: 108
- Full post-save re-fetch validation is performed separately.
- Signed-volume check is useful for closed meshes; open sheets/planes are not classified by this test.
