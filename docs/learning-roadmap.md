# Learning roadmap: strandbeest

Work through the steps in order. Each step has:

- **Build:** what you make in this step
- **Learn:** the idea behind it
- **Read:** where to start reading
- **Check:** a small test that proves it works
- **Questions:** you should be able to answer these without notes before moving on

Write down what you did and what went wrong in `docs/notes/` as you go. Those notes are part of the project.

---

## Step 0. Set up the repo and pick a licence

- **Build:** a `LICENSE` file and a short plan for the folder layout (for example `hardware/`, `firmware/`, `docs/`).
- **Learn:** what an open-source licence allows and requires. How branches and pull requests work.
- **Read:** [choosealicense.com](https://choosealicense.com/) and its [licence list](https://choosealicense.com/licenses/).
- **Check:** GitHub shows your licence name on the repo page.
- **Questions:** What is the difference between MIT and Apache-2.0? What about the 3D models, does the same licence fit them?

## Step 1. Know your parts

- **Build:** `docs/parts.md`, a table of every part with its real values and where each value came from (label, seller page, datasheet, or your own measurement).
- **Learn:** rated voltage, no-load speed, stall current, and why they matter. The motor voltage (6 V or 12 V) is not confirmed yet, so find it first.
- **Read:** the seller pages from your orders, and the motor label.
- **Check:** every row has a value and a source. No row says "I think".
- **Questions:** What happens if a 6 V motor runs on a full 2S pack (8.4 V)? What is the gear ratio and how many encoder counts per output turn?

## Step 2. Safe bench power

- **Build:** battery, fuse, switch, and buck converter set to 5 V. Nothing else connected yet.
- **Learn:** LiPo safety, fuse sizing, why all parts need a common ground.
- **Read:** a LiPo care guide such as [HobbyKing's battery safety guidelines](https://hobbyking.com/en_us/battery-safety-guidelines) or [Oscar Liang's LiPo guide](https://oscarliang.com/lipo-battery-guide).
- **Check:** measure the buck output with a multimeter. It reads about 5 V before the ESP32 is ever connected.
- **Questions:** What is the full and empty voltage of a 2S pack? Why put the fuse right next to the battery? What size fuse did you pick and why?

## Step 3. Spin one motor

- **Build:** ESP32 + TB6612FNG + one motor. Write the code yourself: forward, back, stop, three speeds.
- **Learn:** H-bridge, PWM, the STBY pin, and how the ESP32 makes PWM (LEDC).
- **Read:** [SparkFun TB6612FNG Hookup Guide](https://learn.sparkfun.com/tutorials/tb6612fng-hookup-guide/all), [ESP32 Arduino LEDC docs](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/ledc.html).
- **Check:** the motor runs both ways at three speeds. Measure the current when you hold the shaft for one second and compare it with the driver's limit.
- **Questions:** What do AIN1, AIN2 and PWMA each do? What is the driver's continuous current per channel, and is your motor's stall current above it?

## Step 4. Read the encoder

- **Build:** code that counts encoder pulses and prints speed in rpm.
- **Learn:** quadrature signals, interrupts, how gear ratio changes counts per turn.
- **Read:** [Digi-Key beginner's guide to the quadrature encoder](https://forum.digikey.com/t/beginners-guide-to-the-quadrature-encoder/40827).
- **Check:** turn the output shaft by hand exactly one turn. The count matches the number you worked out in step 1.
- **Questions:** How does the code know the direction? Why can a fast motor miss counts, and how would you fix it?

## Step 5. Understand the Jansen leg on paper

- **Build:** a small script or sketch of your own that draws the foot path from the link lengths.
- **Learn:** four-bar linkages, the crank, the "holy numbers", and what scaling all lengths does.
- **Read:** [Jansen's linkage on Wikipedia](https://Www.Wikipedia.org/wiki/Jansen%27s_linkage), the [JavaLab interactive model](https://javalab.org/en/theo_jansen_en/), and the [OpenSCAD strandbeest example](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Example/Strandbeest).
- **Check:** your plot shows a foot path with a flat bottom, like the ones in the reading.
- **Questions:** Which part of the foot path touches the ground? What happens to the path if you make one link 10% longer?

## Step 6. Design and print one leg

- **Build:** a parametric CAD model of one leg (lengths as variables), printed in ASA, joined with M3 screws and nylock nuts.
- **Learn:** print tolerances for holes and joints, how layer direction affects strength, joint friction.
- **Read:** your printer and filament settings for ASA, and the OpenSCAD example above.
- **Check:** turn the crank by hand a full turn with no binding. The foot path looks like your plot from step 5.
- **Questions:** What hole size did you use for M3 and why? Where did the leg bend or bind first?

## Step 7. One side: three legs on one crank

- **Build:** three legs on one crankshaft at 120 degrees apart, driven by one motor.
- **Learn:** phase offset, why 120 degrees, how load on the motor changes over one turn.
- **Read:** go back to the Wikipedia and JavaLab pages and look at multi-leg setups.
- **Check:** smooth by hand first, then by motor. Log the motor current over a few turns.
- **Questions:** Why does the current go up and down during one turn? How does the motor shaft (4 mm D-flat) connect to the crank?

## Step 8. Full body with differential steering

- **Build:** both sides on one frame, with room for the battery and more parts later.
- **Learn:** differential (skid) steering, frame stiffness, weight and balance.
- **Read:** your notes from steps 3 to 7.
- **Check:** walks 1 m in a near straight line, and turns in place both ways.
- **Questions:** Why does it drift? How would you use the encoders to walk straighter?

## Step 9. Phone control

- **Build:** the ESP32 makes its own Wi-Fi and serves a simple web page with forward, back, left, right and stop.
- **Learn:** ESP32 access point mode, HTTP, and a safety stop when the phone disconnects.
- **Read:** the [arduino-esp32 library docs](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/index.html).
- **Check:** drives from your phone, and stops within one second if the phone leaves.
- **Questions:** What happens if two phones connect? Why should the robot stop by default and not keep moving?

## Step 10. Later: talk to other robots

- **Build:** ESP-NOW messages between this robot and your other ESP32 robots.
- **Learn:** ESP-NOW, peer addresses, and how it differs from normal Wi-Fi.
- **Read:** [arduino-esp32 ESP-NOW docs](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/espnow.html).
- **Check:** one robot sends "walk", the other walks.
- **Questions:** What is the range and message size limit you found in testing?

---

After step 10, the weird stuff starts. Each new build gets its own folder and its own roadmap.
