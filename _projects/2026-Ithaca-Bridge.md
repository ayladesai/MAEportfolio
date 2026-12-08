---
layout: project
title: Ithaca Bridge
description: Advanced Statics Project
technologies:
  - Onshape
featured: true   # change to true to always show this project on your home page
image: /assets/images/final-truss-design.png
imagealt: Dimensioned drawing of the final 12 m by 2 m steel truss, with every member labeled by its square bar side length
image_fit: contain   # show the whole drawing on its card instead of cropping it
hero: false          # the drawing already appears in the Executive Summary
---

## Givens

### Design requirements

| Parameter | Design specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

### Loading

- The bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load.
- The load must be transferred symmetrically to the two longitudinal trusses.
- The self-weight of the truss members must be included in the final design verification.

## Find

A suitable truss design that satisfies all of these conditions and minimizes weight.

## Executive Summary

The final design is a 12 m Pratt-style truss that is 2 m tall and built from solid square steel bars. The bars range in side length from 1 mm to 10 mm. The mass is 20.04 kg per truss and 40.07 kg for the entire bridge. The minimum factor of safety is 2.064, and the maximum deflection is 19.79 mm. Below is a drawing of the final design.

<figure class="figure">
  <img src="{{ '/assets/images/final-truss-design.png' | relative_url }}" style="background: #fff" alt="Dimensioned drawing of the final truss design, the same drawing as Figure 5. It is 12 m long and 2.0 m tall, with every member labeled by its square bar side length in millimeters, from 1 mm at the midspan vertical to 10 mm at the center of the top chord.">
</figure>

## Design and Analysis
To start designing this truss, I wanted to take inspiration from trusses that have already been engineered. We can see in Figures 1 and 2 that most trusses are made of two-force members linked to form triangles, then connected on the top or bottom by straight members for simplicity. They are also usually symmetric and feature the same pattern on both sides. In addition, trusses are typically made out of a form of structural steel and are constructed out of an I-beam cross section to minimize weight while maximizing stiffness. As a result of these common industry practices, my bridge will follow a similar design using structural steel. However, in this case all loads on the bridge members are axial, so bending is not a central failure mode. Instead, we mainly want to consider yielding, and thus the shape of the beam does not matter; only the cross-sectional area does. For this design, I will be using square beams for simplicity.

<div class="figure-row">
  <figure class="figure" style="flex-grow: 1.5">
    <img src="{{ '/assets/images/through-truss-bridge.jpg' | relative_url }}" alt="Old rusted steel through-truss bridge over brush and trees. Vertical posts and diagonal members form repeating triangles between a straight top chord and the deck, with sloped end posts and cross bracing overhead.">
    <figcaption>Figure 1</figcaption>
  </figure>
  <figure class="figure" style="flex-grow: 1.78">
    <img src="{{ '/assets/images/weathering-steel-truss-bridge.webp' | relative_url }}" alt="Long rust-colored steel pedestrian truss bridge crossing a river below a red sandstone cliff. Vertical posts alternate with diagonal members along its length, and a cyclist rides across.">
    <figcaption>Figure 2</figcaption>
  </figure>
</div>

Since the bridge is constructed by connecting two identical halves, I will assume that each half will endure half of the structural load, 15 kN.

$$
\begin{aligned}
F_{total} &= wL \\
w &= \frac{F_{total}}{L} = \frac{15 \text{ kN}}{12 \text{ m}} = 1.25 \text{ kN/m}
\end{aligned}
$$ 

<figure class="figure">
  <img src="{{ '/assets/images/truss-free-body-diagram.png' | relative_url }}" style="background: #fff" alt="Free-body diagram of one side truss, 12 m long and 2 m tall. Bottom joints A, C, D, F, H, J, L, N and P and top joints B, E, G, I, K, M and O are spaced a = 1.5 m apart, with diagonals b = 2.5 m and verticals c = 2 m. A pin support at A gives reactions Ax and Ay, a roller at P gives Py. The deck load acts as point loads at the bottom joints: F = wa = (1.25 kN/m)(1.5 m) = 1.875 kN downward at each interior joint C through N, and F_end = w(a/2) = (1.25 kN/m)(0.75 m) = 0.9375 kN downward at A and P.">
  <figcaption>Figure 3</figcaption>
