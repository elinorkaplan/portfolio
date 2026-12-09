---
layout: project
title: Pedestrian Truss Bridge Design
description: 12-m Truss Design for Material Efficiency, FOS of 2.0
technologies:
  - Method of Joints
  - Material Analysis
featured: false   # change to true to always show this project on your home page
image: /assets/images/truss-header
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

## Objective
Propose a lightweight pedestrian truss bridge spanning a narrow gorge in Ithaca, New York, capable of safely supporting pedestrian loads while minimizing total structural weight. The design must use a rigid, symmetric configuration with straight members and pin joints, specify the material, cross-section, and dimensions of every member, while satisfying the following criteria.

## Requirements

| Bridge span | Truss height | Bridge width | Maximum vertical load |
|---|---|---|---|
| 12 m | 2.0–3.0 m | 2.0 m | 30 kN |

| Minimum factor of safety | Maximum vertical deflection | Support conditions | Configuration |
|---|---|---|---|
| 2.0 | 25 mm | Pin and roller | Planar, pin-jointed truss |

| Loading | Load path | Self-weight |
|---|---|---|
| Uniform pedestrian load, 30 kN total | Shared symmetrically by the two longitudinal trusses | Included in the final verification |

<p style="font-size:0.85rem; font-style:italic; color:#888; margin-top:0.4rem;">Deflection is checked with the unit-load (virtual work) method.</p>

## Contents
Executive summary and objectives, Initial sketches and truss geometry, Dimensioned drawing, Free-body diagrams, Member-force analysis, Material and cross-section selection, stress analysis, Vertical deflection, Total mass, Comparison of design iterations, Final drawing and recommendations

## Work
<img src="{{ '/assets/images/Statics-1.png' | relative_url }}" alt="Statics 1" style="max-width:100%;">
<img src="{{ '/assets/images/Statics-2.png' | relative_url }}" alt="Statics 2" style="max-width:100%;">
<img src="{{ '/assets/images/Statics-3.png' | relative_url }}" alt="Statics 3" style="max-width:100%;">
<img src="{{ '/assets/images/Statics-4.png' | relative_url }}" alt="Statics 4" style="max-width:100%;">
<img src="{{ '/assets/images/Statics-5.png' | relative_url }}" alt="Statics 5" style="max-width:100%;">

<div style="max-width:1617px; margin:0 auto;">

  <img src="{{ '/assets/images/Statics-1.png' | relative_url }}"
       alt="Possible truss designs with 12 m bottom chords"
       style="display:block; margin:0 auto 1.5rem; width:61.2%; height:auto;">

  <img src="{{ '/assets/images/Statics-2.png' | relative_url }}"
       alt="Finding reaction forces and member forces by method of joints"
       style="display:block; margin:0 auto 1.5rem; width:61.5%; height:auto;">

  <img src="{{ '/assets/images/Statics-3.png' | relative_url }}"
       alt="Material properties table and minimum area for yielding, steel and aluminum"
       style="display:block; margin:0 auto 1.5rem; width:67.4%; height:auto;">

  <img src="{{ '/assets/images/Statics-4.png' | relative_url }}"
       alt="Unit-load member forces by method of joints"
       style="display:block; margin:0 auto 1.5rem; width:64.3%; height:auto;">

  <img src="{{ '/assets/images/Statics-5.png' | relative_url }}"
       alt="Spreadsheet comparing stress, FOS, deflection and mass for each beam and material"
       style="display:block; margin:0 auto 1.5rem; width:100%; height:auto;">

</div>

