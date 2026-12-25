---
title: "Drawn-Path-Following Robot"
category: Class Projects
period: "Intro to Robot Programming · Jan – May 2025"
image: assets/img/portfolio/path-following-robot.png
summary: >
  A team project in ROS 2: draw a shape on screen and a RosMaster X3 mobile robot drives it.
topics:
  - ROS 2
  - Mobile Robotics
  - Trajectory Generation
  - Python
links:
  - label: "📊 View Presentation"
    url: "assets/img/portfolio/path-following-robot-presentation.pptx"
order: 3
---

Our team of seven asked whether a user could draw a custom path and have a mobile robot drive it on its own.

## How it works

- A PyQt drawing canvas takes a hand-drawn line or a preset shape and saves the pixel coordinates.
- A trajectory service fills the gaps between points and converts them into a usable trajectory.
- A control node requests that trajectory, computes a velocity command for each point and publishes it to /cmd_vel, stopping the robot at the end.
- A second node records battery voltage from /voltage to monitor battery health.

We also built a simulated version of the robot and checked its linear and angular velocity commands.

<video controls preload="metadata" playsinline style="max-width:100%">
  <source src="{{ "/assets/img/portfolio/path-following-robot-simulation.mp4" | relative_url }}">
</video>

*The simulated robot, with the control node reporting its goal and distance to it*

![ROS node network]({{ "/assets/img/portfolio/path-following-robot-nodes.png" | relative_url }})

*ROS node network*

## Results

Triangle, square, line, zig-zag and oval paths came out as drawn. The circle was only partly successful, coming out oval. The team scored the trials at 92% on average.

![The RosMaster X3 during testing]({{ "/assets/img/portfolio/path-following-robot-photo.png" | relative_url }})

*The RosMaster X3 during testing*

## Next steps

Tuning the speed gains and using measured velocity and acceleration to control the motors in real time.
