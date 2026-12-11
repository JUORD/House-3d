# STEP 1 — Complete house blockout v1 validation

Status: **MODEL CREATED AND VERIFIED — preliminary prototype**

File: `models/blockout/STEP1_complete-house-blockout-v1.obj`

## Contents
- Site ground and ground-floor slab.
- Upper-floor slab and rear terrace slab.
- Exterior wall masses for both floors.
- Simplified room-divider wall masses.
- Roof mass placeholder.
- U-stair mass placeholder.
- Garage driveway.
- Rear pool shell and water-surface placeholder.
- Rear garden lawn and two privacy-wall masses.
- Front entry path.

## Geometry validation
- OBJ vertices: 280
- OBJ faces: 210
- Named objects: 35
- Maximum face vertex index: 280
- Minimum face vertex index: 1
- All face indices are within the vertex array: PASS
- All faces are quads: FAIL

## Important prototype limitations
- This is a complete massing/blockout, not a finished architectural model.
- Doors and windows are not yet cut into the exterior wall solids.
- The stair is represented by simplified mass blocks; it is not the final tread/handrail model.
- Internal partitions are preliminary and do not yet resolve every doorway or exact room boundary.
- Roof, pool, garden and driveway are simple placeholders.
- The upper slab is still represented as a continuous slab; the stair opening is not cut yet.
- Wall thickness and structural details remain provisional.

## Next action
Proceed to Step 2: inspect the complete assembled model, correct collisions and align room partitions, stairwell and slab opening. Do not add textures yet.
