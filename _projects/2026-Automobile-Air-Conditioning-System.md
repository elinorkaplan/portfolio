---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies:
  - "MAE 2210: Thermodynamics"
  - Machining
featured: false   # change to true to always show this project on your home page
image: /assets/images/thermo-header.png
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

Description
-----------
Tasked to analyze an automotive vapor-compression refrigeration cycle using
R-1234yf as a replacement refrigerant for R-134a. Here I calculate
operating pressures, refrigerant state properties, cycle performance,
and compares the results against the provided R-134a baseline.

## Given

| Parameter | Value |
|---|---|
| Refrigeration capacity | 6.50 kW |
| Evaporator temperature | 5 °C |
| Condenser temperature | 50 °C |
| Compressor isentropic efficiency | 0.75 |

## Assumptions

- Saturated vapor enters the compressor.
- Saturated liquid exits the condenser.
- Expansion through the valve is isenthalpic (h₄ = h₃).
- Pressure losses are negligible.
- Steady-state operation.

R-1234yf properties are taken exclusively from the provided MAE 2210 property tables.

| Part A | Part B | Part C | Part D |
|---|---|---|---|
| Operating pressures and pressure ratio | State properties | Cycle performance | Comparison with R-134a |

**Units:** bar, °C, kJ/kg, kJ/(kg·K), m³/kg, kg/s, kW
