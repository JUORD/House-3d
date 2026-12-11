# STEP 4 — UV mapping pass v11

## Critical finding from v10
The v9 OBJ contained zero texture-coordinate (vt) records. Although the MTL referenced image maps, those maps could not reliably display on the model without UV coordinates.

## Correction
- Preserved all existing vertex positions and object/material assignments.
- Added planar per-face UV coordinates for every polygon.
- Each face corner receives its own vt coordinate, normalized to that face's planar bounds using the dominant face-normal axis.
- Updated face references to v/vt form.
- Geometry itself is unchanged.

## Validation
- Source: STEP4_materials-furniture-v9.obj (SHA c809b7a507ff212e8d9d55903e432677a78c70b4)
- Output: models/furnished/STEP4_materials-furniture-v10.obj
- Faces mapped: 4586
- UV coordinates added: 19200
- Invalid source face references encountered: 0
- Per-face planar projection is a robust starter mapping; it may show seams or inconsistent texel scale across separate faces. Complex curved/organic surfaces need authored UV islands and scale tuning.
- No viewport render inspection performed.
