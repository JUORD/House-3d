# House-3d — Progressive Modeling Roadmap

## Core rule
Build from measured primitives to architectural geometry, then details, furniture, materials, and presentation. Never add visual detail to an unverified stage. Every milestone must have measurable acceptance checks before the next begins.

No generated images are used as geometry or measurement sources. Geometry is created from coordinates and dimensions.

## Fixed design brief
- Plot: 30 × 30 m.
- Ground-floor footprint: 14 × 16 m (224 m² gross).
- Upper-floor massing: 12 × 12 m (144 m² gross), centered in X and set back 4 m from the rear in the current concept.
- Rear terrace: nominal 14 × 4 m (up to 56 m² before exclusions).
- Modern two-storey house; white facade and large glazing.
- Private rear pool; one-car garage.
- Master bedroom and PC setup share one room.
- OBJ scale: 1 unit = 1 metre.
- Axes: X = width, Y = depth, Z = height. Front is Y=0; rear garden is positive Y.
- Ground footprint: X=0..14, Y=0..16.
- Upper massing: X=1..13, Y=0..12.
- Terrace zone: X=0..14, Y=12..16.

These are concept dimensions, not permit or construction documents. Local code, site setbacks, orientation, soil and structural design remain subject to professional review.

## Quality ladder

### Level 0 — Measurement and coordinate standard
Goal: eliminate ambiguity before modeling.
Tasks:
1. Confirm units, axes, origin, front/rear orientation.
2. Establish building and site bounding boxes.
3. Set floor-to-floor heights, slab thicknesses, wall thickness conventions, and datum levels.
4. Define a naming convention and separate OBJ files by component.
Deliverables: coordinate specification, dimension schedule, validation checklist.
Gate: all dimensions and reference planes are explicit; no conflicting footprint assumptions.

### Level 1 — Primitive blockout only
Goal: test proportions and spatial fit using boxes, planes, and simple prisms only.
Tasks:
1. Plot boundary as a simple wireframe/plane.
2. Ground-floor footprint as one rectangular prism.
3. Upper-floor footprint as a second rectangular prism.
4. Rear terrace as a flat plane/prism.
5. Pool as a rectangular prism.
6. Garage volume as a simple block within the ground-floor program.
7. Floor datum and total height markers.
Restrictions: no furniture, bevels, textures, decorative trim, detailed doors, or windows.
Deliverables: blockout OBJ files and dimension report.
Gate: bounding boxes match specified dimensions; upper-floor setback and terrace are correct; no overlaps or misplaced objects.

### Level 2 — Architectural shell
Goal: turn the blockout into a coherent building shell.
Tasks:
1. Ground and upper floor slabs.
2. External walls with real thickness.
3. Internal partitions after room coordinates are approved.
4. Actual door and window openings (not dark rectangles painted on walls).
5. Stair geometry and floor opening.
6. Roof/parapet and terrace edge.
Deliverables: shell OBJ parts, room-coordinate plan, opening schedule.
Gate: wall thicknesses, openings, clear room dimensions, stair clearance, and floor heights are checked.

### Level 3 — Architectural components
Goal: add functional and facade details.
Tasks:
1. Window frames, mullions, glazing panels.
2. Door leaves, frames, thresholds, handles.
3. Facade cladding and material boundaries.
4. Balcony/terrace balustrades.
5. Roof drainage details and shading elements.
6. Pool basin, coping, steps, and surrounding deck.
7. Boundary/privacy walls and garden paths.
Deliverables: separated component OBJ files.
Gate: components align with shell; no floating, intersecting, or duplicated geometry.

### Level 4 — Furniture and equipment
Goal: furnish the approved spaces with correctly scaled objects.
Tasks:
1. Living and dining furniture.
2. Kitchen cabinets, counters, island, sink, appliances.
3. Guest bedroom and bathroom fixtures.
4. Master bed, bedside tables, wardrobes.
5. PC desk, screens, PC tower, chair, cable-management forms.
6. Luxury bathroom: tub, shower, double vanity, WC enclosure.
7. Gym equipment.
8. Garage equipment and poolside furniture.
Deliverables: furniture OBJ library, room assemblies.
Gate: furniture fits circulation clearances and does not block doors, windows, or access routes.

### Level 5 — High-quality modeling
Goal: refine silhouettes, topology, and visible details.
Tasks:
1. Bevels and controlled edge radii.
2. Refined topology; consistent normals and winding.
3. Realistic joinery, panel gaps, trims, fixtures, and hardware.
4. Refined glazing thickness and frames.
5. Detailed outdoor planting and landscape objects.
6. LOD/optimization only where appropriate, preserving editable source meshes.
Deliverables: high-detail OBJ components and optimized assembly.
Gate: mesh validation, scale validation, normals check, no unintended non-manifold edges on watertight parts, and no severe intersections.

### Level 6 — Materials and presentation
Goal: deliver a polished, organized project.
Tasks:
1. MTL material library with clear names.
2. White facade, glass, concrete, wood, metal, stone, water and landscape materials.
3. Lighting-ready scene organization (lighting itself may be authored in the target application).
4. Final naming, hierarchy manifest, export presets, and screenshots only if later requested.
Deliverables: final OBJ + MTL, component files, README, validation report.
Gate: reopen exports in target applications and verify scale, materials, orientation, and missing-file behavior.

## Small milestone sequence
M00 coordinate and units contract.
M01 site boundary and ground rectangle.
M02 ground-floor bounding box.
M03 upper-floor bounding box and rear setback.
M04 terrace and pool placeholder blocks.
M05 garage placeholder and access clearance.
M06 floor levels and total height markers.
M07 approve primitive blockout.
M08 ground slab.
M09 upper slab and terrace slab.
M10 exterior wall solids.
M11 room partitions and room-coordinate audit.
M12 doors/windows openings.
M13 stair and landing.
M14 roof and parapets.
M15 facade and glazing details.
M16 pool construction and landscape hardscape.
M17 room furniture by room.
M18 high-detail refinement.
M19 materials, export, and validation.

## File organization
- docs/: design decisions, dimensions, acceptance checks.
- models/blockout/: primitive stage OBJ files.
- models/shell/: slabs, walls, stairs, roof.
- models/components/: doors, windows, facade, pool.
- models/furniture/: room-specific furniture.
- models/site/: plot, paths, garden, pool.
- materials/: MTL and texture assets if used.
- reports/: dimensions and mesh validation reports.

## OBJ conventions
- One metre per OBJ unit.
- Consistent world origin and axes across all parts.
- Descriptive object/group names.
- Separate logical components into separate files.
- Avoid negative scale transforms baked inconsistently.
- Check face winding and normals.
- OBJ does not reliably carry scene hierarchy or all modern material features; keep a manifest and MTL alongside the files.

## Current state
The design brief and option B massing have been adopted. Room coordinates and floor heights are not yet fully approved. Start with M00 and M01 only; do not create detailed walls or furniture until the primitive blockout and dimension schedule pass review.
