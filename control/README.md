# control

Controllers, written once and used for both sim and the real robot.

A controller only talks to the robot interface (see `backends/README.md`). It never imports MuJoCo and never talks to the ESP32 directly. That is what lets the same file run in both places.

First controllers to write: keyboard drive, then "walk straight" using crank angle feedback. Built in roadmap step 6, then reused in step 13.
