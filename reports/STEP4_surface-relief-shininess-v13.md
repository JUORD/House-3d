# STEP 4 — Surface relief and shininess maps v13

## Added maps
Created twelve real PPM P3 grayscale raster maps at 32×32:
- Six height maps: grass, concrete, wood, stone, fabric, tile.
- Six shininess maps: matching the same six surfaces.

The height maps provide subtle procedural surface variation and are connected with MTL `bump -bm 0.12`. The shininess maps are connected with standard MTL `map_Ns` directives.

## Material bindings
Updated `materials/house-modern-v1.mtl` for the six corresponding materials. Existing diffuse `map_Kd` bindings remain intact.

## Important format semantics
MTL `map_Ns` represents specular shininess, not physically based roughness. These maps are therefore called shininess maps, not roughness maps. True roughness/metallic workflows require a PBR-capable material pipeline or renderer-specific extensions. MTL bump mapping is height-based and is not a tangent-space normal map.

## Limitations
- Procedural starter patterns, not scanned materials.
- 32×32 is a low-resolution proof of binding; increase resolution after confirming target importer support.
- PPM and MTL map directives vary in support across applications.
- No visual render inspection performed.
