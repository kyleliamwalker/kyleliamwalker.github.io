---
title: "Predictive Control of Underwater Vehicles in Waves"
summary: "Using forecasts of incoming waves to help underwater vehicles hold position and track trajectories in rough, shallow water."
image: "images/publications/oceans2023.png"
weight: 1
publications: ["ijrr2024", "iros2023", "ral2021", "oceans2023", "oceans2020"]
---

Underwater vehicles working near the surface, for example inspecting offshore wind turbines or wave energy devices, are pushed around by large wave-induced forces. Conventional controllers only react once the vehicle has already been disturbed.

This project combines a **deterministic sea wave predictor**, which forecasts the wave elevation at the vehicle from measurements taken upstream, with **nonlinear model predictive control (NMPC)**. The controller can then plan around disturbances before they arrive, substantially improving station keeping and trajectory tracking. The approach was developed and validated through wave tank experiments and simulation.