</figure>

First, we need to solve for the support reactions $$A_x$$, $$A_y$$ and $$P_y$$ using $$\Sigma F = 0$$ and $$\Sigma M = 0$$.

<figure class="figure">
  <img src="{{ '/assets/images/support-reactions.png' | relative_url }}" style="background: #fff; max-width: 630px; margin: 0 auto" alt="Handwritten support reaction calculations. Sum of forces in i gives Ax = 0 kN. Sum of forces in j gives Ay + Py = 7F + 2F_end. Sum of moments about H gives Ay(4a) = Py(4a), so Ay = Py. Then 2Ay = 7F + 2F_end, so Ay = 15 kN / 2 = 7.5 kN and Py = Ay = 7.5 kN.">
</figure>

Given that $$A_x = 0$$, $$A_y = 7.5$$ kN and $$P_y = 7.5$$ kN, we can now use the method of joints to solve for the internal force in each member. Since the truss is symmetric, members in mirrored positions carry equal internal forces, so we can solve the left half and carry the solutions over to the right half.

<figure class="figure">
  <img src="{{ '/assets/images/joint-a.png' | relative_url }}" style="background: #fff; max-width: 800px; margin: 0 auto" alt="Handwritten method of joints at joint A. Free-body diagram with Ay upward, F_end downward, F_AC to the right and F_AB at angle theta above it. Sum of forces in y: Ay + F_AB sin theta − F_end = 0, so F_AB = (−Ay + F_end) / sin theta = (−7.5 kN + 0.9375 kN) / (2 m / 2.5 m) = −8.203125 kN. Sum of forces in x: F_AB cos theta + F_AC = 0, so F_AC = −F_AB cos theta = −(−8.203125)(1.5 / 2.5) = 4.921875 kN.">
</figure>

<figure class="figure">
  <img src="{{ '/assets/images/joint-c.png' | relative_url }}" style="background: #fff; max-width: 634px; margin: 0 auto" alt="Handwritten method of joints at joint C. Free-body diagram with F_BC upward, the joint load F downward, F_AC to the left and F_CD to the right. F_BC = F = 1.875 kN, and F_AC = F_CD = 4.921875 kN.">
</figure>

<figure class="figure">
  <img src="{{ '/assets/images/joint-b.png' | relative_url }}" style="background: #fff; max-width: 917px; margin: 0 auto" alt="Handwritten method of joints at joint B. Free-body diagram with F_BE to the right, F_BC downward, and F_AB and F_BD angled down to the left and right at theta from vertical. Sum of forces in y: −F_AB sin theta − F_BC − F_BD sin theta = 0, so F_BD = (−F_AB sin theta − F_BC) / sin theta = ((8.203125)(2/2.5) − 1.875) / (2/2.5) = 5.859375 kN. Sum of forces in x: F_BE + F_BD cos theta − F_AB cos theta = 0, so F_BE = F_AB cos theta − F_BD cos theta = (−8.203125)(1.5/2.5) − (5.859375)(1.5/2.5) = −8.4375 kN.">
</figure>

<figure class="figure">
  <img src="{{ '/assets/images/joint-d.png' | relative_url }}" style="background: #fff; max-width: 851px; margin: 0 auto" alt="Handwritten method of joints at joint D. Free-body diagram with F_BD angled up to the left, F_DE upward, F_CD to the left, F_DF to the right and the joint load F downward. Sum of forces in y: F_DE − F + F_BD sin theta = 0, so F_DE = −F_BD sin theta + F = −(5.859375)(2/2.5) + 1.875 = −2.8125 kN. Sum of forces in x: F_DF − F_CD − F_BD cos theta = 0, so F_DF = F_CD + F_BD cos theta = 4.921875 + (5.859375)(1.5/2.5) = 8.4375 kN.">
</figure>

