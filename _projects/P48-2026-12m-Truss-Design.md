---
layout: project
title: Pedestrian Truss Bridge Design
description: 12-m Truss Design for Material Efficiency, FOS of 2.0
technologies:
  - Advanced Statics Problem
  - Calculations & Analysis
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

<p style="font-size:0.85rem; font-style:italic; color:#888; margin-top:0.4rem;">Check deflection unit-load method.</p>

## Contents
Executive summary and objectives • Initial sketches and truss geometry • Dimensioned drawing • Free-body diagrams • Member-force analysis • Material and cross-section selection • stress analysis •  Vertical deflection • Total mass • Comparison of design iterations • Final drawing and recommendations

## Work


<div style="max-width:1617px; margin:0 auto;">

  <section style="margin-bottom:3rem;">
    <h3>1. Possible Truss Designs</h3>
    <p>Below are the three candidate trusses, each spanning 12 m. The starred design is a <strong>warren bridge that has a 9.0m top and 3.0m members</strong>.</p>
    This efficient design is built from equilateral triangles, so every member is 3 m long and every angle is 60°. That gives 15 identical-length members, which makes the geometry and the joint equations simple and lets one cross section be reused throughout.
    <img src="{{ '/assets/images/Statics-1.png' | relative_url }}"
         alt="Possible truss designs with 12 m bottom chords"
         style="display:block; margin:1rem auto 0;; width:90.8%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>2. Finding Member Forces for Initial Design</h3>
    <p>The 30 kN total load is split between two trusses, giving 15 kN per truss. <strong>The method of joints</strong> is then used to solve every member force.</p>
    
    <img src="{{ '/assets/images/Statics-2.png' | relative_url }}"
         alt="Finding reaction forces and member forces by method of joints"
         style="display:block; margin:1rem auto 0;; width:91.3%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>3. Material Properties and Minimum Area</h3>
    <p>Structural steel and aluminum are compared. The minimum cross-sectional area that avoids yielding is calculated for each, using a factor of safety of 2.</p>

<p>While buckling was not being considered this assignment and an I-beam would generally offer stronger resistance to uniaxial bending, I opted for a <strong>W-beam</strong> as it provides a more distributed cross-sectional area and overall structural resistance to bending and potential buckling.</p>

<p>In terms of material selection, I evaluated both <strong>structural steel and aluminum</strong>. Structural steel is considered industrial-standard for its high yield strength and stiffness, allowing it to withstand greater applied loads before yielding. But for this assignment, I also evaluated aluminium for its significantly lower density, as minimizing overall structural weight is the primary objective. By comparing the minimum required cross-sectional areas of both materials using a factor of safety of 2, I could evaluate the trade-off between material strength and weight efficiency.</p>
By comparing the minimum required cross-sectional areas of both materials using a factor of safety of 2, I could evaluate the trade-off between material strength and weight efficiency.
    
    <img src="{{ '/assets/images/Statics-3.png' | relative_url }}"
         alt="Material properties table and minimum area for yielding, steel and aluminum"
         style="display:block; margin:1rem auto 0; width:100%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>4. Unit-Load Analysis for Deflection</h3>
    <p>A 1 kN unit load is applied at midspan, joint E, and the member forces are solved again with the method of joints.</p>
    
    <img src="{{ '/assets/images/Statics-4.png' | relative_url }}"
         alt="Unit-load member forces by method of joints"
         style="display:block; margin:1rem auto 0; width:95.4%; height:auto;">
  </section>

  <section style="margin-bottom:3rem;">
    <h3>5. Beam and Material Comparison</h3>
    <p>Through a spreadsheet I could compare two W-beam sizes in both steel and aluminum. For every member I calculated <strong>stress, factor of safety, deflection and mass</strong>.</p>
    
<p>The goal is to minimize weight while keeping the factor of safety at or above 2. The comparison was meant to show evaluate two main design alternatives: a smaller, denser, stronger steel section and a larger, noticeably lighter, weaker aluminum, as well as the combinations in-between. <p> 
    
<p>The cells with a factor of safety (FOS) below 2 are highlighted red, which shows where a combination of beam and material is too small.<p>
    <img src="{{ '/assets/images/Statics-5.png' | relative_url }}"
         alt="Spreadsheet comparing stress, FOS, deflection and mass for each beam and material"
         style="display:block; margin:1rem auto 0; width:100%; height:auto;">
  
With the spreadsheet, I tested different dimensions for the beam designs until they met the required factor of safety of 2. Both the smaller structural steel W-beam and the larger aluminum W-beam met it, with a <strong>minimum factor of safety and deflection maximum of 25mm</strong>. However, aluminum offered a significant advantage in terms of weight, with a total mass of the two truss system <strong>127 kg</strong>, compared with about <strong>233 kg for steel</strong>, which makes it roughly <strong>45% lighter</strong>. Since we are going for minimizing weight in this assignment;

<strong>the larger aluminum W-beam was the more efficient cross-section/material choice</strong>.
  
<section style="margin-bottom:3rem;">
    <h3>6. Accounting for Self-Weight</h3>
  
Since all 15 members have the same length, material and cross-sectional area, they all have the same weight.
  
 <img src="{{ '/assets/images/Statics-6.png' | relative_url }}"
         alt="Spreadsheet Calculating Self-Weights of Equal Sized Members on Joints"
         style="display:block; margin:1rem auto 0; width:100%; height:auto;">
         
<p style="font-size:0.85rem; font-style:italic; color:#888; margin-top:0.4rem;">Spreadsheet calculating self-weights on joints of equal sized members.</p>  

 <img src="{{ '/assets/images/Statics-7.png' | relative_url }}"
         alt="Calculating Forces on Joints: With Self-Weights of Equal Sized Members"
         style="display:block; margin:1rem auto 0; width:100%; height:auto;">

<section style="margin-bottom:3rem;">
    <h3>7. Final Verfications</h3>
  
<strong>Final design: Large W-Beam, Aluminum.</strong>
Final check of design requirments!

 <img src="{{ '/assets/images/Statics-8.png' | relative_url }}"
         alt="Final Verificaations"
         style="display:block; margin:1rem auto 0; width:100%; height:auto;">
