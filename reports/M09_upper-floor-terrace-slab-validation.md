# M09 — Upper-floor and rear-terrace slab validation

Status: **Created; footprint, elevation, adjacency, and mesh-index checks pass.**

## Shared vertical specification
- Bottom elevation: Z=3.60 m.
- Top elevation: Z=3.78 m.
- Provisional thickness: 0.18 m.
- The two slabs are adjacent in plan and share the same vertical datum.

## Upper-floor slab
- Bounds: X=9..21, Y=5..17.
- Dimensions: 12 × 12 m.
- Plan area: 144 m².
- Thickness: 0.18 m.
- Volume: 25.92 m³.
- Eight vertices and six quad faces.

## Rear-terrace slab
- Bounds: X=8..22, Y=17..21.
- Dimensions: 14 × 4 m.
- Plan area: 56 m².
- Thickness: 0.18 m.
- Volume: 10.08 m³.
- Eight vertices and six quad faces.

## Combined checks
- Combined plan area: 144 + 56 = 200 m².
- Combined geometric volume: 25.92 + 10.08 = 36.00 m³.
- Upper slab rear edge and terrace front edge both lie at Y=17.
- Their plan regions meet along a shared boundary; they do not overlap in plan area.
- Both slab footprints are contained within the ground-floor roof outline X=8..22, Y=5..21.
- Top elevation 3.78 m is 0.18 m above the provisional 3.60 m roof datum. Upper-floor wall elevations must be coordinated from the slab top, not blindly copied from the old M03 massing block.

## Replacement / duplicate-geometry rule
- M03 is a full-volume upper-floor massing placeholder from Z=3.60 to 6.90 m. Hide or retire M03 when using this slab plus later walls and roof components.
- M04 terrace placeholder has a 0.15 m thickness and occupies the same terrace footprint. Hide or retire M04 when using the M09 terrace slab; do not overlay both.
- M08 ground-floor slab remains a separate component. The M02 full-volume massing block must be hidden/retired in the detailed shell assembly to avoid overlapping internal geometry.

## Limitations
The 0.18 m slab thickness is a modeling assumption only, not structural advice or an engineered specification. No reinforcement, beams, cantilevers, waterproofing, drainage falls, thermal/acoustic layers, balustrades, or service penetrations are modeled. Structural spans and support conditions require local engineering.

## Acceptance
M09 passes as two separate dimension-only slab components. Next: M10 — exterior wall solids, with wall thickness, heights, and opening strategy established before room partitions.