<figure class="figure">
  <img src="{{ '/assets/images/joint-e.png' | relative_url }}" style="background: #fff; max-width: 739px; margin: 0 auto" alt="Handwritten method of joints at joint E. Free-body diagram with F_BE to the left, F_EG to the right, F_DE downward and F_EF angled down to the right. Sum of forces in y: −F_DE − F_EF sin theta = 0, so F_EF = −F_DE / sin theta = 2.8125 / (2/2.5) = 3.515625 kN. Sum of forces in x: F_EG + F_EF cos theta − F_BE = 0, so F_EG = F_BE − F_EF cos theta = −8.4375 − (3.515625)(1.5/2.5) = −10.546875 kN.">
</figure>

<figure class="figure">
  <img src="{{ '/assets/images/joint-f.png' | relative_url }}" style="background: #fff; max-width: 979px; margin: 0 auto" alt="Handwritten method of joints at joint F. Free-body diagram with F_EF angled up to the left, F_FG upward, F_DF to the left, F_FH to the right and the joint load F downward. Sum of forces in y: F_FG + F_EF sin theta − F = 0, so F_FG = F − F_EF sin theta = 1.875 − (3.515625)(2/2.5) = −0.9375 kN. Sum of forces in x: F_FH − F_EF cos theta − F_DF = 0, so F_FH = F_DF + F_EF cos theta = 8.4375 + (3.515625)(1.5/2.5) = 10.546875 kN.">
</figure>

<figure class="figure">
  <img src="{{ '/assets/images/joint-g.png' | relative_url }}" style="background: #fff; max-width: 911px; margin: 0 auto" alt="Handwritten method of joints at joint G. Free-body diagram with F_EG to the left, F_GI to the right, F_FG downward and F_GH angled down to the right. Sum of forces in y: −F_FG − F_GH sin theta = 0, so F_GH = −F_FG / sin theta = 0.9375 / (2/2.5) = 1.171875 kN. Sum of forces in x: F_GI + F_GH cos theta − F_EG = 0, so F_GI = F_EG − F_GH cos theta = −10.546875 − (1.171875)(1.5/2.5) = −11.25 kN.">
</figure>

<figure class="figure">
  <img src="{{ '/assets/images/joint-i.png' | relative_url }}" style="background: #fff; max-width: 601px; margin: 0 auto" alt="Handwritten method of joints at joint I. Free-body diagram with F_GI to the left, F_IK to the right and F_HI downward. F_HI = 0 kN.">
</figure>

### Member force summary

Members in mirrored positions on the right half carry the same force as their counterparts on the left half. Forces are rounded to three decimal places.

| Members | Force (kN) | Sense |
|---|---:|---|
| $$F_{BE} = F_{MO}$$ | 8.438 | Compression |
| $$F_{EG} = F_{KM}$$ | 10.547 | Compression |
| $$F_{GI} = F_{IK}$$ | 11.250 | Compression |
| $$F_{AC} = F_{NP}$$ | 4.922 | Tension |
| $$F_{CD} = F_{LN}$$ | 4.922 | Tension |
| $$F_{DF} = F_{JL}$$ | 8.438 | Tension |
| $$F_{FH} = F_{HJ}$$ | 10.547 | Tension |
| $$F_{AB} = F_{OP}$$ | 8.203 | Compression |
| $$F_{BD} = F_{LO}$$ | 5.859 | Tension |
| $$F_{EF} = F_{JM}$$ | 3.516 | Tension |
| $$F_{GH} = F_{HK}$$ | 1.172 | Tension |
| $$F_{BC} = F_{NO}$$ | 1.875 | Tension |
| $$F_{DE} = F_{LM}$$ | 2.813 | Compression |
| $$F_{FG} = F_{JK}$$ | 0.938 | Compression |
| $$F_{HI}$$ | 0.000 | Zero-force |
{: .state-table .member-table}

Having found all the internal forces, we can now compute the minimum cross-sectional area for each member, given that the yield strength of structural steel is 250 MPa.

$$
\sigma_{allow} = \frac{\sigma_y}{FS} = \frac{250 \text{ MPa}}{2} = 125 \text{ MPa}
$$

$$
\begin{aligned}
\sigma_{allow} &= \frac{F}{A} \\
A &= \frac{F}{\sigma_{allow}}
\end{aligned}
$$

