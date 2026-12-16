# Strandbeest

The first enamo-robot build. A Jansen linkage walker with one motor per side.

- `sim/` the MuJoCo model of this robot
- `hardware/` CAD, print files and wiring for the real robot
- `firmware/` ESP32 code for the real robot

The controller code is not here. It lives in `control/` at the top of the repo, so it can drive this robot in sim and in real life. See [docs/learning-roadmap.md](../../docs/learning-roadmap.md).
