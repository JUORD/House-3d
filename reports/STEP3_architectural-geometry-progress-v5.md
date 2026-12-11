# STEP 3 — Architectural geometry progress validation (v5)

Status: **Step 3 is in active development.** The model now includes segmented exterior openings, interior door gaps, a coordinated U-shaped stair, stair guards and terrace parapets. This is not yet a construction-ready model.

Latest model: `models/blockout/STEP3_architectural-geometry-v5.obj`

## Verified OBJ structure
- 1,184 vertices
- 888 quad faces
- 148 named objects
- All face indices valid (1..1,184)
- Every face is a quad

## New work since v3
- Added interior door openings to the garage/foyer partition, foyer/gym partition, gym/kitchen pass-through, guest bathroom, laundry/store and guest bedroom partitions.
- Rebuilt stair tread and landing elevations so the first flight meets the intermediate landing and the second flight meets the upper-floor datum:
  - first flight last tread top: Z=1.80 m
  - landing: Z=1.80..1.98 m
  - second flight first tread bottom: Z=1.98 m
  - second flight final tread top: Z=3.60 m
- Added two sloped handrail beams, stair posts and a landing guard.
- Added three simple parapet wall segments around the exposed terrace edges.
- Preserved the previous openings, room arrangement, slabs, site, pool, garage, garden and roof placeholder.

## Remaining Step 3 work
1. Review and refine all interior wall junctions and room-to-room circulation.
2. Add door leaves, frames and swing clearances where useful.
3. Improve roof geometry and terrace edge transitions.
4. Check the stair guard continuity and avoid clashes at the landings.
5. Review the complete model for intersections, missing walls and unintended gaps.

## Engineering disclaimer
The stair, guards, parapets, wall thicknesses, lintels and all structural elements are conceptual geometry. Their dimensions and safety compliance require review by a qualified local architect/engineer. No textures or decorative finishes have been started.
