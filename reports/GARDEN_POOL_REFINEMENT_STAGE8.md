# Stage 8 — Garden and pool refinement

## Source
- `models/furnished/STEP4_materials-furniture-v16.obj`
- Source counts: 7264 vertices, 20208 UVs, 4838 faces, 746 objects.

## Added outdoor geometry (25 objects)
- Four inset pool waterline tile strips.
- Rear and east-side stone deck strips and a corner pad.
- A narrow drainage channel behind the pool.
- A three-step stainless-style pool ladder with two uprights and a top grip.
- Nine stepping stones across the rear garden.
- A narrow raised rear planting bed with soil surface.

## Placement safeguards
- Additions stay in the rear garden bounds (approximately X 10–21, Y 23–29).
- Pool shell and water placeholder were retained unchanged.
- No existing privacy wall, pool coping, terrace, or house geometry was moved.
- Materials reuse existing names: Tile, Stone, DarkMetal, Steel, Concrete, Soil.

## Geometry
Each addition is an independent closed rectangular mesh with 8 vertices, 6 quad faces and 24 UV coordinates.

## Limitations
The pool water remains a geometric surface; realistic water requires renderer-specific shader/refraction. The planting bed is prepared geometry without newly generated plants. No rendered viewport inspection was performed.
