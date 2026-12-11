# Stage 6 — Exterior architectural refinement

## Source
- `models/furnished/STEP4_materials-furniture-v14.obj`
- Source blob: `9381d9eb6176977195813d73c276bd61d7dc5a79`

## Added geometry
- One floating white sunshade above the ground-floor front living glazing.
- Two dark-metal support brackets.
- Three slim vertical white fins in front of the upper master glazing, spaced to preserve broad glazed openings.
- Two dark-metal longitudinal side beams and four wood pergola blades over the rear terrace.

## Geometry approach
All additions are independent closed box meshes with quad faces and UV coordinates. Existing geometry and material assignments are retained. The new parts use existing `WhitePaint`, `DarkMetal`, and `Wood` materials; no MTL edits are required.

## Validation
- Source vertices: 6976
- Added vertices: 96
- Source faces: 4622
- Added faces: 72
- Source objects: 710
- Added objects: 12
- New faces are all quads.
- New vertex and UV indices are sequential and refer to newly appended data.
- No rendered viewport inspection has been performed. The pergola clearance and fin appearance should be visually checked in the target 3D viewer.
