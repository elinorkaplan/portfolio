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
    The starred design is built from equilateral triangles, so every member is 3 m long and every angle is 60°. That gives 15 identical-length members, which makes the geometry and the joint equations simple and lets one cross section be reused throughout. The other two designs need members of several different lengths and angles.</p>
    <img src="{{ '/assets/images/Statics-1.png' | relative_url }}"
         alt="Possible truss designs with 12 m bottom chords"
         style="display:block; margin:0 auto; width:90.8%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>2. Finding Member Forces</h3>
    <p>The 30 kN total load is split between two trusses, giving 15 kN per truss. The method of joints is then used to solve every member force.</p>
    
    <img src="{{ '/assets/images/Statics-2.png' | relative_url }}"
         alt="Finding reaction forces and member forces by method of joints"
         style="display:block; margin:0 auto; width:91.3%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>3. Material Properties and Minimum Area</h3>
    <p>Structural steel and aluminum are compared. The minimum cross-sectional area that avoids yielding is calculated for each, using a factor of safety of 2.</p>

While buckling was not being considered this assignment and an I-beam would generally offer stronger resistance to uniaxial bending, I opted for a W-beam profile as it provides a more distributed cross-sectional area and overall structural resistance to bending and potential buckling.

In terms of material selection, I evaluated both structural steel and aluminum. Structural steel was considered for its industrial-standard use, high yield strength, and stiffness, allowing it to withstand greater applied loads before yielding. Aluminum was also evaluated because of its significantly lower density, making it an attractive alternative for this assignment, where minimizing overall structural weight is a primary objective. 

By comparing the minimum required cross-sectional areas of both materials using a factor of safety of 2, I could evaluate the trade-off between material strength and weight efficiency.
    
    <img src="{{ '/assets/images/Statics-3.png' | relative_url }}"
         alt="Material properties table and minimum area for yielding, steel and aluminum"
         style="display:block; margin:0 auto; width:100%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>4. Unit-Load Analysis</h3>
    <p>A 1 kN unit load is applied at midspan, joint E, and the member forces are solved again with the method of joints.</p>
    
    <img src="{{ '/assets/images/Statics-4.png' | relative_url }}"
         alt="Unit-load member forces by method of joints"
         style="display:block; margin:0 auto; width:95.4%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>5. Beam and Material Comparison</h3>
    <p>A spreadsheet compares two W-beam sizes in both steel and aluminum. For every member it calculates stress, factor of safety, deflection and mass.</p>
    
    The goal is to minimize weight while keeping the factor of safety at or above 2. The comparison is meant to show that a smaller, denser, stronger steel section and a larger, lighter, weaker aluminum section can reach a similar margin, with the aluminum truss weighing noticeably less. Cells with a factor of safety below 2 are highlighted red, which shows where a combination of beam and material is too small.</p>
    <img src="{{ '/assets/images/Statics-5.png' | relative_url }}"
         alt="Spreadsheet comparing stress, FOS, deflection and mass for each beam and material"
         style="display:block; margin:0 auto; width:100%; height:auto;">
  </section>

</div>

  <section style="margin-bottom:3rem;">
    <h3>5. Beam and Material Comparison</h3>
    <p>A spreadsheet compares two W-beam sizes in both steel and aluminum. For every member it calculates stress, factor of safety, deflection and mass.</p>
    
    The goal is to minimize weight while keeping the factor of safety at or above 2. The comparison is meant to show that a smaller, denser, stronger steel section and a larger, lighter, weaker aluminum section can reach a similar margin, with the aluminum truss weighing noticeably less. Cells with a factor of safety below 2 are highlighted red, which shows where a combination of beam and material is too small.</p>
    <img src="{{ '/assets/images/Statics-5.png' | relative_url }}"
         alt="Spreadsheet comparing stress, FOS, deflection and mass for each beam and material"
         style="display:block; margin:0 auto; width:100%; height:auto;">
  </section>

</div>
