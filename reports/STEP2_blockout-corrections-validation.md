# STEP 2 — Full-house blockout correction and access audit

Status: **PASS for the corrected massing prototype.** This is still a conceptual blockout, not a construction drawing.

## Current corrected model
`models/blockout/STEP2_corrected-house-blockout-v3.obj`

- Vertices: 384
- Quad faces: 288
- Named mesh objects: 48
- Face indices: valid, range 1..384
- All faces are quads.
- The continuous upper slab has been replaced by four bridge masses around the stairwell opening.

## Main corrections
1. **Upper-floor stairwell:** retained an opening envelope X=12.7..14.9, Y=8.8..12.42 (2.20 × 3.62 m; 7.964 m²).
2. **Upper-floor room access:** adjusted the west-side room zoning to add a 1.0 m access corridor serving the walk-in wardrobe and ensuite.
3. **Door placeholders:** left intentional gaps in the simplified partition walls for the wardrobe, ensuite, master bedroom, linen store and lounge circulation.
4. **Room arrangement:** moved the master bedroom boundary clear of the stair opening and provided a direct connection to the front circulation hall.
5. **Slab coordination:** kept the four upper slab bridge blocks outside the stairwell opening.
6. **Stair massing:** both flights and the intermediate landing remain inside the reserved core and opening envelope.

## Revised upper-floor planning zones
| Zone | X range | Y range | Approx. area |
|---|---:|---:|---:|
| Walk-in wardrobe | 9.2–11.6 | 5.2–8.3 | 7.44 m² |
| Ensuite | 9.2–11.6 | 8.5–12.5 | 9.60 m² |
| West access corridor | 11.7–12.7 | 5.2–12.5 | 7.30 m² |
| Front circulation hall | 12.7–15.0 | 5.2–8.8 | 8.28 m² |
| Master bedroom + PC | 15.2–20.8 | 5.2–12.5 | 40.88 m² |
| Linen storage | 11.7–15.0 | 12.6–14.5 | 6.27 m² |
| Rear circulation hall | 11.7–15.0 | 14.6–16.8 | 7.26 m² |
| Relaxation lounge | 15.2–20.8 | 13.0–16.4 | 19.04 m² |

## Explicit limitations / not yet solved
- The stair is still represented by simple mass blocks, not individual finished treads and risers.
- The upper-floor void is a rectangular planning opening, not an engineered slab/beam detail.
- Wall segments and door gaps are simplified; door leaves, frames, swings and actual clear widths are not modeled.
- Some ground-floor partitions remain rough placeholders and require a similar access audit.
- The roof is a mass placeholder. The pool is a simple shell/water block.
- Headroom, structure, fire egress, ventilation, plumbing, accessibility and local code require professional review.

## Next
Step 3 may now improve the physical geometry while preserving the corrected room layout. Textures remain deferred until the geometry is substantially complete.
