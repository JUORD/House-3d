# STEP 4 — Consistent world-space UV mapping v12

## Why this revision was needed
The previous automatic UV pass normalized every polygon independently. That guaranteed coverage but made each face use the full texture, causing inconsistent texel scale and likely visible repetition across adjacent faces.

## New mapping
- Rebuilt UVs from the unchanged v9 geometry.
- Uses world-space planar projection along the two axes of each face's dominant normal.
- Coordinates are scaled by material-specific repeat distances rather than normalized per face.
- Grass: 0.65 m; Concrete: 1.2 m; Wood: 1.0 m; Stone: 0.9 m; Fabric: 0.55 m; Tile: 0.6 m; other materials: 1.0 m.
- UV values intentionally extend beyond 0–1 so renderers can repeat the texture.
- Vertex positions, object names, material assignments, and face topology are preserved.

## Validation
- Source geometry: c809b7a507ff212e8d9d55903e432677a78c70b4
- Output: models/furnished/STEP4_materials-furniture-v11.obj
- Vertices: 6928
- Faces mapped: 4586
- UV coordinates: 19200
- Invalid source faces encountered: 0
- This is a consistent-scale starter projection, not hand-authored UV islands. Seams and orientation changes may remain around corners and curved details.
- No viewport render inspection performed.
