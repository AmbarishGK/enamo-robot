# enamo-robot

An open-source robot that does weird stuff.

The goal of this repo is to learn. Every part is built step by step, so that I (and anyone who reads this repo) can explain how each part works and why it was done that way. Nothing here is copied in blindly.

## First build: a strandbeest

A strandbeest is a walking machine that uses the Jansen linkage. A turning crank moves a set of rods, and the foot traces a path that looks like walking. No leg motors, just one crank per side.

This version uses:

- ESP32 board as the brain
- Two geared DC motors with encoders (one per side, for steering)
- TB6612FNG motor driver
- 2S LiPo battery with a buck converter for 5 V
- 3D printed legs and frame

## Status

Just started. Nothing is built yet.

## How to follow along

The plan is in [docs/learning-roadmap.md](docs/learning-roadmap.md). Each step says what to build, what idea it teaches, what to read, and how to check that it works. A step is only done when its check passes and its questions can be answered without looking.

## Licence

Not picked yet. Choosing one is step 0 of the roadmap.
