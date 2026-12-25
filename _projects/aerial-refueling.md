---
title: "Autonomous Aerial Refueling"
category: Research
period: "RPI · ISAaC Lab · May – Aug 2025"
image: assets/img/portfolio/aerial-refueling-animation.png
video: assets/img/portfolio/aerial-refueling.mp4
video_loop: true
summary: >
  Shrinking-horizon model predictive control for autonomous docking with a moving refueling drogue, using an autoregressive model to predict its motion.
topics:
  - Model Predictive Control
  - System Identification
  - UAV Control
order: 2
---

*Simulated docking of a helicopter's refueling probe with the drogue*

In probe-and-drogue refueling, the receiving aircraft has to dock with a drogue that keeps moving. We studied whether predicting that motion lets a controller plan the approach. I worked on this with Damsara Jayarathne, advised by Dr. Sandipan Mishra.

## Approach

- Developed an autoregressive (AR) model of the drogue's position.
- Investigated shrinking-horizon model predictive control (MPC) that uses the model's motion predictions.
- Evaluated autonomous docking and trajectory tracking in simulation.

![AR model prediction of drogue position]({{ "/assets/img/portfolio/aerial-refueling.png" | relative_url }})

*AR model predicting the drogue position 0.5 seconds ahead*
