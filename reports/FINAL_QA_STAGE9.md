# Final QA — Stage 9

## Audited source
- Model: `models/furnished/STEP4_materials-furniture-v17.obj`
- Model blob SHA: `cefe2e76b29a396f17c1b00bb1cf60763e31e20b`
- Material library: `materials/house-modern-v1.mtl`
- Material library blob SHA: `03b70f78f236da7336dda430fa889c2604fac359`

## Structural checks
- Vertices: 7,464
- Texture coordinates: 20,808
- Faces: 4,988
- Objects: 771
- Invalid vertex references: 0
- Invalid UV references: 0
- Degenerate first-triangle checks: 0
- Undefined material names: 0
- Negative signed-volume closed objects detected by object-level aggregate test: 0
- Non-quad faces: 202 (retained polygon caps; not silently rewritten)
- Bounds: X 0..30 m, Y 0..30 m, Z -0.12..7.27 m
- OBJ material library reference: `../../materials/house-modern-v1.mtl`

## Texture path verification
All 18 referenced PPM texture maps were fetched successfully from GitHub. They are the 128x128 diffuse, height and shininess maps for concrete, stone, wood, grass, fabric and tile.

## Findings and limitations
1. No broken OBJ vertex/UV references, undefined material names, degenerate face first-triangle tests, or missing referenced texture files were found.
2. The 202 non-quad faces are retained from earlier detailing. They were not triangulated because a blind rewrite could change caps and shading.
3. OBJ contains no explicit `vn` normal records. Many importers can calculate normals on import; applications requiring explicit normals may need a normals-generation pass.
4. Bounding-box and object-level signed-volume checks do not prove room connectivity, collision-free furniture placement, or visual correctness. No 3D viewport/render inspection was available.
5. PPM and MTL map support varies by target application. Water/glass shading remains renderer-dependent.
6. Bounds are consistent with the 30x30 m site, but include a small below-ground extent to `Z=-0.12` for embedded/base geometry.

## Outcome
No objectively proven defect requiring geometry modification was found in this static audit. The v17 model is retained unchanged as the source for final export. A visual inspection in the target viewer remains recommended before calling it production-ready.
