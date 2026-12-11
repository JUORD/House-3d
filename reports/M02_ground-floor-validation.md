# M02 — Ground-floor massing validation

Status: **Created; dimensional checks pass.**

## Scope
A single closed rectangular-prism block only. No rooms, openings, stairs, furniture, materials, or facade details.

## Coordinate contract
- OBJ units: metres (1 unit = 1 m).
- X: width; Y: depth; Z: height.
- Local origin: front-left-bottom corner of the ground-floor block.

## Target bounds
- X: 0.0 to 14.0 m — width 14.0 m.
- Y: 0.0 to 16.0 m — depth 16.0 m.
- Z: 0.0 to 3.6 m — preliminary blockout height 3.6 m.
- Footprint: 14 × 16 = 224 m².
- Bounding-box volume: 14 × 16 × 3.6 = 806.4 m³.
- Vertices: 8.
- Quad faces: 6.
- Mesh type: closed rectangular prism.

## Validation
The eight vertices define exactly the target minimum and maximum coordinates on all three axes. The six quad faces close the prism. The 3.6 m height is a provisional visualization parameter, not an approved floor-to-floor or structural height. It must be reviewed when clear room heights, slab thicknesses, ceiling services, and stair geometry are defined.

## Placement note
This file uses building-local coordinates. Placement of the building footprint inside the 30 × 30 m site is a separate decision and is not implied by this file.

## Acceptance
M02 passes as a dimension-only massing primitive. Proceed to M03 only after reviewing the dimensions and provisional height.
