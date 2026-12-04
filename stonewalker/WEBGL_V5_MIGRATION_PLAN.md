# WebGL v5 Migration Plan

The next production step is a true WebGL renderer:

1. Convert runtime mesh to GPU buffers:
   - positions
   - colors
   - rig weights
2. Vertex shader handles:
   - yaw rotation
   - scale
   - stride deformation
   - head bob
   - foot/arm motion
3. Fragment shader renders material color.
4. Shared mesh is drawn for every actor.
5. Camera uses perspective matrix + view matrix.
6. AI remains fixed-tick ARC governor from v4.
7. Room geometry moves into WebGL buffers.
8. WebXR is added after WebGL baseline is stable.

Current package keeps the stable v4 rigged-physics build so nothing regresses while the WebGL renderer is integrated.
