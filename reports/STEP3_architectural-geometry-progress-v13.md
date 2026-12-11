# STEP 3 — v13 final junction cleanup

## Final corrections
- Guest bathroom L-junction: shortened the horizontal return to meet the vertical wall face-to-face instead of penetrating it.
- Guest bedroom L-junction: adjusted the horizontal wall start to meet the vertical wall without volumetric overlap.
- Terrace parapet corners: shortened the side parapets and rear parapet to meet flush rather than overlap through each other.
- Preserved the corrected door leaves, glazing, stair geometry, partition heights, wall corners and global OBJ indexing from v12.

## Final integrity checks
The saved file is re-fetched and checked for:
- all face indices within the vertex range;
- quad-only faces;
- preservation of all ten door leaves and rear sliding-door glass.

## Remaining limitation
This pass addresses the identified geometry faults in the blockout. It does not replace a full visual inspection in a 3D editor or structural/code review.
