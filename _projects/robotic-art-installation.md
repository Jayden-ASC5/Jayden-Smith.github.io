---
title: "Robotic Art Installation — Team Lead"
category: Clubs & Leadership
period: "RPI · Jan 2023 – Present"
image: assets/img/portfolio/art-robot.jpg
video: assets/img/portfolio/art-sim-logo.mp4
video_loop: true
summary: >
  A drawing robot with four arms that work at once around a spinning canvas. I lead the RPI Robotics Club team building it, which competed in MassRobotics' Form and Function competition in 2025.
topics:
  - Robot Design
  - Model Predictive Control
  - Mechatronics
  - ROS 2
  - Team Leadership
links:
  - label: "📊 View Presentation"
    url: "assets/img/portfolio/robotic-art-installation-presentation.pptx"
order: 1
---

*Simulation of the four arms drawing the club logo on the spinning canvas, at 6x speed*

The goal is an automatic drawing robot in which four arms draw at the same time on one spinning canvas. With three degrees of freedom per arm, plus the canvas, the system has 13 in all. I am drawn to work where robotics and art meet, such as *Can't Help Myself* by Sun Yuan and Peng Yu.

<img src="{{ "/assets/img/portfolio/art-robot.jpg" | relative_url }}" alt="The four-arm drawing robot with a drawing on its canvas" style="display:block; margin:0 auto; max-width:min(100%, 700px)">

*The robot at the competition, with a test drawing on the canvas*

## My role

- Leading the project and coordinating the mechanical, electrical, controls and fabrication work.
- Designing and manufacturing the arms.
- Developing a model predictive controller to coordinate all four end effectors.

## Mechanical

The frame and arms are designed in Autodesk Inventor, then machined and 3D printed.

<img src="{{ "/assets/img/portfolio/art-cad.jpg" | relative_url }}" alt="CAD model of the four-arm drawing robot" style="display:block; margin:0 auto; max-width:min(100%, 700px)">

*CAD model of the robot*

<img src="{{ "/assets/img/portfolio/art-assembly.jpg" | relative_url }}" alt="Arms and motor drivers mounted on the base plate" style="display:block; margin:0 auto; max-width:min(100%, 600px)">

*Arm carriages and motor drivers on the base plate during assembly*

<video controls preload="metadata" playsinline style="display:block; margin:0 auto; max-width:100%">
  <source src="{{ "/assets/img/portfolio/art-arm-test.mp4" | relative_url }}">
</video>

*Testing one of the arms*

<img src="{{ "/assets/img/portfolio/art-printed-parts.jpg" | relative_url }}" alt="3D printed end effector parts with a pen fitted" style="display:block; margin:0 auto; max-width:min(100%, 600px)">

*3D printed end effector parts*

We are prototyping a pen lift that uses an electromagnet to move the pen on a linear bearing.

<div style="display:flex; flex-wrap:wrap; gap:8px; justify-content:center; align-items:center">
  <img src="{{ "/assets/img/portfolio/art-end-effector.jpg" | relative_url }}" alt="Printed end effector parts" style="width:min(48%, 320px); height:auto">
  <img src="{{ "/assets/img/portfolio/art-electromagnet.jpg" | relative_url }}" alt="Sketch of the electromagnet pen lift" style="width:min(48%, 320px); height:auto">
</div>

*End effector parts, and the electromagnet concept*

<video controls preload="metadata" playsinline style="display:block; margin:0 auto; max-width:100%; max-height:70vh">
  <source src="{{ "/assets/img/portfolio/art-electromagnet-test.mp4" | relative_url }}">
</video>

*Bench test of the electromagnet pen capsule*

## Electrical

A Raspberry Pi 5 drives four stepper motor drivers, four servos and five networked motors, with limit switches on the arms. A 24 V supply feeds them through a fused distribution module.

<img src="{{ "/assets/img/portfolio/art-electronics.jpg" | relative_url }}" alt="Electronics mounted under the robot" style="display:block; margin:0 auto; max-width:min(100%, 450px)">

*The electronics bay during assembly*

<img src="{{ "/assets/img/portfolio/art-wiring.png" | relative_url }}" alt="Wiring diagram" style="display:block; margin:0 auto; max-width:min(100%, 700px)">

*Power and signal wiring*

## Software

A picture is reduced to its outlines, turned into a set of points and shared among the four arms as the canvas turns. We use ROS 2 and OpenCV.

<video controls preload="metadata" playsinline style="display:block; margin:0 auto; max-width:100%">
  <source src="{{ "/assets/img/portfolio/art-path-planner.mp4" | relative_url }}">
</video>

*Replay from the path planner: arm positions on the left, the drawing building up on the right*

## Competition

<img src="{{ "/assets/img/portfolio/art-team.jpg" | relative_url }}" alt="The team with the robot at MassRobotics" style="display:block; margin:0 auto; max-width:min(100%, 650px)">

*At MassRobotics' Form and Function competition, 2025*

## Team

- **Electrical:** Colin DeChambeau and Jerry Norton
- **Mechanical:** Alex Wallach and Ben Eyre
- **Programming:** Santai Tian and Titan Spellos
- **Earlier leads:** Thomas Byrne, Molly Vitkevich, Amar Maksumic and Ryan Grant
