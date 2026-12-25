---
title: "Quadrotor Biplane Autonomous Flight"
category: Research
period: "RPI · ISAaC Lab · Jan 2023 – May 2025"
image: assets/img/portfolio/quadrotor-biplane.jpg
video: assets/img/portfolio/quadrotor-biplane.mp4
video_loop: true
authors: "Kristoff McIntosh, Jayden Smith, Sandipan Mishra"
summary: >
  Simulation, control analysis and hardware testing for a quadrotor biplane that transitions between hover and forward flight. Published in IEEE/ASME Transactions on Mechatronics, 2024.
topics:
  - UAV Control
  - Aerodynamics
  - Trajectory Optimization
links:
  - label: "📄 Read the Paper"
    url: "https://ieeexplore.ieee.org/abstract/document/10557463"
order: 3
---

*The transition to forward flight, in slow motion*

A quadrotor biplane is a tailsitter: it takes off and hovers like a quadrotor, then pitches forward to fly on its wings. Aerodynamic forces change sharply through that transition. This work designs and analyzes controllers that account for them.

## The CRC-3 testbed

The CRC-3 is our flight platform: a simple, robust tailsitter for developing control methods across flight regimes and autonomous navigation. The testbed team was Lucas Abate, Dabynn Yi, Damsara Jayarathne and me, with Dr. Sandipan Mishra.

- **Hardware:** a Raspberry Pi and a PX4 flight controller, with IMU and GPS.
- **Control:** an outer position loop and an inner attitude loop, followed by control allocation to the four rotors.
- **Airframe:** the wing attachment uses just four unique parts, for easy fabrication, and is designed to protect the quadrotor in a crash.
- **Iteration:** with the 30-inch airframe we saw a loss of directional control shortly after transition, so we experimented with wingspan and geometry, including an 18-inch version.

![CAD model of the CRC-3 quadrotor biplane]({{ "/assets/img/portfolio/quadrotor-biplane-cad.png" | relative_url }})

*CAD model of the CRC-3*

## My contributions

- Investigated optimal trajectory generation and six-degree-of-freedom model-based control for transitioning UAVs, using unit quaternions for computational efficiency.
- Ran 100 obstacle-avoidance and trajectory-replanning simulations, contributing data to the journal article.
- Contributed to a study of feedback linearization and robustness under aerodynamic uncertainty.
- Fabricated the 3 lb CRC-3 testbed and validated its onboard model-based path planner and flight controller on the hardware.

## Result

In a simulated maneuver, the study reported a maximum tracking error of 0.17 m, compared with 3.23 m for a baseline controller. The work was published as *Aerodynamics-Aware Design and Analysis of Controllers for Tailsitter Vehicles* in IEEE/ASME Transactions on Mechatronics (2024).

## The full flight

<video controls preload="metadata" playsinline style="max-width:100%">
  <source src="{{ "/assets/img/portfolio/quadrotor-biplane-outdoor.mp4" | relative_url }}">
</video>

*The full flight at normal speed*
