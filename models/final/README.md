# House 3D — Final Delivery

## Main model
- OBJ: [House-3D-Final.obj](House-3D-Final.obj)
- Source: `models/furnished/STEP4_materials-furniture-v17.obj`
- Final model is a byte-for-byte copy of the Stage 9 audited OBJ.
- Units: metres.
- Site: 30 × 30 m.
- Bounds: X 0..30 m, Y 0..30 m, Z -0.12..7.27 m.
- Counts: 7,464 vertices, 20,808 texture coordinates, 4,988 faces, 771 objects.

## Required material and texture files
The OBJ references `../../materials/house-modern-v1.mtl`. Keep the repository folder structure intact when downloading the project.

The MTL references 18 procedural PPM maps under `textures/hd/`:
- Grass: diffuse, height, shininess
- Concrete: diffuse, height, shininess
- Wood: diffuse, height, shininess
- Stone: diffuse, height, shininess
- Fabric: diffuse, height, shininess
- Tile: diffuse, height, shininess

The model and MTL are linked by relative paths. Do not move the OBJ or MTL independently unless you update the paths.

## Opening the model
1. Download the OBJ, MTL, and all files under `materials/` and `textures/hd/`, preserving the directory structure.
2. Import `House-3D-Final.obj` into Blender or another OBJ-compatible 3D application.
3. If textures do not appear, use the application's material path relinking function and point it to `materials/house-modern-v1.mtl` and `textures/hd/`.
4. If surface normals look incorrect, recalculate normals outside/inside the application on import.
5. PPM/MTL feature support varies by importer. Convert PPM maps to PNG if your target application cannot read PPM.

## Technical notes
- OBJ has no explicit vertex-normal (`vn`) records; calculate normals in the target application if needed.
- 202 polygon faces are non-quads, retained from earlier detailing.
- Pool water, glass, and emissive lighting appearance depend on renderer materials/shaders.
- This is a detailed architectural concept model, not construction documentation.
- Static checks passed for vertex/UV references, material-name definitions, texture-file presence and degenerate first-triangle tests.
- No final viewport render inspection was available. Please visually inspect before treating the model as production-ready.
