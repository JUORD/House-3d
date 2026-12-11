# M08 — Ground-floor slab validation

Status: **Created and checked against the normalized M07 site coordinates.**

## Geometry
- Footprint: X=8..22, Y=5..21.
- Width: 14.00 m.
- Depth: 16.00 m.
- Plan area: 224.00 m².
- Provisional thickness: 0.18 m.
- Bottom elevation: Z=0.00 m.
- Top elevation: Z=0.18 m.
- Geometric volume: 224 × 0.18 = 40.32 m³.
- Mesh: one closed rectangular prism, 8 vertices and 6 quad faces.

## Coordinate and alignment checks
- Slab X bounds exactly match the ground-floor footprint used by M04/M05/M07.
- Slab Y bounds exactly match the ground-floor footprint used by M04/M05/M07.
- Slab bottom aligns with the project ground datum Z=0.00.
- Slab remains within the 30 × 30 m site boundary.
- Garage reserved zone (X=8.5..12, Y=5..11) is inside the slab footprint; slab continuity beneath the garage is intentional at this blockout stage.

## Assembly rule — avoid duplicate solids
M02 is a full-height 14 × 16 × 3.60 m massing box. M08 is a separate slab component. Do **not** overlay M08 on top of the unchanged M02 solid in a detailed model, because the two solids occupy overlapping volume and create duplicate/internal geometry. When transitioning from blockout to shell, retire or hide the full-volume M02 placeholder and retain the M08 slab as the floor component.

## Limitations
The 0.18 m thickness is a modeling assumption only, not an engineered slab specification. No reinforcement, beams, foundations, openings, steps, floor finish, or service penetrations are included. Final slab design depends on structural spans, soil, loads, and local engineering review.

## Acceptance
M08 passes as a dimension-only ground-floor slab component. Next: M09 — upper-floor slab and rear terrace slab, with independent thickness/elevation checks and careful separation from the M03/M04 massing placeholders.
