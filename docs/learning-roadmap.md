# Learning roadmap: strandbeest

Simulation first in MuJoCo, then the real robot. Work through the steps in order. Each step has:

- **Build:** what you make in this step
- **Learn:** the idea behind it
- **Read:** where to start reading
- **Check:** a small test that proves it works
- **Questions:** you should be able to answer these without notes before moving on

Write down what you did and what went wrong in `docs/notes/` as you go. Those notes are part of the project.

## Why sim and real share one controller

The repo is split like this:

- `control/` holds the controllers
- `backends/sim/` and `backends/real/` both give the same small robot interface: crank speeds in, crank angles and speeds out
- `robots/strandbeest/` holds the robot itself: MuJoCo model, CAD, firmware

This helps because:

1. **You write the controller once.** The code that runs in MuJoCo is the same file that runs on the real robot. Only the backend changes.
2. **You can test without breaking parts.** A bad controller falls over in sim, not on your desk.
3. **Differences are easy to find.** If something works in sim and fails on the real robot, the controller is not the cause. Look at the backend, the model, or the hardware. That gap is worth studying on its own.
4. **It grows with the repo.** A new weird robot gets its own folder under `robots/` and can reuse the same `control/` and `backends/` ideas.

To make this work, the ESP32 firmware stays small: set motor speeds, read encoders, send readings back, stop if the link drops. The walking logic runs on your laptop at first. Moving it onto the ESP32 later is a good step for when you understand it well.

---

# Part A: Simulation

## Step 0. Set up the repo and pick a licence

