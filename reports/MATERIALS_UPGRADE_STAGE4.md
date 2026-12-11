# Materials upgrade — Stage 4/10

## Upgrade
Six materials (Grass, Concrete, Wood, Stone, Fabric, Tile) now reference 128×128 procedural seamless PPM maps.

For each material:
- Diffuse color: `map_Kd`
- Height relief: `bump -bm 0.06`
- Specular shininess: `map_Ns`

Eighteen image maps are stored in `textures/hd/`, three per material. The earlier 64×64 starter maps remain in the repository as a fallback/archive.

## Technical limitations
- PPM P3 is text-based and importer support varies.
- Maps are procedural, not scanned photographic materials.
- `map_Ns` is specular shininess, not PBR roughness.
- Height bump is not a tangent-space normal map.
- No viewport render inspection performed.