We can then plug in all of the internal force values found above.

Given every cross-sectional area, we can compute the necessary side length of each square beam:

$$
s = \sqrt{A}
$$

| Members | Force (kN) | Minimum area (mm²) | Side length (mm) |
|---|---:|---:|---:|
| $$A_{BE} = A_{MO}$$ | 8.438 | 67.500 | 8.216 |
| $$A_{EG} = A_{KM}$$ | 10.547 | 84.375 | 9.186 |
| $$A_{GI} = A_{IK}$$ | 11.250 | 90.000 | 9.487 |
| $$A_{AC} = A_{NP}$$ | 4.922 | 39.375 | 6.275 |
| $$A_{CD} = A_{LN}$$ | 4.922 | 39.375 | 6.275 |
| $$A_{DF} = A_{JL}$$ | 8.438 | 67.500 | 8.216 |
| $$A_{FH} = A_{HJ}$$ | 10.547 | 84.375 | 9.186 |
| $$A_{AB} = A_{OP}$$ | 8.203 | 65.625 | 8.101 |
| $$A_{BD} = A_{LO}$$ | 5.859 | 46.875 | 6.847 |
| $$A_{EF} = A_{JM}$$ | 3.516 | 28.125 | 5.303 |
| $$A_{GH} = A_{HK}$$ | 1.172 | 9.375 | 3.062 |
| $$A_{BC} = A_{NO}$$ | 1.875 | 15.000 | 3.873 |
| $$A_{DE} = A_{LM}$$ | 2.813 | 22.500 | 4.743 |
| $$A_{FG} = A_{JK}$$ | 0.938 | 7.500 | 2.739 |
| $$A_{HI}$$ | 0.000 | 0.000 | 0.000 |
{: .state-table .member-table}

Now we have to factor in the weight of each beam. Using the cross-sectional areas above as a first guess, we can compute the mass of each beam:

$$
m = \rho A L
$$

where $$\rho = 7860 \text{ kg/m}^3$$ is the density of structural steel.

The weight of each beam is then:

$$
W = mg
$$

where $$g = 9.81 \text{ m/s}^2$$.

Since beam HI cannot actually have a side length of zero, we will give it a side length of 1 mm.

Using these equations, the mass and weight of each beam are:

| Members | Length (m) | Area (mm²) | Mass (kg) | Weight (N) |
|---|---:|---:|---:|---:|
| $$m_{BE} = m_{MO}$$ | 1.5 | 67.500 | 0.7958 | 7.8070 |
| $$m_{EG} = m_{KM}$$ | 1.5 | 84.375 | 0.9948 | 9.7588 |
| $$m_{GI} = m_{IK}$$ | 1.5 | 90.000 | 1.0611 | 10.4094 |
| $$m_{AC} = m_{NP}$$ | 1.5 | 39.375 | 0.4642 | 4.5541 |
| $$m_{CD} = m_{LN}$$ | 1.5 | 39.375 | 0.4642 | 4.5541 |
| $$m_{DF} = m_{JL}$$ | 1.5 | 67.500 | 0.7958 | 7.8070 |
| $$m_{FH} = m_{HJ}$$ | 1.5 | 84.375 | 0.9948 | 9.7588 |
| $$m_{AB} = m_{OP}$$ | 2.5 | 65.625 | 1.2895 | 12.6503 |
| $$m_{BD} = m_{LO}$$ | 2.5 | 46.875 | 0.9211 | 9.0359 |
| $$m_{EF} = m_{JM}$$ | 2.5 | 28.125 | 0.5527 | 5.4216 |
| $$m_{GH} = m_{HK}$$ | 2.5 | 9.375 | 0.1842 | 1.8072 |
| $$m_{BC} = m_{NO}$$ | 2.0 | 15.000 | 0.2358 | 2.3132 |
| $$m_{DE} = m_{LM}$$ | 2.0 | 22.500 | 0.3537 | 3.4698 |
| $$m_{FG} = m_{JK}$$ | 2.0 | 7.500 | 0.1179 | 1.1566 |
| $$m_{HI}$$ | 2.0 | 1.000 | 0.0157 | 0.1542 |
{: .state-table .member-table}

