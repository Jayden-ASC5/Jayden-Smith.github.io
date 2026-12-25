---
title: "Wing Spar"
category: Class Projects
period: "Numerical Design Optimization · RPI"
image: assets/img/portfolio/wing-spar.png
summary: >
  Minimum-mass design of a carbon-fiber wing spar for a 500 kg UAV, coming in at 4.92 kg against a target of 7.96 kg.
topics:
  - Design Optimization
  - Structural Analysis
  - Finite Element Method
  - MATLAB
links:
  - label: "📄 Read the Report"
    url: "assets/img/portfolio/wing-spar.pdf"
order: 6
---

The task was to design the lightest spar that lets a 500 kg UAV withstand 2.5 times its weight. The spar is a carbon-fiber tube whose inner and outer radii can vary along its length.

## Approach

- Modeled the spar as a cantilever with Euler-Bernoulli beam theory, solved by finite elements with Hermite cubic shape functions.
- Treated the radii at each node as design variables, with limits on radius, wall thickness and stress.
- Minimized mass with sequential quadratic programming and complex-step gradients in MATLAB.

## Results

The optimizer reached 4.92 kg in 9 iterations, meeting every constraint. The target was 7.96 kg, 60% of the mass of the nominal design.

![Stress along the optimized spar]({{ "/assets/img/portfolio/wing-spar-stress.png" | relative_url }})

*Stress along the optimized spar*

The beam model treats the material as isotropic and ignores shear and nonlinear effects. Carbon fiber is not isotropic, so these results should not be used for a real aircraft without a better model.
