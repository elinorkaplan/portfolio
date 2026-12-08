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

Analysis of an automotive vapor-compression refrigeration cycle using R-1234yf as a replacement for R-134a. The program calculates operating pressures, refrigerant state properties, and cycle performance, then compares the results against the provided R-134a baseline.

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

## Property Data

R-1234yf properties are taken exclusively from the provided MAE 2210 property tables.

## Analysis

| Part | Description |
|---|---|
| A | Operating pressures and pressure ratio |
| B | Refrigerant state properties |
| C | Refrigeration cycle performance |
| D | Comparison with the R-134a baseline |

## Units

| Quantity | Unit |
|---|---|
| Pressure | bar |
| Temperature | °C |
| Enthalpy | kJ/kg |
| Entropy | kJ/(kg·K) |
| Specific volume | m³/kg |
| Mass flow rate | kg/s |
| Power / heat transfer | kW |

Sizing an automotive A/C cycle for R-1234yf and comparing it to the R-134a baseline.

<div style="display:flex; flex-wrap:wrap; gap:2.5rem;" markdown="1">
<div markdown="1">

| Given | |
|---|---|
| Refrigeration capacity | 6.50 kW |
| Evaporator temperature | 5 °C |
| Condenser temperature | 50 °C |
| Compressor isentropic efficiency | 0.75 |

</div>
<div markdown="1">

| Assumptions |
|---|
| Saturated vapor enters the compressor |
| Saturated liquid exits the condenser |
| Isenthalpic expansion (h4 = h3) |
| No pressure losses |
| Steady-state operation |

</div>
</div>

**Properties:** R-1234yf values come only from the MAE 2210 property tables.

**Parts:** A) operating pressures and pressure ratio, B) state properties, C) cycle performance, D) comparison with R-134a.

**Units:** bar, °C, kJ/kg, kJ/(kg·K), m³/kg, kg/s, kW
