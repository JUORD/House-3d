# M06 — Floor levels and total-height datum validation

Status: **Reference markers created; vertical values cross-checked against M02/M03 source geometry.**

## Vertical level schedule
| Datum | Elevation |
|---|---:|
| Ground / site datum | Z = 0.00 m |
| Ground-floor top / upper-floor base | Z = 3.60 m |
| Upper-floor top | Z = 6.90 m |
| Preliminary overall massing height | 6.90 m |

- Ground-floor block height: 3.60 m.
- Upper-floor block height: 6.90 - 3.60 = 3.30 m.
- The level difference is internally consistent with the M02 and M03 model files.
- The marker OBJ includes a datum mast and three distinct level markers outside the house footprint.

## Coordinate consistency audit — important
The source files currently use two coordinate conventions:
- M02 ground-floor block is authored locally at X=0..14, Y=0..16.
- M03 upper-floor block is authored at X=1..13, Y=0..12.
- M04 and M05 were authored using a provisional site placement with the ground floor at X=8..22, Y=5..21.

For a combined site assembly, apply the same translation **(+8 m X, +5 m Y, 0 m Z)** to both M02 and M03:
- M02 then occupies X=8..22, Y=5..21.
- M03 then occupies X=9..21, Y=5..17.
- This matches the placement assumed by M04 and M05.

Do not apply that translation twice. The original M02/M03 files remain unchanged; this report records the assembly transform needed to align them with the site-positioned M04/M05 files.

## Acceptance checks
- Vertical arithmetic: 3.60 + 3.30 = 6.90 m — PASS.
- Datum markers are outside the house footprint — PASS.
- Level references are explicit and independently named in OBJ groups — PASS.
- Cross-file placement requires the documented XY translation — PASS WITH ASSEMBLY NOTE.

## Qualifications
These are preliminary massing levels, not verified finished-floor levels, slab thicknesses, parapet heights, or structural elevations. The final architectural sections must distinguish finished floor, structural slab, ceiling, roof build-up, and parapet elevations. A local architect/engineer must validate all construction dimensions.

## Acceptance
M06 passes as a vertical-reference blockout with a documented coordinate-alignment requirement. Next: M07 — review and consolidate the complete primitive blockout before beginning the shell stage.