Counting both halves, the total mass of one truss is 18.467 kg, which weighs 181.16 N.

If we assume the self-weight is uniformly distributed across the joints, in the same fashion as the deck load, the total force scales up by:

$$
k = \frac{15 \text{ kN} + 0.18116 \text{ kN}}{15 \text{ kN}} = 1.01208
$$

Multiplying each minimum area by $$k$$ gives the new minimum cross-sectional areas:

| Members | Original area (mm²) | Scaled area (mm²) | Side length (mm) | Rounded side length (mm) | Weight (N) |
|---|---:|---:|---:|---:|---:|
| $$A_{BE} = A_{MO}$$ | 67.500 | 68.315 | 8.265 | 8.5 | 8.3564 |
| $$A_{EG} = A_{KM}$$ | 84.375 | 85.394 | 9.241 | 9.5 | 10.4383 |
| $$A_{GI} = A_{IK}$$ | 90.000 | 91.087 | 9.544 | 10.0 | 11.5660 |
| $$A_{AC} = A_{NP}$$ | 39.375 | 39.851 | 6.313 | 6.5 | 4.8866 |
| $$A_{CD} = A_{LN}$$ | 39.375 | 39.851 | 6.313 | 6.5 | 4.8866 |
| $$A_{DF} = A_{JL}$$ | 67.500 | 68.315 | 8.265 | 8.5 | 8.3564 |
| $$A_{FH} = A_{HJ}$$ | 84.375 | 85.394 | 9.241 | 9.5 | 10.4383 |
| $$A_{AB} = A_{OP}$$ | 65.625 | 66.418 | 8.150 | 8.5 | 13.9274 |
| $$A_{BD} = A_{LO}$$ | 46.875 | 47.441 | 6.888 | 7.0 | 9.4456 |
| $$A_{EF} = A_{JM}$$ | 28.125 | 28.465 | 5.335 | 5.5 | 5.8312 |
| $$A_{GH} = A_{HK}$$ | 9.375 | 9.488 | 3.080 | 3.5 | 2.3614 |
| $$A_{BC} = A_{NO}$$ | 15.000 | 15.181 | 3.896 | 4.0 | 2.4674 |
| $$A_{DE} = A_{LM}$$ | 22.500 | 22.772 | 4.772 | 5.0 | 3.8553 |
| $$A_{FG} = A_{JK}$$ | 7.500 | 7.591 | 2.755 | 3.0 | 1.3879 |
| $$A_{HI}$$ | 1.000 | 1.000 | 1.000 | 1.0 | 0.1542 |
{: .state-table .member-table}

Beam HI still carries no force, so it keeps its 1 mm side length.

In this case, we should round up to ensure that each beam has at least the side length necessary to maintain a factor of safety of 2. In addition, we want to round because it makes sourcing the proper beams for constructing this bridge much easier.

Given the changes to each beam's dimensions and weight, we can now do a final stress check. With the rounded side lengths, the total weight of one truss is 196.56 N, so the self-weight factor becomes:

$$
k = \frac{15 \text{ kN} + 0.19656 \text{ kN}}{15 \text{ kN}} = 1.01310
$$

We can then compute the new force in each beam from its deck-load force:

$$
F = F_{deck} \, k
$$

Using this force, we can compute the new stress in each beam and the resulting factor of safety:

$$
\begin{aligned}
\sigma &= \frac{F}{A} \\
FS &= \frac{250 \text{ MPa}}{\sigma}
\end{aligned}
$$

