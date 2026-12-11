# Step 3 — Architectural Geometry Progress v7

## Update
Added simple glazing placeholder panels inside the existing exterior window and rear sliding-door openings. These panels are geometry placeholders only. Glass transparency, reflections, frame finishes, and material assignments are deliberately deferred to Step 4.

## Model
- File: `models/blockout/STEP3_architectural-geometry-v7.obj`
- Units: metres
- Vertices: 1,352
- Quad faces: 1,014
- Named objects: 169
- Glass/window placeholder objects: 12
- Invalid face indices: 0
- Non-quad faces: 0

## Included glazing locations
- Ground-floor front living glazing
- Ground-floor rear garden window and sliding opening
- Ground-floor left-side window
- Ground-floor gym, kitchen, and living side windows
- Upper-floor front master window
- Upper-floor rear lounge window
- Upper-floor ensuite and master side windows

## Validation
The committed v7 OBJ was fetched from GitHub after creation. Every face is a quad and all face indices point to existing vertices. The panels are positioned within the previously defined apertures using small clearances from the sill/head and jamb geometry.

This is a basic geometry/index validation, not a full CAD collision, weatherproofing, safety-glazing, or structural review.

## Remaining Step 3 work
- Inspect room access and door swing clearances.
- Review wall intersections and roof/terrace edges.
- Perform final whole-model geometry audit.
- Publish the Step 3 completion report only after those checks.

Textures and final glass materials remain deferred to Step 4.
