---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies:
  - "MAE 2210: Thermodynamics"
  - State Analysis
featured: false   # change to true to always show this project on your home page
image: /assets/images/thermo-header.png
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

Description
-----------
Tasked to analyze an automotive vapor-compression refrigeration cycle using
R-1234yf as a replacement refrigerant for R-134a. Here I calculate
operating pressures, refrigerant state properties, cycle performance,
and compare the results against the provided R-134a baseline.


Givens and Assumptions
-----------

| Refrigeration capacity | Evaporator temperature | Condenser temperature | Compressor isentropic efficiency |
|---|---|---|---|
| 6.50 kW | 5 °C | 50 °C | 0.75 |

| Compressor inlet | Condenser outlet | Expansion valve | Pressure | Operation |
|---|---|---|---|---|
| Saturated vapor | Saturated liquid | Isenthalpic (h₄ = h₃) | No losses | Steady state |

| Part A | Part B | Part C | Part D |
|---|---|---|---|
| Operating pressures and pressure ratio | State properties | Cycle performance | Comparison with R-134a |

**Properties:** R-1234yf values come only from the MAE 2210 property tables.

**Units:** bar, °C, kJ/kg, kJ/(kg·K), m³/kg, kg/s, kW

## A. Operating pressures

Saturation pressures at 5 °C and 50 °C set the evaporator and condenser pressures.


<img src="{{ '/assets/images/1-determining-pressures.png' | relative_url }}" alt="Handwritten calculation of operating pressures and pressure ratio" style="max-width:100%;">

<p style="font-size:0.85rem; font-style:italic; color:#888; margin-top:0.4rem;">Evaporator 3.73 bar · condenser 13.02 bar · pressure ratio 13.02 / 3.73 = 3.49.</p>

## B. State properties

Compression is first treated as ideal (state 2s), then corrected for the 0.75 efficiency to get the real outlet (state 2).

<img src="{{ '/assets/images/4-analysing-conversion.png' | relative_url }}" alt="Handwritten calculation of the four thermodynamic states" style="max-width:100%;">

<img src="{{ '/assets/images/5-refrigerant-state-properties.png' | relative_url }}" alt="Table of R-1234yf state properties for states 1 through 4" style="max-width:75%; margin-top:1rem;">

## C. Cycle performance

<img src="{{ '/assets/images/3-system-performance.png' | relative_url }}" alt="Handwritten calculation of cycle performance" style="max-width:100%;">

<p style="font-size:0.85rem; font-style:italic; color:#888; margin-top:0.4rem;">Refrigeration effect 96.67 kJ/kg · mass flow 0.06724 kg/s · compressor power 1.98 kW · COP 3.29 · condenser heat rejection 8.48 kW · inlet volumetric flow 11.68 m³/h.</p>

## D. Comparison with R-134a

<img src="{{ '/assets/images/2-determining-thermodynamic-states.png' | relative_url }}" alt="Handwritten percent-change calculations for the conversion" style="max-width:100%;">

<img src="{{ '/assets/images/6-comparison-table.png' | relative_url }}" alt="Comparison table of R-1234yf versus R-134a" style="max-width:75%; margin-top:1rem;">

## Analysis

- Pressures stay close to R-134a, so the same operating range works.
- Mass flow (+33.65%) and inlet volume flow (+14.58%) both go up, so the compressor needs about 15% more displacement.
- Compressor power rises 10.52% and COP drops 9.49%, so R-1234yf is less efficient in this system.

