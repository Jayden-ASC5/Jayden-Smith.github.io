---
title: "Adaptive Closed-Loop Control of Wire-Arc Additive Manufacturing"
category: Research
period: "RPI · Center for Smart Convergent Manufacturing Systems · Jul 2025 – Present"
image: assets/img/portfolio/waam.jpg
image_width: 400px
summary: >
  Sensing, thermal modeling and multi-robot path planning toward real-time control of melt pool temperature and bead geometry in robotic wire-arc additive manufacturing.
topics:
  - Closed-Loop Control
  - Thermal Modeling
  - Sensor Fusion
  - Multi-Robot Path Planning
order: 1
---

Wire-arc additive manufacturing (WAAM) builds large metal parts by depositing welded layers with a robot. As a part grows, heat accumulates, which changes how each new layer forms and cools, and in turn the geometry and material properties of the result.

## The goal

We want to generate toolpath and deposition commands in real time that keep melt pool temperature and bead geometry within target bounds throughout a build. The research question is whether a hybrid physics-informed and data-driven model, identified from process data, can drive those corrections. It has to be light enough to run inside the control loop.

This is a team effort with Jack Marcotte, Nathaniel McQuiston, Sanjaya Senarathna and Eric Lu, advised by Dr. Sandipan Mishra and Dr. John Wen.

## Sensing and estimation

- The cell combines an XIRIS weld camera, a FLIR infrared camera, a 2D laser scanner, a pyrometer and weld current measurements, with the sensors calibrated to the robots.
- A data-driven model estimates the melt pool from camera images, and scans of the previous layer are used to extract layer height and bead width.
- I built a Python pipeline that maps sensor readings onto the printed wall, so bead height, bead width and peak temperature can be compared at the same location from layer to layer.
- I quantified cooling times between 750 and 650 °C and how they vary within and across layers, which shows heat accumulating as the build gets taller.

## Control architecture

The controller we are developing works at three levels:

- **Feedforward:** chooses deposition parameters from the target temperature, geometry and cooling rate.
- **Feedback:** corrects them during deposition using estimates from the sensors.
- **Layer-by-layer:** updates the plan between layers from what was actually built.

The inputs are weld current, wire feed rate, torch speed and torch height. A longer-term aim is to link each point's temperature history to properties such as strength and ductility through microstructure analysis.

## Continuous printing of a large part

My path planning work asks whether the testbed can print an engine casing continuously while its geometry changes. I also collaborate with GE Aerospace Research and the Air Force Research Laboratory on multi-robot path planning for continuous welding of large-scale parts.

- I started with a single-bead baseline, reducing each layer to one circular path.
- Each robot pose is seeded from the one before it, searching camera angles when the nominal view is out of reach.
- The robots are checked for collisions with the part, positioner, build plate and cell.
- Spiral printing keeps the arc on, with planned pauses only where the build angle changes.

<video controls preload="metadata" playsinline style="max-width:100%">
  <source src="{{ "/assets/img/portfolio/waam-casing-print.mp4" | relative_url }}">
</video>

*Printing the single-wall baseline, December 11–12, 2026, as a time-lapse*

I then extended the plan to include the multi-bead boss that rings part of the casing.

<video controls preload="metadata" playsinline style="max-width:100%">
  <source src="{{ "/assets/img/portfolio/waam-casing-sim.mp4" | relative_url }}">
</video>

*Isaac Sim rendering of the planned build with the boss: 817 slices and about 118 hours of process time*

## Visualizing the cell

I built a WebXR app to view weld paths, which headsets, phones and laptops can all join at once.

## Presentations

- Poster, *Adaptive Closed-Loop Control of Wire Arc Additive Manufacturing*, Inaugural African Control Systems Symposium (AFCONS), Senegal, July 2026.
- Research progress on cooling-rate analysis and infrared thermography, America Makes TRX, April 2026.
