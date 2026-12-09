---
layout: project
title: Radio Rendering
description: 
technologies:
  - Autodesk Fusion
featured: false   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

For a class, we were asked to CAD a complex object. This design was...Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut nec accumsan leo. Pellentesque ornare orci enim, vitae vestibulum nibh rutrum in. Donec pharetra risus nec ipsum fringilla, et mattis tortor auctor. Duis tortor ante, posuere ut odio a, scelerisque interdum purus. Aenean faucibus luctus est, sed bibendum tellus. 

Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

![Shaded rendering of earlier version]({{ "/assets/images/radio-machine.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}

Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

I was inspired by this old radio when I made this rendering:

![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

<div style="max-width:1617px; margin:0 auto;">

  <section style="margin-bottom:3rem;">
    <h3>1. Possible Truss Designs</h3>
    <p>Three candidate trusses were sketched, each spanning 12 m along the bottom chord. The starred design has a 9 m top chord and 3 m members.</p>
    <p>The starred design is built from equilateral triangles, so every member is 3 m long and every angle is 60°. That gives 15 identical-length members, which makes the geometry and the joint equations simple and lets one cross section be reused throughout. The other two designs need members of several different lengths and angles.</p>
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
    <p>While buckling was not being considered this assignment and an I-beam would generally offer stronger resistance to uniaxial bending, I opted for a W-beam profile as it provides a more distributed cross-sectional area and overall structural resistance to bending and potential buckling.</p>
    <p>In terms of material selection, I evaluated both structural steel and aluminum. Structural steel was considered for its industrial-standard use, high yield strength, and stiffness, allowing it to withstand greater applied loads before yielding. Aluminum was also evaluated because of its significantly lower density, making it an attractive alternative for this assignment, where minimizing overall structural weight is a primary objective.</p>
    <p>By comparing the minimum required cross-sectional areas of both materials using a factor of safety of 2, I could evaluate the trade-off between material strength and weight efficiency.</p>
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
    <p>The goal is to minimize weight while keeping the factor of safety at or above 2. The comparison is meant to show that a smaller, denser, stronger steel section and a larger, lighter, weaker aluminum section can reach a similar margin, with the aluminum truss weighing noticeably less. Cells with a factor of safety below 2 are highlighted red, which shows where a combination of beam and material is too small.</p>
    <img src="{{ '/assets/images/Statics-5.png' | relative_url }}"
         alt="Spreadsheet comparing stress, FOS, deflection and mass for each beam and material"
         style="display:block; margin:0 auto; width:100%; height:auto;">
  </section>

</div>
