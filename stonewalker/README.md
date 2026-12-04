# Stonewalker AI Room — WebGL v5 Package

This package preserves the stable rigged v4 build and adds the v5 WebGL migration plan.

Use `index.html` to run the current stable rigged AI room.

The next code pass should replace the canvas triangle renderer with:
- GPU mesh buffers
- shader rig deformation
- perspective camera
- shared cloned actor draws
- WebXR-ready renderer structure

## Controls in current stable build
- WASD camera
- Mouse drag look
- Q/E height
- Space call pulse
- +/- actors
- L quality
- P pause AI
- R reset
- F1 diagnostics
