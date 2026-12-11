# Architectural refinement — Stage 3/10

## Source
`models/furnished/STEP4_materials-furniture-v12.obj` (SHA becf99ecec125f35140d7b464d6ac9232bad2b0b)

## Geometry refinements
1. Added a central dark-metal vertical mullion to the upper front master-bedroom glazing.
2. Added a matching central mullion to the upper rear lounge glazing.
3. Added four slim white roof-edge coping strips around the upper roof perimeter.

## Dimensions
- Upper glazing mullions: 0.05 m wide, 0.11 m deep, 1.60 m tall.
- Roof coping: 0.12 m plan width, 0.07 m high.
- Roof coping sits from Z=7.20 to 7.27 m, above the existing roof mass top at Z=7.20 m.
- Coping is split at corners to avoid bar-to-bar overlap.

## Preservation
No existing vertices, faces, object names, room boundaries, or material assignments were changed. Six new box objects were appended. Each new face has UV coordinates.

## Validation target
- Existing house bounds remain unchanged except roof top edge detailing up to Z=7.27 m.
- Full face index, UV index, object count, and signed-volume checks are run after saving.
- No viewport render inspection performed; verify appearance in a 3D viewer before treating these details as final.
