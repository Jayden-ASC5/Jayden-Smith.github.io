---
title: "Robust Control and Model Reduction of an ABB IRB 120"
category: Class Projects
period: "Multivariable Control Systems · Jan – May 2026"
image: assets/img/portfolio/abb-robot.png
image_width: 420px
summary: >
  Modeling, analysis and robust control design in simulation for a six-axis ABB IRB 120 arm, treated as a wire-arc additive manufacturing robot under process disturbances.
topics:
  - Robust Control
  - System Identification
  - Robot Dynamics
  - MATLAB
order: 2
---

*The ABB IRB 120 model in its nominal configuration*

Can a robot arm keep its end effector on path when the process pushes back and the model is imperfect? I framed a six-axis ABB IRB 120 as a wire-arc additive manufacturing robot, with arc forces and process effects acting on the tool as disturbances. The work was done in simulation.

## Modeling and analysis

- Wrote the rigid-body dynamics with the tool interaction forces included.
- Linearized them about points along a trajectory to get a 12-state state-space model with joint torques as inputs.
- Stabilized the arm with an inner PD loop and checked stability, including with uncertain model parameters.
- Studied controllability and observability, and used a balanced realization to see which states matter most.

## First design: one joint

I started with a single loop from joint 1 to the end effector's y position, using a lead compensator. In simulation it had a 36 ms rise time, a 0.18 s settling time and a 40 degree phase margin, at the cost of 38% overshoot.

<img src="{{ "/assets/img/portfolio/abb-step-response.png" | relative_url }}" alt="Step response of the single-joint design" style="display:block; margin:0 auto; max-width:min(100%, 480px)">

*Step response of the single-joint design*

## Multivariable robust control

- Identified a model of the six-input arm from simulated frequency-rich excitation, comparing several estimation methods.
- Turned the identification error into uncertainty weights.
- Shaped the performance requirements with frequency-dependent weights.
- Designed controllers with H-infinity synthesis and mu-synthesis.
