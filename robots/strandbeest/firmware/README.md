# firmware

ESP32 code for the real robot. The plan is to keep it small: set the two motor speeds, read the two encoders, send readings back, and stop the motors if the link drops.

The walking logic does not live here. It lives in `control/`, so the same code drives the sim and the real robot. Built in roadmap steps 8 to 10.
