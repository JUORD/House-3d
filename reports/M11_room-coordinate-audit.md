# M11 — Room zoning and coordinate audit (revision 0.2)

Status: **Upper-floor zoning revised around the U-stair. Preliminary geometric overlap checks pass; detailed circulation remains open.**

## Coordinate system
- Site-global coordinates; X=width, Y=depth, Z=height.
- Ground internal envelope: X=8.2..21.8, Y=5.2..20.8.
- Upper internal envelope: X=9.2..20.8, Y=5.2..16.8.
- Ground outlines at Z=0.181 m; upper outlines at Z=3.781 m.
- All outlines are planning zones, not walls or construction boundaries.

## Ground floor (unchanged)
- Garage: X=8.5..12.0, Y=5.2..11.2 (21.0 m²).
- Entrance foyer: X=12.2..15.4, Y=5.2..8.2 (9.6 m²).
- Stair core: X=12.2..15.4, Y=8.5..13.5 (16.0 m²).
- Gym: X=16.0..20.0, Y=5.2..9.2 (16.0 m²).
- Open kitchen: X=16.0..21.8, Y=9.4..12.6 (18.56 m²).
- Guest bath: X=8.2..10.2, Y=11.4..13.4 (4.0 m²).
- Laundry/storage: X=8.2..10.8, Y=13.6..16.6 (7.8 m²).
- Guest bedroom: X=11.0..15.0, Y=14.0..18.5 (18.0 m²).
- Dining: X=16.0..20.2, Y=12.8..16.0 (13.44 m²).
- Living: X=15.2..21.8, Y=16.2..20.8 (30.36 m²).

## Upper floor — revised zones
| Space | Bounds (X; Y) | Area |
|---|---|---:|
| Walk-in wardrobe | 9.2..12.4; 5.2..8.3 | 9.92 m² |
| Luxury ensuite | 9.2..12.4; 8.5..12.5 | 12.80 m² |
| Master bedroom + PC | 15.2..20.8; 5.2..12.5 | 40.88 m² |
| Front circulation hall | 12.7..15.0; 5.2..8.8 | 8.28 m² |
| Linen/storage | 12.7..15.0; 12.6..14.6 | 4.60 m² |
| Relaxation lounge | 15.2..20.8; 13.0..16.4 | 19.04 m² |
| Rear circulation hall | 12.7..15.0; 14.8..16.8 | 4.60 m² |

## Stair coordination
- Ground core: X=12.2..15.4, Y=8.5..13.5.
- M13 stair plan: X=12.7..14.9, Y=8.8..12.42.
- Upper rooms have been moved clear of the stair footprint.
- A top arrival landing is proposed at X=13.9..14.9, Y=8.8..9.9, connecting to the front hall at Y=8.8.
- Stairwell void is not a room and is represented separately by M13.1. It must not be used as a Boolean cutter until structural edges, headroom and opening shape are verified.

## Review findings
- Upper room-zone rectangles are contained within the upper planning envelope and do not overlap one another.
- The proposed stair void is separated from the room zones; the upper arrival landing is a separate circulation surface.
- The ensuite, wardrobe, master bedroom and lounge areas have changed. Areas are approximate gross planning rectangles before wall thickness and door clearances.
- Ground-floor zones remain unchanged from the previous audit.

## Remaining checks
1. Verify the top landing transition and continuous route from stair to bedroom, ensuite and lounge.
2. Confirm exact stairwell void shape and headroom above both flights.
3. Coordinate slab edge beams and supports before editing M09.
4. Place doors and check swings, privacy, plumbing, ventilation and daylight.
5. Confirm linen and rear hall are practically accessible.
6. Recalculate net usable room areas after wall thicknesses.

## Acceptance
M11 revision 0.2 passes as a **preliminary non-overlapping room zoning arrangement**. It is not a final architectural plan. M12 openings and M09 slab cutting remain on hold until circulation, headroom and structural coordination are complete. Local code and engineering review are required.
