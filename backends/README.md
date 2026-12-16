# backends

A backend connects the shared robot interface to one place where the robot runs.

- `sim/` runs the robot in MuJoCo
- `real/` talks to the ESP32 on the real robot

Both backends give the same interface. The plan, to be designed in roadmap step 6:

- Commands in: left crank speed, right crank speed, stop
- Readings out: left and right crank angle and speed, and the time of the reading

If a controller works with one backend and not the other, the difference is the sim to real gap, and that is something to study, not hide.
