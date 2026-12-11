# M03 — Upper-floor massing validation (Option B)

Status: **Created; dimensional and placement checks pass.**

## Scope
One closed rectangular-prism block for the upper floor. This is massing only: no slab thickness, room partitions, openings, stairs, facade, furniture, or materials are modeled.

## Global coordinate bounds
- Units: metres (1 OBJ unit = 1 m).
- X: 1.0 to 13.0 m — width 12.0 m.
- Y: 0.0 to 12.0 m — depth 12.0 m.
- Z: 3.6 to 6.9 m — provisional block height 3.3 m.
- Footprint: 12 × 12 = 144 m².
- Bounding-box volume: 12 × 12 × 3.3 = 475.2 m³.
- Vertices: 8.
- Quad faces: 6.
- Mesh: closed rectangular prism.

## Option B placement checks
- Ground-floor footprint: X=0..14, Y=0..16.
- Upper-floor footprint: X=1..13, Y=0..12.
- Side alignment: 1 m inset from each side of the 14 m ground-floor width.
- Rear setback: 16 - 12 = 4 m.
- Front alignment: both footprints begin at Y=0.
- Upper-floor block begins at Z=3.6 m, matching the provisional top of the M02 ground-floor block.
- Upper-floor block top: Z=6.9 m.

## Important height qualification
The 3.3 m upper block height is provisional for visualization. It is not a confirmed clear ceiling height or structural floor-to-floor dimension. Slab thickness, finish build-ups, ceiling services, parapets, and stair headroom are not represented.

## Acceptance
M03 passes as a geometric placement primitive against the approved Option B footprint. The resulting nominal upper footprint is 144 m² and the rear terrace zone remains 4 m deep across the 14 m ground-floor rear width before edge conditions and service exclusions.
