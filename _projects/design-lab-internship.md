---
title: "Robotics Intern — The Design Lab @ RPI"
category: Internships
period: "May – Aug 2025"
image: assets/img/portfolio/designlab.jpg
image_width: 400px
video: assets/img/portfolio/fanuc-end-effector.mp4
video_loop: true
summary: >
  Restored a FANUC industrial robot, built a suction-cup end effector that lifts up to 615 g, and wrote guides so capstone teams can use the arm.
topics:
  - Robotic Manipulation
  - End-Effector Design
  - Industrial Automation
links:
  - label: "🔗 Design Lab Website"
    url: "https://designlab.rpi.edu/"
order: 1
---

*Pick-and-place with the suction-cup end effector*

Over the summer of 2025 I brought a six-axis FANUC LR Mate 200iD/4S back into service and set it up for student use, advised by Dr. Kannathal Natarajan.

## Restoring the robot

The arm would not start up properly because the batteries that hold its joint positions while powered off had died.

- Replaced the four C batteries.
- Cleared the errors that blocked movement by jogging each joint a few degrees.
- Mastered the zero position to redefine the robot's starting point, then recalibrated it.

<div style="display:flex; flex-wrap:wrap; gap:8px; justify-content:center; align-items:flex-start">
  <img src="{{ "/assets/img/portfolio/designlab-batteries.jpg" | relative_url }}" alt="Battery compartment in the robot base" style="width:min(48%, 300px); height:auto">
  <img src="{{ "/assets/img/portfolio/designlab-witness-mark.jpg" | relative_url }}" alt="Witness mark on a joint" style="width:min(48%, 300px); height:auto">
</div>

*Replacing the encoder batteries, and a joint witness mark used for mastering*

## Suction-cup end effector

- Researched and documented how to define the tool center point before programming.
- Designed and 3D printed a test spike and a suction-cup attachment.
- Added a two-way channel to switch between vacuum and positive pressure.
- Tested how much the cup could lift: at least 400 g at first, and later up to 615 g.

<img src="{{ "/assets/img/portfolio/designlab.jpg" | relative_url }}" alt="3D printed test spike mounted on the robot" style="display:block; margin:0 auto; max-width:min(100%, 400px)">

*The printed test spike on the arm*

<div style="display:flex; flex-wrap:wrap; gap:8px; justify-content:center; align-items:flex-start">
  <img src="{{ "/assets/img/portfolio/designlab-print.jpg" | relative_url }}" alt="Slicer view of the printed spike and adapter" style="width:min(48%, 300px); height:auto">
  <img src="{{ "/assets/img/portfolio/designlab-suction.jpg" | relative_url }}" alt="Suction cup mounted on the arm" style="width:min(48%, 300px); height:auto">
</div>

*Preparing the parts for printing, and the mounted suction cup*

## Trajectories and control

- Taught points by placing the robot in each configuration and recording the joint angles.
- Ran test trajectories to check the motion, and integrated end effector control into them.
- Added logic-based scripts for specific applications, and a way to send the arm to entered coordinates.

<video controls preload="metadata" playsinline style="display:block; margin:0 auto; max-width:100%; max-height:70vh">
  <source src="{{ "/assets/img/portfolio/designlab-trajectory.mp4" | relative_url }}">
</video>

*Testing a taught trajectory*

## Documentation and simulation

I wrote guides covering setup and battery replacement, mastering and calibration, manual and automated control, and programming, so capstone teams can use the robot in their own automation projects.

I also edited a CAD model of the arm, built a workspace for it in Octopuz, and started looking into running custom scripts from Octopuz on the robot.