| Members | Deck-load force (kN) | Force (kN) | Area (mm²) | Stress (MPa) | Factor of safety |
|---|---:|---:|---:|---:|---:|
| $$F_{BE} = F_{MO}$$ | 8.438 | 8.548 | 72.25 | 118.312 | 2.113 |
| $$F_{EG} = F_{KM}$$ | 10.547 | 10.685 | 90.25 | 118.394 | 2.112 |
| $$F_{GI} = F_{IK}$$ | 11.250 | 11.397 | 100.00 | 113.974 | 2.193 |
| $$F_{AC} = F_{NP}$$ | 4.922 | 4.986 | 42.25 | 118.020 | 2.118 |
| $$F_{CD} = F_{LN}$$ | 4.922 | 4.986 | 42.25 | 118.020 | 2.118 |
| $$F_{DF} = F_{JL}$$ | 8.438 | 8.548 | 72.25 | 118.312 | 2.113 |
| $$F_{FH} = F_{HJ}$$ | 10.547 | 10.685 | 90.25 | 118.394 | 2.112 |
| $$F_{AB} = F_{OP}$$ | 8.203 | 8.311 | 72.25 | 115.025 | 2.173 |
| $$F_{BD} = F_{LO}$$ | 5.859 | 5.936 | 49.00 | 121.146 | 2.064 |
| $$F_{EF} = F_{JM}$$ | 3.516 | 3.562 | 30.25 | 117.741 | 2.123 |
| $$F_{GH} = F_{HK}$$ | 1.172 | 1.187 | 12.25 | 96.916 | 2.580 |
| $$F_{BC} = F_{NO}$$ | 1.875 | 1.900 | 16.00 | 118.723 | 2.106 |
| $$F_{DE} = F_{LM}$$ | 2.813 | 2.849 | 25.00 | 113.974 | 2.193 |
| $$F_{FG} = F_{JK}$$ | 0.938 | 0.950 | 9.00 | 105.531 | 2.369 |
| $$F_{HI}$$ | 0.000 | 0.000 | 1.00 | 0.000 | – |
{: .state-table .member-table}

We can see that the lowest factor of safety is 2.064, which is greater than 2, so we meet that requirement. The design has a total mass of 20.04 kg per truss, or 40.07 kg for the whole bridge. The last thing to check is beam deflection.

To analyze deflection in a truss, we can use the unit load method. This involves applying a 1 kN load at joint H and then finding the resulting force in every beam. For a symmetric, simply supported truss under symmetric loading, the maximum deflection occurs at midspan, so the unit load is applied at H, the midspan joint of the deck.

<figure class="figure">
  <img src="{{ '/assets/images/truss-unit-load-diagram.png' | relative_url }}" style="background: #fff" alt="Free-body diagram of one side truss for the unit load method, 12 m long and 2 m tall, with the same joints and member lengths as Figure 3 (a = 1.5 m, b = 2.5 m, c = 2 m). A single 1 kN load acts downward at bottom joint H at midspan, with a pin support at A giving reactions Ax and Ay and a roller at P giving Py.">
  <figcaption>Figure 4</figcaption>
</figure>

Now we can solve for the support reactions $$A_x$$, $$A_y$$ and $$P_y$$ under the unit load.

<figure class="figure">
  <img src="{{ '/assets/images/unit-load-reactions.png' | relative_url }}" style="background: #fff; max-width: 463px; margin: 0 auto" alt="Handwritten unit load support reactions. Sum of forces in x gives Ax = 0. Sum of forces in y gives Ay = Py = 0.5 kN.">
</figure>

Now we can solve each joint.

<figure class="figure">
  <img src="{{ '/assets/images/unit-load-joints-a-c-b.png' | relative_url }}" style="background: #fff; max-width: 645px; margin: 0 auto" alt="Handwritten unit load method of joints for joints A, C and B. Joint A: Ay + F_AB sin theta = 0 gives F_AB = −0.5 / (2/2.5) = −0.625 kN, and F_AC = −F_AB cos theta = −(−0.625)(1.5/2.5) = 0.375 kN. Joint C: F_BC = 0 and F_AC = F_CD = 0.375 kN. Joint B: F_BD = (−F_AB sin theta − F_BC) / sin theta = (−(−0.625)(2/2.5) − 0) / (2/2.5) = 0.625 kN, and F_BE = F_AB cos theta − F_BD cos theta = (−0.625)(1.5/2.5) − (0.625)(1.5/2.5) = −0.75 kN.">
</figure>

