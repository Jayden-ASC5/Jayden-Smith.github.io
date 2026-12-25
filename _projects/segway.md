---
title: "Segway"
category: Class Projects
period: "Mechatronics · Fall 2024"
image: assets/img/portfolio/segway.jpg
video: assets/img/portfolio/segway.mp4
video_loop: true
summary: >
  A two-wheeled LEGO and Arduino robot that balances itself, using a controller designed from a model of a wheeled inverted pendulum.
topics:
  - LQR and LQI Control
  - Modeling and Simulation
  - Arduino
  - Simulink
order: 8
---

*The robot balancing on its own*

A Segway is an inverted pendulum on wheels: left alone it falls, so the motors have to keep driving the wheels back under it. I built the controller for a small one, made from LEGO motors and wheels with an Arduino on top.

## Modeling

- Wrote the nonlinear equations of motion of a wheeled inverted pendulum, including the electrical behavior of the motor.
- Used position, speed, tilt angle and tilt rate as the states, and linearized the model about the upright position.

## Control design

I designed an optimal state-feedback controller (LQR) and tested it on both the linear and nonlinear models. In the nonlinear simulation it recovered from a 2 degree tilt in about a second, with a slight overshoot.

<img src="{{ "/assets/img/portfolio/segway-recovery.png" | relative_url }}" alt="Simulated tilt angle returning to zero" style="display:block; margin:0 auto; max-width:min(100%, 480px)">

*Simulated recovery from a 2 degree tilt*

For the hardware, I added an integral of position to the controller (LQI), which pushes the robot back toward where it started.

## Hardware

- An MPU6050 gyroscope measures the tilt rate, which is integrated to get the tilt angle.
- A motor encoder measures how far the wheels have turned.
- The controller is built in Simulink and runs on the Arduino, which turns its voltage command into a PWM signal for the motors.

<img src="{{ "/assets/img/portfolio/segway.jpg" | relative_url }}" alt="The LEGO and Arduino Segway on a desk" style="display:block; margin:0 auto; max-width:min(100%, 400px)">

*The finished robot*
