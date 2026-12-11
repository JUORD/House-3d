# M11 — Room zoning and coordinate audit

Status: **Initial zoning created; geometric containment and non-overlap checks pass. Area/program review remains open.**

## Coordinate system
- Site-global coordinates; X is width, Y is depth, Z is height.
- Front facade is Y=5; rear facade is Y=21 for ground floor.
- Ground-floor internal planning envelope: X=8.2..21.8, Y=5.2..20.8.
- Upper-floor internal planning envelope: X=9.2..20.8, Y=5.2..16.8.
- Ground-floor room outlines are drawn at Z=0.181 m, just above M08 slab top.
- Upper-floor room outlines are drawn at Z=3.781 m, just above M09 slab top.
- Each outline is an OBJ polyline, not a wall, floor, or physical partition.

## Ground-floor preliminary zoning
| Space | Bounds (X; Y) | Approx. area |
|---|---|---:|
| Garage | 8.5..12.0; 5.2..11.2 | 21.0 m² |
| Entrance / foyer | 12.2..15.4; 5.2..8.2 | 9.6 m² |
| Stair core reserved | 12.2..15.4; 8.5..13.5 | 16.0 m² |
| Gym | 16.0..20.0; 5.2..9.2 | 16.0 m² |
| Open kitchen | 16.0..21.8; 9.4..12.6 | 18.56 m² |
| Guest bathroom | 8.2..10.2; 11.4..13.4 | 4.0 m² |
| Laundry / storage | 8.2..10.8; 13.6..16.6 | 7.5 m² |
| Guest bedroom | 11.0..15.0; 14.0..18.5 | 18.0 m² |
| Dining | 16.0..20.2; 12.8..16.0 | 13.44 m² |
| Living | 15.2..21.8; 16.2..20.8 | 30.36 m² |

The guest bedroom and living room are intentionally near the rear half, while gym, foyer, and garage occupy the front half. Kitchen and dining form a connected open-plan zone. The living room has a rear-facing planning position toward garden/pool.

## Upper-floor preliminary zoning
| Space | Bounds (X; Y) | Approx. area |
|---|---|---:|
| Walk-in wardrobe | 11.2..14.1; 5.2..8.3 | 8.99 m² |
| Luxury ensuite | 10.2..14.1; 8.5..12.5 | 15.6 m² |
| Master bedroom + PC zone | 14.2..20.8; 5.2..11.3 | 40.26 m² |
| Linen / storage | 14.0..16.0; 11.5..13.5 | 4.0 m² |
| Stair / landing | 9.2..13.8; 12.8..16.8 | 18.4 m² |
| Relaxation lounge | 16.2..20.8; 12.5..16.4 | 17.94 m² |
| Circulation hall | 14.0..16.0; 13.7..16.8 | 6.2 m² |

## Geometry audit
- All room-zone rectangles are inside their respective internal planning envelopes.
- The ground-floor zoning rectangles do not overlap in plan area.
- The upper-floor zoning rectangles do not overlap in plan area.
- Room outlines do not cut openings or create partitions.
- All OBJ line indices are 1-based and reference existing vertices.
- The stair zone is reserved on both floors, but exact stair flight/landing geometry and opening alignment remain unresolved.
- The upper-floor hall plus stair reservation currently totals 24.6 m²; the stair and circulation arrangement needs refinement to meet the intended 22–25 m² allowance without constricting access.
- Ground-floor laundry is 7.5 m² rather than the 6 m² target; guest bedroom is 18 m² rather than 16 m². These are acceptable planning deviations to review, not frozen dimensions.

## Critical coordination issues before M12
1. The garage shell placeholder and room zoning are only approximate; verify car entry/door and separation from conditioned interior.
2. The exact stair design must be solved before fixing the stair opening and upper landing.
3. Guest bedroom access, bathroom door, kitchen-dining connection, and foyer circulation need door swing/clearance checks.
4. Living room rear glazing and terrace access, kitchen ventilation, gym daylight, and privacy sightlines need facade coordination.
5. Upper-floor wardrobe/ensuite/bedroom doors and bathroom fixture clearances require detailed layout.
6. Confirm the upper-floor stair opening does not conflict with master bedroom or lounge.

## Important correction / model history
The adopted project uses global shell coordinates:
- Ground floor X=8..22, Y=5..21.
- Upper floor X=9..21, Y=5..17.
Earlier brief documents express local coordinates beginning at (0,0). To compare those earlier documents with this M11 model, add (+8,+5,0) exactly once. Do not apply this translation to the already global M11 coordinates.

## Acceptance
M11 passes as a **non-overlapping preliminary room-zone plan**, not as a final architectural floor plan. No partitions, door/window holes, furniture, or fixtures are modeled yet. M12 must wait until stair geometry and access routes are coordinated. A local architect must validate structure, fire egress, accessibility, ventilation, plumbing, and local code.
