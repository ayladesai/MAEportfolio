---
layout: project
title: 1234f Refrigerator
description: Redesigning a refrigeration cycle to use a 1234f refrigerant.
featured: false   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Describe the main image here for screen readers
---

A manufacturer wants to switch from using R-134a to R-1234f; however, they want the refrigeration cycle to maintain the same evaporator cooling capacity and the same evaporator and condenser saturation temperatures.

## Analysis

### Part A

Determine the evaporator pressure of R-1234f at 5 °C:

$$
P_{evap} = P_{sat}\big\vert_{T = 5^\circ\text{C}} = 3.73 \text{ bar} = 373 \text{ kPa} = 0.373 \text{ MPa}
$$

Determine the condenser pressure of R-1234f at 50 °C:

$$
P_{cond} = P_{sat}\big\vert_{T = 50^\circ\text{C}} = 13.02 \text{ bar} = 1302 \text{ kPa} = 1.302 \text{ MPa}
$$

The compressor pressure ratio for R-1234f:

$$
r_{1234f} = \frac{P_{cond}}{P_{evap}} = \frac{13.02 \text{ bar}}{3.73 \text{ bar}} = 3.49
$$

The compressor pressure ratio for R-134a, at the same saturation temperatures:

$$
r_{134a} = \frac{13.189 \text{ bar}}{3.626 \text{ bar}} = 3.64
$$

Percent difference between the two, relative to R-134a:

$$
\%\,\text{difference} = \frac{r_{134a} - r_{1234f}}{r_{134a}} \times 100\% = \frac{3.6373 - 3.4906}{3.6373} \times 100\% = 4.03\%
$$

### Part B

Determine the four thermodynamic states of the cycle:

#### State 1

Compressor inlet. The refrigerant is a saturated vapor, so:

$$
\begin{aligned}
h_1 &= 366.5200 \text{ kJ/kg} \\
v_1 &= 0.0482 \text{ m}^3\text{/kg} \\
s_1 &= 1.5987 \text{ kJ/(kg·K)}
\end{aligned}
$$

#### State 3

Condenser exit. The refrigerant is a saturated liquid, so:

$$
h_3 = 269.85 \text{ kJ/kg}
$$

#### State 4

Expansion valve exit. The throttling process keeps enthalpy constant, so $$h_4 = h_3 = 269.85$$ kJ/kg. The quality at state 4 is then:

$$
x_4 = \frac{h_3 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = 0.396
$$

#### State 2

Actual compressor exit. The compressor's isentropic efficiency is:

$$
\eta_c = \frac{h_{2s} - h_1}{h_2 - h_1} = 0.75
$$

Solving for $$h_2$$:

$$
\begin{aligned}
h_2 &= h_1 + \frac{h_{2s} - h_1}{\eta_c} \\
&= 366.52 + \frac{388.56 - 366.52}{0.75} \\
&= 395.91 \text{ kJ/kg}
\end{aligned}
$$

#### State 2s

Isentropic compressor exit. At the condenser saturation temperature of 50 °C:

$$
\begin{aligned}
s_g &= 1.6092 \text{ kJ/(kg·K)} \\
s_f &= 1.2312 \text{ kJ/(kg·K)}
\end{aligned}
$$

The compression from state 1 is isentropic, so:

$$
s_{2s} = s_1 = 1.5987 \text{ kJ/(kg·K)}
$$

Since $$s_f < s_{2s} < s_g$$, state 2s falls inside the saturation dome. The quality at state 2s is then:

$$
x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = 0.972
$$

The enthalpy at state 2s is then:

$$
h_{2s} = h_f + x_{2s}\,(h_g - h_f) = 269.85 + 0.972\,(391.98 - 269.85) = 388.56 \text{ kJ/kg}
$$

Explain your results here.

![Describe this image]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Final paragraph goes here. The image above floats to the left of this text.
