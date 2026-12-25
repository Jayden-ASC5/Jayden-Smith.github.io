---
title: "Mag-Lev"
category: Class Projects
period: "Mechatronics · Fall 2024"
image: assets/img/portfolio/mag-lev.jpg
video: assets/img/portfolio/mag-lev.mp4
video_loop: true
summary: >
  An electromagnet holds a small magnet in mid-air, using a Hall effect sensor and a feedback controller running on an Arduino.
topics:
  - Feedback Control
  - Modeling and Linearization
  - Arduino
  - Simulink
order: 9
---

*The magnet levitating under the coil*

The goal is to hold a small magnet in mid-air below an electromagnet. It is unstable on its own: a little too close and the magnet jumps to the coil, a little too far and it falls. A controller has to adjust the coil voltage continuously.

## Modeling

- Wrote a nonlinear model with three states: magnet position, velocity and coil current. The pull grows with the square of the current and falls with the square of the distance.
- Linearized it about an operating point where the magnet hovers.

<img src="{{ "/assets/img/portfolio/mag-lev-force.png" | relative_url }}" alt="Measured pull on the magnet against coil voltage at three gaps" style="display:block; margin:0 auto; max-width:min(100%, 550px)">

*Scale measurements of the pull on the magnet at three distances*

## Control design

I designed a lead compensator from the linear model and tested it in Simulink on the nonlinear model, with the voltage limited to what the hardware could supply. I also tried an LQR state-feedback design.

## Hardware

- A Hall effect sensor measures the magnet's field, and a curve fit turns the reading into a distance.
- The compensator runs on an Arduino, which drives the coil with a PWM signal within 3.25 V.
- On the real system I raised the gain to about three times the simulated design.

<img src="{{ "/assets/img/portfolio/mag-lev.jpg" | relative_url }}" alt="Coil, frame and levitating magnet" style="display:block; margin:0 auto; max-width:min(100%, 400px)">

*The coil, its frame and the levitating magnet*