<figure class="figure">
  <img src="{{ '/assets/images/unit-load-joints-d-e-f.png' | relative_url }}" style="background: #fff; max-width: 468px; margin: 0 auto" alt="Handwritten unit load method of joints for joints D, E and F. Joint D: F_DE = −F_BD sin theta = −(0.625)(2/2.5) = −0.5 kN, and F_DF = F_CD + F_BD cos theta = 0.375 + (0.625)(1.5/2.5) = 0.75 kN. Joint E: F_EF = −F_DE / sin theta = 0.5 / (2/2.5) = 0.625 kN, and F_EG = F_BE − F_EF cos theta = −0.75 − (0.625)(1.5/2.5) = −1.125 kN. Joint F: F_FG = −F_EF sin theta = −(0.625)(2/2.5) = −0.5 kN, and F_FH = F_DF + F_EF cos theta = 0.75 + (0.625)(1.5/2.5) = 1.125 kN.">
</figure>

<figure class="figure">
  <img src="{{ '/assets/images/unit-load-joints-g-i.png' | relative_url }}" style="background: #fff; max-width: 675px; margin: 0 auto" alt="Handwritten unit load method of joints for joints G and I. Joint G: −F_FG − F_GH sin theta = 0 gives F_GH = −F_FG / sin theta = 0.5 / (2/2.5) = 0.625 kN, and F_GI = F_EG − F_GH cos theta = (−1.125) − (0.625)(1.5/2.5) = −1.5 kN. Joint I: F_HI = 0 kN.">
</figure>

The internal force in every member under the 1 kN unit load is summarized below. Dividing each force by the 1 kN unit load gives a unitless force per unit load, $$f$$, which is negative for members in compression.

| Members | Force (kN) | Sense | Per unit load, $$f$$ |
|---|---:|---|---:|
| $$F_{BE} = F_{MO}$$ | 0.750 | Compression | -0.750 |
| $$F_{EG} = F_{KM}$$ | 1.125 | Compression | -1.125 |
| $$F_{GI} = F_{IK}$$ | 1.500 | Compression | -1.500 |
| $$F_{AC} = F_{NP}$$ | 0.375 | Tension | 0.375 |
| $$F_{CD} = F_{LN}$$ | 0.375 | Tension | 0.375 |
| $$F_{DF} = F_{JL}$$ | 0.750 | Tension | 0.750 |
| $$F_{FH} = F_{HJ}$$ | 1.125 | Tension | 1.125 |
| $$F_{AB} = F_{OP}$$ | 0.625 | Compression | -0.625 |
| $$F_{BD} = F_{LO}$$ | 0.625 | Tension | 0.625 |
| $$F_{EF} = F_{JM}$$ | 0.625 | Tension | 0.625 |
| $$F_{GH} = F_{HK}$$ | 0.625 | Tension | 0.625 |
| $$F_{BC} = F_{NO}$$ | 0.000 | Zero-force | 0.000 |
| $$F_{DE} = F_{LM}$$ | 0.500 | Compression | -0.500 |
| $$F_{FG} = F_{JK}$$ | 0.500 | Compression | -0.500 |
| $$F_{HI}$$ | 0.000 | Zero-force | 0.000 |
{: .state-table .member-table}

Given all of the information computed above, we can now compute the deflection of joint H due to the deck load. We can do this using the following equation:

$$
\delta_H = \sum_i \frac{f_i F_i L_i}{A_i E} \, n_i
$$

where $$f_i$$ is the force in member $$i$$ per unit load, $$F_i$$ is its force under the deck load, $$L_i$$ is its length, $$A_i$$ is its cross-sectional area, $$E$$ is the modulus of elasticity of steel and $$n_i$$ is the number of members with those values.

Using $$E = 200$$ GPa for structural steel, the forces with self-weight from the final stress check, and the rounded cross-sectional areas, each member contributes:

