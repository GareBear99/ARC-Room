# Stonewalker AI Room

Two builds of the same room live here. Both are separate applications from ARC-Room.

## v4 — stable rigged build (canvas renderer)

`index.html` — the current stable rigged AI room. It uses a canvas triangle
renderer with manual 3D projection. Use this one when you want the stable build.

Controls: WASD camera, mouse drag look, Q/E height, Space call pulse,
+/- actors, L quality, P pause AI, R reset, F1 diagnostics.

## v5 — true WebGL build (GPU rig deformation)

`Stonewalker_WebGL_v5.html` — the WebGL v5 build. This is the migration plan,
now built: a real WebGL renderer with GPU mesh buffers, shader rig deformation
(vertex shader), and a perspective camera. OBJ-first: 333K source faces
reduced to 1,500 GPU triangles at runtime. Planted stride, head bob, body sway,
turn smoothing, wall collision, separation physics, soft rig deformation via
vertex shader.

Controls: WASD move camera, mouse drag look around, Q/E height, F1 diagnostics,
Space call pulse, +/- add/remove, R reset, P pause AI.

## Migration plan

`WEBGL_V5_MIGRATION_PLAN.md` is the plan the v5 build implements. WebXR comes
after the WebGL baseline is stable.
