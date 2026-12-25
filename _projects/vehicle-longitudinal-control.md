---
title: "Longitudinal Control of an Autonomous Ground Vehicle"
category: Class Projects
period: "High Performance Autonomous Cars · Jan – May 2026"
image: assets/img/portfolio/vehicle-speed-tracking.png
summary: >
  Feedforward and feedback speed control for a simulated vehicle in BeamNG, holding the average speed within 0.05 m/s of the command once settled.
topics:
  - Vehicle Control
  - System Identification
  - ROS 2
  - BeamNG
order: 1
---

*Commanded and actual speed for the two controllers*

The goal was to make a vehicle follow a commanded speed. The work used Python and ROS 2, with BeamNG as the vehicle simulator.

## Understanding the vehicle

Before designing a controller, I commanded wheel torques on high-friction and low-friction surfaces and compared what the car actually did.

- The torque realized at the rear wheels was smaller than the command and arrived with a delay.
- With more friction, the wheels reached higher speeds and followed the torque input better.
- With less friction, slip ratios were much larger.

## Speed controller

The controller adds two parts: a feedforward term from the identified response models, which predicts the input needed for a given speed, and a feedback term that corrects the remaining error. I compared proportional (P) with proportional-integral (PI) feedback.

## Results

Both controllers followed the steps to 5 and 10 m/s and the ramp back down, with the average speed within 0.05 m/s of the command once settled. A small ripple of about 0.15 m/s remained at 5 m/s.

The PI controller overshot the first step, reaching 5.9 m/s on a 5 m/s command. In this test it gave no clear gain in steady-state accuracy over P.

On the final ramp to a stop, neither version could keep up at low speed. No braking was applied, so the car could only slow as fast as it coasts. Adding brake control would be the next step.