| Member | Force (N) | Length (m) | $$f$$ | Area (m²) | Count | $$\frac{f_i F_i L_i}{A_i E} n_i$$ (mm) |
|---|---:|---:|---:|---:|---:|---:|
| BE, MO | -8,548.0 | 1.5 | -0.750 | 72.25 × 10⁻⁶ | 2 | 1.3310 |
| EG, KM | -10,685.0 | 1.5 | -1.125 | 90.25 × 10⁻⁶ | 2 | 1.9979 |
| GI, IK | -11,397.4 | 1.5 | -1.500 | 100.00 × 10⁻⁶ | 2 | 2.5644 |
| AC, NP | 4,986.4 | 1.5 | 0.375 | 42.25 × 10⁻⁶ | 2 | 0.6639 |
| CD, LN | 4,986.4 | 1.5 | 0.375 | 42.25 × 10⁻⁶ | 2 | 0.6639 |
| DF, JL | 8,548.0 | 1.5 | 0.750 | 72.25 × 10⁻⁶ | 2 | 1.3310 |
| FH, HJ | 10,685.0 | 1.5 | 1.125 | 90.25 × 10⁻⁶ | 2 | 1.9979 |
| AB, OP | -8,310.6 | 2.5 | -0.625 | 72.25 × 10⁻⁶ | 2 | 1.7973 |
| BD, LO | 5,936.1 | 2.5 | 0.625 | 49.00 × 10⁻⁶ | 2 | 1.8929 |
| EF, JM | 3,561.7 | 2.5 | 0.625 | 30.25 × 10⁻⁶ | 2 | 1.8397 |
| GH, HK | 1,187.2 | 2.5 | 0.625 | 12.25 × 10⁻⁶ | 2 | 1.5143 |
| BC, NO | 1,899.6 | 2.0 | 0.000 | 16.00 × 10⁻⁶ | 2 | 0.0000 |
| DE, LM | -2,849.3 | 2.0 | -0.500 | 25.00 × 10⁻⁶ | 2 | 1.1397 |
| FG, JK | -949.8 | 2.0 | -0.500 | 9.00 × 10⁻⁶ | 2 | 1.0553 |
| HI | 0.0 | 2.0 | 0.000 | 1.00 × 10⁻⁶ | 1 | 0.0000 |
| **Total** | | | | | | **19.79** |
{: .state-table .member-table}

Summing the contributions, we get:

$$
\delta_H = 19.79 \text{ mm}
$$

Since 19.79 mm is less than the 25 mm deflection limit, this truss passes the maximum deflection requirement.

## Conclusion

The final design is a 12 m Pratt-style truss that is 2 m tall and built from solid square steel bars. The bars range in side length from 1 mm to 10 mm. The mass is 20.04 kg per truss and 40.07 kg for the entire bridge. The minimum factor of safety is 2.064, and the maximum deflection is 19.79 mm. Below is a drawing of the final design.

<figure class="figure">
  <img src="{{ '/assets/images/final-truss-design.png' | relative_url }}" style="background: #fff" alt="Dimensioned drawing of the final truss design, 12 m long and 2.0 m tall, with every member labeled by its square bar side length in millimeters. Top chord: 8.5, 9.5, 10, 10, 9.5 and 8.5 mm. Bottom chord: 6.5, 6.5, 8.5, 9.5, 9.5, 8.5, 6.5 and 6.5 mm. End posts: 8.5 mm. Diagonals from the ends toward the center: 7, 5.5 and 3.5 mm. Verticals: 4, 5 and 3 mm on each side and 1 mm at midspan. A note says all horizontal members are 1.5 m long, vertical members are 2 m long and diagonal members are 2.5 m long.">
  <figcaption>Figure 5</figcaption>
</figure>

Using variable widths for the beams allows us to decrease weight; however, it does increase complexity. If we wanted to use a uniform beam design, every beam would need the largest cross-sectional area required, which in our case is the 10 mm side length. With 55 m of members per truss, this would increase the mass to 43.23 kg per truss and 86.46 kg for the entire bridge, more than double the variable design. As a result, I have chosen the design with variable cross-sectional areas, as it allows for a significant weight decrease.

It is also important to note that this analysis did not consider buckling, which could heavily affect the design choices. In addition, this truss used the minimum height; however, increasing the height could potentially reduce the necessary weight of the truss. The 1 mm bar at HI is a placeholder, since HI carries no force under this load case. In practice, it should be sized to a practical minimum, because it braces the top chord at joint I and could carry load under unsymmetric pedestrian loading.
