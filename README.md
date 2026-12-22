# enamo-robot

An open-source robot that does weird stuff.

The goal of this repo is to learn. Every part is built step by step, so that I (and anyone who reads this repo) can explain how each part works and why it was done that way. Nothing here is copied in blindly.

## First build: a strandbeest

A strandbeest is a walking machine that uses the Jansen linkage. A turning crank moves a set of rods, and the foot traces a path that looks like walking. No leg motors, just one crank per side.

It is built in simulation first (MuJoCo), then for real with:

- ESP32 board
- Two geared DC motors with encoders (one per side, for steering)
- TB6612FNG motor driver
- 2S LiPo battery with a buck converter for 5 V
- 3D printed legs and frame

## Folder layout

```
docs/                  roadmap and notes
robots/strandbeest/
  sim/                 MuJoCo model
  hardware/            CAD, print files, wiring
  firmware/            ESP32 code
control/               controllers, shared by sim and real
backends/
  sim/                 runs the robot in MuJoCo
  real/                talks to the ESP32
```

The same controller code drives both the sim and the real robot. Why this helps is explained in the roadmap.

## Status

Just started. Folders are empty except for a short README in each.

## How to follow along

The plan is in [docs/learning-roadmap.md](docs/learning-roadmap.md). Each step says what to build, what idea it teaches, what to read, and how to check that it works. A step is only done when its check passes and its questions can be answered without looking.

## Licence

Not picked yet. Choosing one is step 0 of the roadmap.
