---
title: "Twirl-a-Whirl"
category: Class Projects
period: "Numerical Design Optimization · RPI"
image: assets/img/portfolio/twirl-a-whirl.png
summary: >
  Optimizing a Tilt-A-Whirl ride for fun, measured as how much a car's spin varies, using a Gaussian process surrogate.
topics:
  - Design Optimization
  - Surrogate Modeling
  - Nonlinear Dynamics
  - MATLAB
links:
  - label: "📄 Read the Report"
    url: "assets/img/portfolio/twirl-a-whirl.pdf"
order: 7
---

The task was to design a Tilt-A-Whirl that is as fun as possible, with fun measured as the standard deviation of a car's angular velocity. The design variables were the platform speed (3 to 8 rpm), the radial arm length of each car (0.1 to 1.5 m) and the incline angle (0 to 0.3 rad).

## Approach

- Simulated each car's motion from its rotational equation of motion.
- The objective is chaotic and noisy, so I fitted a Gaussian process surrogate to Latin hypercube samples of the design space.
- Optimized the surrogate with sequential quadratic programming, adding each optimum back into the samples and refitting.

## Results

Over three rounds, the best value rose from 5.82 to 7.12 rad/s. The final design uses the fastest platform speed (8 rpm), the shortest arm (0.1 m) and the steepest incline (0.3 rad).
