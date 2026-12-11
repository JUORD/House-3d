# M13 — U-shaped stair geometry validation

Status: **PRELIMINARY GEOMETRY PASS — coordination hold before construction mesh**

## Coordinate contract
- Units: metres; world coordinates; X is width, Y is depth, Z is elevation.
- Ground slab top: Z=0.18 m.
- Upper slab top: Z=3.78 m.
- Floor-to-floor rise: 3.60 m.

## Proposed stair geometry
- Type: U-shaped / switchback stair, two parallel flights and one intermediate landing.
- Total risers: 20.
- Riser height: 3.60 / 20 = **0.18 m (180 mm)**.
- Each flight: 10 risers; 9 treads.
- Tread going: **0.28 m**.
- Flight horizontal run: 9 × 0.28 = **2.52 m**.
- Clear flight width: **1.00 m** each.
- Central separation: **0.20 m**.
- Combined flight width: **2.20 m**.
- Intermediate landing depth: **1.10 m**.
- Total stair footprint: **2.20 × 3.62 m** (7.964 m²).
- Reserved M11 core: X=12.20..15.40, Y=8.50..13.50 (3.20 × 5.00 m).
- Proposed stair footprint: X=12.70..14.90, Y=8.80..12.42.
- Remaining nominal clearance inside reserved core: 0.50 m left/right combined as 0.50 m each side? Actual side margins are 0.50 m on both sides in X; Y margins are 0.30 m at front and 1.08 m at rear.

## Elevations
- Start: Z=0.18 m.
- Intermediate landing: Z=1.98 m.
- Upper arrival: Z=3.78 m.
- Each riser: 0.18 m.
- Flight 1 climbs toward +Y; flight 2 returns toward -Y.

## OBJ validation
- File is a dimensioned planning wireframe, not a finished stair solid.
- It contains plan perimeters, the reserved core, and 18 tread/nosing reference lines (9 per flight).
- The model intentionally avoids assigning stringers, handrails, balustrades, finishes, or structural thickness.

## Coordination issues — do not ignore
1. M11 upper-floor stair/landing zone currently sits at X=9.20..13.80, Y=12.80..16.80. This does **not** align with the ground-floor stair core. The upper stair/landing zoning must be revised to the proposed X/Y footprint before M12 openings are finalized.
2. M09 upper slab is currently a continuous solid slab. A real stairwell opening must be cut or the slab must be split into separate panels. Do not place a stair through an intact slab.
3. The 2.20 × 3.62 m opening envelope is only a starting coordination envelope. Final clear opening must account for headroom, edge beams, finishes, and stair/guard construction.
4. A 1.00 m flight and 1.10 m landing are conceptual dimensions, not verified against local code or accessibility requirements.
5. Verify headroom along both flights, landing clearances, door swings, circulation, and structural support with a local architect/structural engineer.

## Decision
M13 geometry is internally consistent with the 3.60 m floor-to-floor height and fits inside the reserved ground-floor stair core. It is **not yet approved for construction**. Next: revise M11 upper stair zone, coordinate the stairwell void through M09, and only then create the detailed stair mesh and finalize M12 door/window openings.
