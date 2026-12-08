---
title: "Environment-Aware Control of Underwater Robots"
summary: "Developing predictive control strategies that incorporate knowledge of environmental disturbances to improve robotic stability and precision in dynamic marine environments."
tags: ["Predictive control", "Disturbance estimation", "Hydrodynamics"]
image: "images/publications/oceans2023.png"
weight: 1
publications: ["ijrr2024", "iros2023", "ral2021", "oceans2023", "oceans2020"]
build:
  render: never  # card only for now; delete these two lines to give it its own page again
---

Underwater vehicles working near the surface, for example inspecting offshore wind turbines or wave energy devices, can be significantly affected by wave-induced disturbances. Conventional controllers fail to be effective in these scenarios, as they are typically reactive in nature after the vehicle has already been disturbed.

This project combined a **deterministic sea wave predictor**, which forecasts wave disturbances at the vehicle location using measurements taken upstream. These are incorporated within a **nonlinear model predictive controller (NMPC)** to counteract disturbances before they arrive, substantially improving station keeping and trajectory tracking. The approach was developed and validated using wave tank experiments and simulation.
