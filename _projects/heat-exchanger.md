---
title: "Heat Exchanger"
category: Class Projects
period: "Numerical Design Optimization · RPI"
image: assets/img/portfolio/heat-exchanger.png
summary: >
  Shape optimization of a water-to-air heat exchanger, reaching 43,499 W/m of heat flux against a target of 28,000 W/m.
topics:
  - Design Optimization
  - Heat Transfer
  - Finite Volume Method
  - MATLAB
links:
  - label: "📄 Read the Report"
    url: "assets/img/portfolio/heat-exchanger.pdf"
order: 5
---

The task was to shape a steel-alloy heat exchanger that moves as much heat as possible from hot water to air, using repeating 5 cm sections between 1 and 5 cm tall.

## Approach

- Described the surface with a Fourier series, whose coefficients are the design variables.
- Solved the 2D steady heat equation with a finite-volume discretization, after a mesh convergence study.
- Maximized heat flux in MATLAB with fmincon, using complex-step gradients.

## Results

The Active-Set method stopped at a lopsided design giving 36,423 W/m. Switching to sequential quadratic programming (SQP) produced evenly sized fins and 43,499 W/m in 29 iterations. Both beat the 28,000 W/m goal, four times the flux of a 1 cm flat plate.

![Active-Set result, with uneven fins]({{ "/assets/img/portfolio/heat-exchanger-active-set.png" | relative_url }})

*Active-Set result, with uneven fins*

The model considers conduction only. Adding convection and transient behavior would be the next step.
