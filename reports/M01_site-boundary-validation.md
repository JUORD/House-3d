# M01 — Site boundary validation

Status: created and dimension-checked.

## Geometry
- File: models/blockout/M01_site-boundary.obj
- Shape: closed rectangular wireframe (four vertices, four line segments).
- Units: metres.
- Coordinate frame: site origin at the front-left plot corner.
- X extent: 0 to 30 m = 30 m.
- Y extent: 0 to 30 m = 30 m.
- Z: 0 m throughout.
- Expected plot area: 900 m² (conceptual plan area).

## Checks
- Vertex count: 4.
- Boundary segment count: 4.
- Opposite sides: 30 m each.
- Diagonals: 42.4264 m each.
- Closed outline: yes.
- Self-intersections: none.
- Building placement: intentionally not included in M01. Setbacks and building position have not yet been decided.

## Coordinate-frame clarification
M01 defines the site coordinate frame. The previously specified building dimensions (14 × 16 m ground floor; 12 × 12 m upper floor) are building-local dimensions. Their placement within the plot will be assigned in a later milestone after setbacks/access are decided. Do not assume the building starts at the plot origin.

## Acceptance
M01 passes as a dimension-only site boundary. It is not a surveyed land parcel or a construction/site plan.
