# M07 — Complete primitive blockout review

Status: **Assembly generated; dimensional and spatial audit passed with documented assumptions.**

## Reviewed source milestones
- M01: 30 × 30 m site boundary.
- M02: 14 × 16 × 3.60 m ground-floor mass.
- M03: 12 × 12 × 3.30 m upper-floor massing, option B.
- M04: 14 × 4 m rear terrace placeholder and 10 × 4 m rear pool placeholder.
- M05: 3.5 × 6 m single-car garage zone and 3.5 × 5 m driveway.
- M06: vertical datum markers at 0.00, 3.60, and 6.90 m.

## Coordinate normalization
The original M02 and M03 files are authored in a local building frame. The site-positioned M04/M05 files use the global plot frame. The M07 assembly applies a single translation of (+8 m X, +5 m Y, 0 m Z) to M02 and M03 only.

Normalized footprints:
- Site: X=0..30, Y=0..30.
- Ground floor: X=8..22, Y=5..21.
- Upper floor: X=9..21, Y=5..17.
- Terrace: X=8..22, Y=17..21.
- Pool: X=10..20, Y=23..27.
- Garage zone: X=8.5..12, Y=5..11.
- Driveway: X=8.5..12, Y=0..5.

## Geometry and clearance checks
- Ground floor area: 14 × 16 = 224 m².
- Upper floor area: 12 × 12 = 144 m².
- Total enclosed gross area: 368 m².
- Terrace plan zone: 14 × 4 = 56 m².
- Pool plan zone: 10 × 4 = 40 m².
- Garage plan zone: 3.5 × 6 = 21 m².
- Driveway plan zone: 3.5 × 5 = 17.5 m².
- Pool is 2 m behind the ground-floor rear edge and 3 m from the rear plot boundary.
- Upper floor is fully inside the ground-floor plan footprint.
- Terrace touches the upper-floor rear boundary at Y=17 but has no plan-area overlap with it.
- Driveway meets the garage entrance plane at Y=5.
- Garage zone is inside the ground-floor footprint and is a room allocation marker, not an additional external mass.
- Vertical level arithmetic: 0.00 → 3.60 → 6.90 m; upper block height = 3.30 m.

## Interpretation notes and known limitations
1. The garage volume is intentionally nested inside the opaque ground-floor massing box. It identifies reserved space; it is not yet a visible carved garage opening. The actual opening and room walls belong to the shell stage.
2. Datum markers are reference geometry located outside the building. Their nested marker/mast geometry is intentional and may be visually hidden in solid shading.
3. The terrace is a conceptual roof-deck zone, not a verified structural slab or waterproofed terrace.
4. Pool block height is a visual placeholder only, not water depth or excavation depth.
5. Plot placement (house X=8..22, Y=5..21) is a preliminary composition assumption, not a verified legal setback.
6. No detailed turning-radius test has been made for a specific vehicle; the driveway currently represents straight access only.
7. The model has no room partitions, wall thicknesses, door/window openings, stair, or structural grid yet.

## M07 acceptance decision
**PASS — primitive massing is internally consistent enough to begin shell planning**, subject to the assumptions and limitations above. Before shell geometry is built, the next step is M08: ground-floor slab geometry. The slab must use the normalized global footprint X=8..22, Y=5..21 and must not duplicate the full-height M02 mass block in the final detailed assembly.

## Next
M08 — create the ground-floor slab as a separate thin solid, with its thickness explicitly marked as provisional and its top elevation coordinated with the ground datum.
