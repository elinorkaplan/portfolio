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

<div style="max-width:1617px; margin:0 auto;">

  <section style="margin-bottom:3rem;">
    <h3>1. Possible Truss Designs</h3>
    <p>Three candidate trusses were sketched, each spanning 12 m along the bottom chord. The starred design has a 9 m top chord and 3 m members.</p>
    <p><strong>Design explanation:</strong> The starred design is built from equilateral triangles, so every member is 3 m long and every angle is 60°. That gives 15 identical-length members, which makes the geometry and the joint equations simple and lets one cross section be reused throughout. The other two designs need members of several different lengths and angles.</p>
    <img src="{{ '/assets/images/Statics-1.png' | relative_url }}"
         alt="Possible truss designs with 12 m bottom chords"
         style="display:block; margin:0 auto; width:61.2%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>2. Finding Member Forces</h3>
    <p>The 30 kN total load is split between two trusses, giving 15 kN per truss. The method of joints is then used to solve every member force.</p>
    <p><strong>Design explanation:</strong> Each truss carries 15 kN, which is a distributed load of 1.25 kN/m over 12 m. This gives 7.5 kN reactions at A and B. The distributed load is lumped onto the bottom joints as 1.875 kN at the ends and 3.75 kN at the interior joints. Because the truss is symmetric, only the left half is solved and the rest follows by symmetry. The maximum tension is 7.578 kN in CE and EG, and the maximum compression is 8.660 kN in DF. These two members set the size of the cross section.</p>
    <img src="{{ '/assets/images/Statics-2.png' | relative_url }}"
         alt="Finding reaction forces and member forces by method of joints"
         style="display:block; margin:0 auto; width:61.5%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>3. Material Properties and Minimum Area</h3>
    <p>Structural steel and aluminum are compared. The minimum cross-sectional area that avoids yielding is calculated for each, using a factor of safety of 2.</p>
    <p><strong>Design explanation:</strong> The minimum area comes from A = FOS · F / S<sub>y</sub>, using the maximum tension and compression forces from the previous step. Aluminum has a lower yield strength (95 MPa versus 250 MPa), so it needs about 2.6 times more area than steel. It is also much less dense, so the trade-off is a bigger, lighter section against a smaller, heavier one. These areas are only a lower bound, because the real sections are larger to also resist buckling in the compression members.</p>
    <img src="{{ '/assets/images/Statics-3.png' | relative_url }}"
         alt="Material properties table and minimum area for yielding, steel and aluminum"
         style="display:block; margin:0 auto; width:67.4%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>4. Unit-Load Analysis</h3>
    <p>A 1 kN unit load is applied at midspan, joint E, and the member forces are solved again with the method of joints.</p>
    <p><strong>Design explanation:</strong> These unit-load member forces (f) feed the virtual work formula for deflection, δ = Σ F·f·L / (A·E), where F is the real member force. Midspan is chosen because it is where the largest deflection of a simply supported truss occurs. The largest unit-load forces are 0.866 kN in CE and 1.155 kN in DF, which are the same members that govern the strength check.</p>
    <img src="{{ '/assets/images/Statics-4.png' | relative_url }}"
         alt="Unit-load member forces by method of joints"
         style="display:block; margin:0 auto; width:64.3%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>5. Beam and Material Comparison</h3>
    <p>A spreadsheet compares two W-beam sizes in both steel and aluminum. For every member it calculates stress, factor of safety, deflection and mass.</p>
    <p><strong>Design explanation:</strong> The goal is to minimize weight while keeping the factor of safety at or above 2. The comparison is meant to show that a smaller, denser, stronger steel section and a larger, lighter, weaker aluminum section can reach a similar margin, with the aluminum truss weighing noticeably less. Cells with a factor of safety below 2 are highlighted red, which shows where a combination of beam and material is too small.</p>
    <img src="{{ '/assets/images/Statics-5.png' | relative_url }}"
         alt="Spreadsheet comparing stress, FOS, deflection and mass for each beam and material"
         style="display:block; margin:0 auto; width:100%; height:auto;">
  </section>

</div>
