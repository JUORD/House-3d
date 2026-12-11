# Finalization trial — Stage 1/10: source audit

## Source selected
`models/furnished/STEP4_materials-furniture-v11.obj`
SHA: bdb6c85eeca444d55fdd0fc5cb867fb80273e75d

## Audit results
- Vertices: 6928
- Texture coordinates: 19200
- Vertex normals: 0 (none authored; target importer must calculate them)
- Faces: 4586 (0 triangles, 4384 quads, 202 polygons with more than four corners)
- Invalid vertex references: 0
- Invalid UV references: 0
- Degenerate faces (area below 1e-9 m²): 0
- Object/group declarations: 1408
- Bounds X: 0.000 to 30.000 m
- Bounds Y: 0.000 to 30.000 m
- Bounds Z: -0.120 to 7.200 m

## Material library audit
- MTL materials: 23
- Diffuse image maps: 6
- Bump maps: 6
- Shininess maps: 6
- Six maps are PPM; importer compatibility and appearance remain untested.

## Known limitations to address in the next stages
1. OBJ currently has no vertex normals.
2. Procedural UV projection can produce seams and inconsistent orientation at corners.
3. PPM and MTL bump/map_Ns support varies by importer.
4. No rendered viewport inspection has yet been completed.
5. The current model has 4,384 quads and 202 non-quad faces; topology must be preserved or deliberately triangulated only for final delivery.

## Stage 1 decision
Keep the latest furnished model as the working source. Do not rebuild the architecture or alter room layout. The remaining nine stages focus on validation, material compatibility, presentation-quality refinements, export packaging, and final downloadable delivery.
