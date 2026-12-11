# STEP 4 — Materials and furniture v1

## Materials
Created `materials/house-modern-v1.mtl` with 12 named material definitions:
white exterior paint, concrete, stone, wood, dark metal, glass, grass, pool water, fabric, upholstery, ceramic and black finish.

Existing architectural objects now receive material assignments through `usemtl` groups. Glass and water use preliminary opacity/specular settings; renderer support varies.

## Furniture added
- Ground living room: sofa, arms, coffee table, TV console and screen.
- Dining: table, four legs and six chairs.
- Kitchen: counter, island, island top and tall cabinet.
- Guest bedroom: bed, mattress, headboard and nightstand.
- Gym: treadmill placeholder and bench.
- Master suite: bed, mattress, headboard, bedside table, PC desk, monitor and tower.
- Walk-in wardrobe and ensuite vanity, sink and shower tray.
- Upper lounge: sofa and table.
- Rear terrace: outdoor table and bench.

Furniture is intentionally simple block geometry to establish scale and placement before detailed modeling. No room plan or structural geometry has been intentionally changed.

## Validation
The model contains the original v14 architecture plus 45 furniture objects. All furniture objects are closed six-face box meshes with quad faces. Validate the committed OBJ face indices and material-library path after fetch.
