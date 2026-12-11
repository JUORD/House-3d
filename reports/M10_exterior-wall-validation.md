# M10 — Exterior wall solids validation

Status: **Created; dimensions and OBJ indices validated.**

## Modeling assumptions
- Exterior wall thickness: 0.20 m, provisional architectural modeling value.
- Walls are separate closed rectangular-prism components.
- No internal partitions, finish layers, insulation, lintels, beams, or roof slab are included.
- Ground-floor wall bases align with the top of M08 slab at Z=0.18 m; wall tops meet the next floor datum at Z=3.60 m.
- Upper-floor wall bases align with M09 upper slab top at Z=3.78 m; wall tops reach Z=6.90 m.

## Ground-floor perimeter
- Outer bounds: X=8..22, Y=5..21.
- Front wall: X=8..22, Y=5..5.2.
- Rear wall: X=8..22, Y=20.8..21.
- Left wall: X=8..8.2, Y=5.2..20.8.
- Right wall: X=21.8..22, Y=5.2..20.8.
- Wall height: 3.42 m.
- Net solid wall-run length before openings: 59.2 m.
- Approximate solid volume: 40.4928 m³.

## Upper-floor perimeter
- Outer bounds: X=9..21, Y=5..17.
- Front wall: X=9..21, Y=5..5.2.
- Rear wall: X=9..21, Y=16.8..17.
- Left wall: X=9..9.2, Y=5.2..16.8.
- Right wall: X=20.8..21, Y=5.2..16.8.
- Wall height: 3.12 m.
- Net solid wall-run length before openings: 47.2 m.
- Approximate solid volume: 29.4528 m³.

## OBJ structure and checks
- Eight independent wall prisms.
- 64 vertices, 48 quad faces.
- Face indices are 1-based and remain within the vertex range.
- Ground and upper walls are separate object/group names.
- Wall solids meet slab datums without being embedded through the M08/M09 slabs.

## Opening strategy (M12)
These are intentionally continuous wall solids at M10. Before M12, define exact door/window schedules on each facade. M12 must replace the affected wall segments with split solids around true openings; do not merely place dark rectangles over intact walls. Reserve openings for:
- Main entrance door and garage access on the ground-floor front/side as finalized in the circulation plan.
- Large living/dining glazing and private rear openings.
- Upper-floor bedroom glazing and any balcony/terrace access.
No opening dimensions or locations are claimed as finalized in this milestone.

## Duplicate-geometry controls
- Hide/retire M02 ground-floor full-height massing block.
- Hide/retire M03 upper-floor massing block.
- Keep M08 and M09 slabs; do not duplicate slab volumes inside wall geometry.
- M04 terrace placeholder remains retired when M09 terrace slab is active.

## Acceptance and limitations
M10 passes as a dimension-only perimeter shell. The 0.20 m wall thickness and wall elevations are provisional and not structural specifications. A local architect/structural engineer must verify code, climate, insulation, support, wind/seismic loads, and construction details. Next: M11 room partitions and room-coordinate audit, with the room program fitted inside this shell before M12 openings are cut.