- **Build:** a `LICENSE` file.
- **Learn:** what an open-source licence allows and requires. How branches and pull requests work.
- **Read:** [choosealicense.com](https://choosealicense.com/) and its [licence list](https://choosealicense.com/licenses/).
- **Check:** GitHub shows your licence name on the repo page.
- **Questions:** What is the difference between MIT and Apache-2.0? Does the same licence fit the 3D models?

## Step 1. Know your parts

- **Build:** `docs/parts.md`, a table of every part with its real values and where each value came from (label, seller page, datasheet, or your own measurement).
- **Learn:** rated voltage, no-load speed, stall torque and stall current. The sim needs the motor speed and torque, so this comes first. The motor voltage (6 V or 12 V) is not confirmed yet, so find it first.
- **Read:** the seller pages from your orders, and the motor label.
- **Check:** every row has a value and a source. No row says "I think".
- **Questions:** What happens if a 6 V motor runs on a full 2S pack (8.4 V)? What is the gear ratio and how many encoder counts per output turn?

## Step 2. MuJoCo basics

- **Build:** install MuJoCo for Python. Write a tiny model by hand: one box on a hinge, driven by one motor actuator. Open it in the viewer and step it from a script.
- **Learn:** what MJCF is, bodies, joints, geoms, actuators, the difference between the model and the data, and the time step.
- **Read:** [MuJoCo Python bindings](https://mujoco.org/book/python.html), [MuJoCo XML reference](https://mujoco.org/book/XMLreference.html), and the [MuJoCo GitHub repo](https://github.com/google-deepmind/mujoco).
- **Check:** your script sets the motor command and prints the hinge angle going up over time.
- **Questions:** What is the difference between `MjModel` and `MjData`? What does the time step change? What is the difference between a motor and a velocity actuator?

## Step 3. Understand the Jansen leg on paper

- **Build:** a small Python script of your own that draws the foot path from the link lengths. No MuJoCo yet, just geometry.
- **Learn:** four-bar linkages, the crank, the "holy numbers", and what scaling all lengths does.
- **Read:** [Jansen's linkage on Wikipedia](https://Www.Wikipedia.org/wiki/Jansen%27s_linkage), the [JavaLab interactive model](https://javalab.org/en/theo_jansen_en/), and the [OpenSCAD strandbeest example](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Example/Strandbeest).
- **Check:** your plot shows a foot path with a flat bottom, like the ones in the reading.
- **Questions:** Which part of the foot path touches the ground? What happens to the path if you make one link 10% longer?

## Step 4. Model one leg in MuJoCo

- **Build:** one Jansen leg in MJCF under `robots/strandbeest/sim/`, fixed in the air, with the crank driven by a motor. Keep the link lengths in one place so the CAD can use the same numbers later.
- **Learn:** MuJoCo bodies form a tree, but a Jansen leg has closed loops. You close each loop with an equality `connect` constraint. Learn why, and what happens when the constraint is too soft.
- **Read:** the `equality` and `connect` parts of the [MuJoCo XML reference](https://mujoco.org/book/XMLreference.html).
- **Check:** the crank turns full circles with no jumps, and the foot path you record from the sim matches your plot from step 3.
- **Questions:** Why can a linkage loop not be written as a plain body tree? How do you see if a constraint is being broken?

## Step 5. Full walker in sim

- **Build:** one side with six legs: three mirrored pairs (one leg facing front, one facing back) on one crank, with the three crank throws 120 degrees apart. Then both sides on a body, standing on a floor, with one motor per side. That makes 12 legs in total.
- **Learn:** phase offset, why 120 degrees, why the legs come in mirrored pairs, contact and friction in MuJoCo, and how the load on the motor changes over one turn.
- **Read:** go back to the Wikipedia and JavaLab pages and look at multi-leg setups.
- **Check:** first try three legs per side all facing the same way and watch it rock or tip. Then use the mirrored pairs and check that, at every crank angle, each side has a foot on the ground both in front of and behind the crank. With both motors at the same speed it walks forward. With one side faster it turns. Plot motor torque over a few turns. At 1.5 times the holy numbers (in mm), the walker should come out about 19 cm tall and 32 cm long.
- **Questions:** Why does a single row of legs facing one way tip? Why does the torque go up and down during one turn? What happens if the floor friction is too low? Is the torque inside what your real motor can give (step 1)?

## Step 6. Robot interface, sim backend, first controller

- **Build:** the robot interface (crank speeds in, crank angles and speeds out), a sim backend in `backends/sim/`, and two controllers in `control/`: keyboard drive, and "walk straight" using crank angle feedback.
- **Learn:** why a controller should only see the interface, how a control loop runs at a fixed rate, and how to keep the two cranks in step.
- **Read:** your own notes from steps 2 to 5.
- **Check:** the walk straight controller keeps the walker within a small drift over 2 m in sim, better than plain equal speeds.
- **Questions:** What does the controller do if one crank falls behind? What would you have to change to run this controller on the real robot? (The answer should be: only the backend.)

---

# Part B: Real robot

## Step 7. Safe bench power

- **Build:** battery, fuse, switch, and buck converter set to 5 V. Nothing else connected yet.
- **Learn:** LiPo safety, fuse sizing, why all parts need a common ground.
- **Read:** a LiPo care guide such as [HobbyKing's battery safety guidelines](https://hobbyking.com/en_us/battery-safety-guidelines) or [Oscar Liang's LiPo guide](https://oscarliang.com/lipo-battery-guide).
- **Check:** measure the buck output with a multimeter. It reads about 5 V before the ESP32 is ever connected.
- **Questions:** What is the full and empty voltage of a 2S pack? Why put the fuse right next to the battery? What size fuse did you pick and why?

## Step 8. Spin one motor

- **Build:** ESP32 + TB6612FNG + one motor. Write the code yourself: forward, back, stop, three speeds.
- **Learn:** H-bridge, PWM, the STBY pin, and how the ESP32 makes PWM (LEDC).
- **Read:** [SparkFun TB6612FNG Hookup Guide](https://learn.sparkfun.com/tutorials/tb6612fng-hookup-guide/all), [ESP32 Arduino LEDC docs](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/ledc.html).
- **Check:** the motor runs both ways at three speeds. Measure the current when you hold the shaft for one second and compare it with the driver's limit.
- **Questions:** What do AIN1, AIN2 and PWMA each do? What is the driver's continuous current per channel, and is your motor's stall current above it?

## Step 9. Read the encoder

- **Build:** code that counts encoder pulses and prints speed in rpm.
- **Learn:** quadrature signals, interrupts, how gear ratio changes counts per turn.
- **Read:** [Digi-Key beginner's guide to the quadrature encoder](https://forum.digikey.com/t/beginners-guide-to-the-quadrature-encoder/40827).
- **Check:** turn the output shaft by hand exactly one turn. The count matches the number you worked out in step 1.
- **Questions:** How does the code know the direction? Why can a fast motor miss counts, and how would you fix it?

## Step 10. Firmware link and real backend

- **Build:** ESP32 firmware that takes crank speed commands over Wi-Fi and sends back encoder readings, and a real backend in `backends/real/` that gives the same interface as the sim backend.
- **Learn:** a simple message format, UDP or WebSocket, timeouts, and a safety stop when messages stop coming.
- **Read:** the [arduino-esp32 library docs](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/index.html).
- **Check:** your keyboard controller from step 6 spins both motors on the bench with no code change, only the backend swapped. Pull the Wi-Fi and the motors stop within half a second.
- **Questions:** What is the delay from command to motor, and how does it compare with your sim time step? What happens to the controller if a reading arrives late?

## Step 11. Print one leg

- **Build:** one leg printed in ASA from CAD that uses the same link lengths as the sim model, joined with M3 screws and nylock nuts.
- **Learn:** print tolerances for holes and joints, how layer direction affects strength, joint friction.
- **Read:** your printer and filament settings for ASA, and the OpenSCAD example from step 3.
- **Check:** turn the crank by hand a full turn with no binding. The foot path looks like the sim.
- **Questions:** What hole size did you use for M3 and why? Where did the leg bend or bind first, and does the sim show any stress there?

## Step 12. One side: three mirrored pairs on one crank

- **Build:** six printed legs (three mirrored pairs) on one crankshaft with throws 120 degrees apart, driven by one motor.
- **Learn:** how the motor shaft (4 mm D-flat) connects to the crank, and how real load compares with the sim.
- **Read:** your notes from step 5.
- **Check:** smooth by hand first, then by motor. Log the motor current over a few turns and compare its shape with the sim torque plot.
- **Questions:** Where does the real curve differ from the sim, and why?

## Step 13. Full robot, same controller

- **Build:** both sides on one frame, with room for the battery and more parts later. Run the walk straight controller from step 6 with the real backend.
- **Learn:** the sim to real gap: friction, backlash, motor limits, delay.
- **Read:** your notes from all earlier steps.
- **Check:** walks 1 m in a near straight line and turns in place both ways, using the same controller file as in sim.
- **Questions:** What did you change in the sim model to make it closer to the real robot? What would you measure next to close the gap more?

## Step 14. Phone control

- **Build:** a simple web page with forward, back, left, right and stop, sending commands through the same interface.
- **Learn:** serving a page, and why the robot should stop by default.
- **Read:** the arduino-esp32 docs above.
- **Check:** drives from your phone, and stops within one second if the phone leaves.
- **Questions:** What happens if two phones connect?

## Step 15. Later: talk to other robots

- **Build:** ESP-NOW messages between this robot and your other ESP32 robots.
- **Learn:** ESP-NOW, peer addresses, and how it differs from normal Wi-Fi.
- **Read:** [arduino-esp32 ESP-NOW docs](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/espnow.html).
- **Check:** one robot sends "walk", the other walks.
- **Questions:** What is the range and message size limit you found in testing?

---

After this, the weird stuff starts. Each new robot gets its own folder under `robots/` and its own roadmap.
