# Stage 5 — Advanced material response and lighting surfaces

## Changes
- Tuned the Glass material for clearer, cooler architectural glazing with higher specular response and lower opacity.
- Tuned Water for a deeper blue pool surface and stronger specular highlights.
- Refined DarkMetal, Steel and WarmMetal specular response for more convincing metal appearance.
- Added an EmissiveWarm material using the MTL extension `Ke`.
- Reassigned 27 dedicated light diffuser / garden lantern objects to EmissiveWarm. Pillow, keyboard and other SoftWhite objects remain unchanged.

## Model integrity
Only material assignments were changed in the OBJ; no vertex, UV or face geometry was edited. The new material is defined in the referenced MTL.

## Renderer caveats
- MTL `Ke` is an extension and may be ignored by some importers; actual illumination still requires renderer light sources.
- Glass transparency depends on blend mode, depth sorting and renderer settings.
- Water remains a static surface; no animated waves, refraction or reflection probes were added.
- No rendered viewport inspection was performed.
