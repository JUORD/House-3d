# Step 3 — Architectural Geometry Progress v6

## Status
Step 3 remains in progress. This version adds simple door-leaf placeholders to the architectural blockout so the main internal openings read as doors and circulation is easier to inspect. This is geometry only: no textures, material styling, furniture detailing, or final lighting.

## Model
- File: `models/blockout/STEP3_architectural-geometry-v6.obj`
- Units: metres
- Vertices: 1,264
- Quad faces: 948
- Named objects: 158
- Door leaf objects: 10
- OBJ face-index errors: 0
- Non-quad faces: 0

## Added door placeholders
Ground floor:
- Garage to foyer
- Foyer to gym
- Guest bathroom
- Laundry
- Guest bedroom

Upper floor:
- Wardrobe to ensuite
- West corridor to wardrobe
- Master bedroom
- Master bedroom to lounge
- Linen/storage

The door leaves are represented partially open as simple thin box geometry. The gym-to-kitchen opening remains a pass-through and intentionally has no door leaf.

## Validation
The committed file was fetched again from GitHub after creation. All 948 faces have four indices, and every referenced vertex index is within the 1–1,264 vertex range. This confirms OBJ index integrity only; it does not prove architectural code compliance, structural adequacy, watertightness, or collision-free geometry.

## Remaining Step 3 work
1. Review the complete internal partition layout and confirm every room has a sensible access path.
2. Check door swing clearances and adjust any door panels that intersect nearby walls or circulation.
3. Review roof edge, upper-floor wall junctions, terrace edges, and openings for obvious gaps or overlaps.
4. Run a final whole-house geometry audit and publish a Step 3 completion report.

## Not started
Textures, final materials, decorative detailing, furniture, and presentation lighting remain reserved for Step 4 and Step 5.
