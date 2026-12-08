---
layout: project
title: R-1234yf Refrigerator
description: Redesigning a refrigeration cycle to use R-1234yf refrigerant.
featured: false   # change to true to always show this project on your home page
redirect_from:
  - /projects/2026-New-Project/
image: /assets/images/refrigeration-cycle.svg
imagealt: Diagram of the vapor-compression cycle. Refrigerant flows from the evaporator at 5 °C (state 1) to the compressor with efficiency 0.75 (state 2), the condenser at 50 °C (state 3), and the expansion valve where h4 equals h3 (state 4), then back to the evaporator.
---

## Introduction

A manufacturer wants to switch an automobile air-conditioning system from R-134a to R-1234yf. The redesigned system must keep the same evaporator cooling capacity and the same evaporator and condenser saturation temperatures. The goal is to find out what changes in the cycle when the refrigerant changes, even though the cooling it has to provide stays the same.

The system is a conventional vapor-compression refrigeration cycle, shown above. Refrigerant flows through the compressor, condenser, expansion valve and evaporator in the sequence 1 → 2 → 3 → 4 → 1.

### Assumptions

The same assumptions apply to both refrigerants:

- Steady-state operation.
- Negligible pressure losses in the evaporator, condenser and connecting lines.
- Saturated vapor enters the compressor (no suction superheat).
- Saturated liquid leaves the condenser (no liquid subcooling).
- The expansion valve is isenthalpic, so $$h_4 = h_3$$.
- The compressor's isentropic efficiency is 75% for both refrigerants.
- Changes in kinetic and potential energy are negligible.

### Design requirements

Both the original R-134a system and the replacement system must meet these requirements:

| Parameter | Specified value |
|---|---|
| Evaporator cooling capacity, $$\dot{Q}_e$$ | 6.50 kW |
| Evaporator saturation temperature, $$T_e$$ | 5 °C |
| Condenser saturation temperature, $$T_c$$ | 50 °C |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency, $$\eta_c$$ | 0.75 |
| Expansion valve | Isenthalpic |

Both saturation temperatures are held fixed during the conversion. In a real car the condenser temperature depends on the ambient temperature, condenser airflow and heat-rejection rate, but holding it fixed isolates the effect of changing the refrigerant.

### R-134a baseline

The original R-134a system is the baseline the new refrigerant is compared against:

| Quantity | R-134a result |
|---|---|
| Evaporator pressure | 3.626 bar |
| Condenser pressure | 13.189 bar |
| Refrigeration effect | 129.20 kJ/kg |
| Refrigerant mass flow rate | 0.05031 kg/s |
| Compressor discharge enthalpy | 286.22 kJ/kg |
| Compressor power | 1.79 kW |
| Cooling COP | 3.63 |
| Condenser heat rejection | 8.29 kW |
| Compressor inlet volume flow | 10.19 m³/h |
| Compressor pressure ratio | 3.64 |

## Analysis

Each calculation carries unrounded values from earlier steps. Only the final result is rounded to three significant figures and boxed.

### Part A: Determine the R-1234yf operating pressures

Determine the evaporator pressure of R-1234yf at 5 °C:

$$
P_{evap} = P_{sat}\big\vert_{T = 5^\circ\text{C}} = 3.73 \text{ bar} = 373 \text{ kPa} = 0.373 \text{ MPa}
$$

Determine the condenser pressure of R-1234yf at 50 °C:

$$
P_{cond} = P_{sat}\big\vert_{T = 50^\circ\text{C}} = 13.02 \text{ bar} = 1302 \text{ kPa} = 1.302 \text{ MPa}
$$

The compressor pressure ratio for R-1234yf:

$$
r_{1234yf} = \frac{P_{cond}}{P_{evap}} = \frac{13.02 \text{ bar}}{3.73 \text{ bar}} = 3.490617 \approx \boxed{3.49}
$$

The compressor pressure ratio for R-134a, at the same saturation temperatures:

$$
r_{134a} = \frac{13.189 \text{ bar}}{3.626 \text{ bar}} = 3.637341 \approx \boxed{3.64}
$$

Percent difference between the two, relative to R-134a:

$$
\begin{aligned}
\%\,\text{difference} &= \frac{r_{1234yf} - r_{134a}}{r_{134a}} \times 100\% \\
&= \frac{3.490617 - 3.637341}{3.637341} \times 100\% \\
&= -4.03385\% \approx \boxed{-4.03\%}
\end{aligned}
$$

### Part B: Determine the four thermodynamic states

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

Expansion valve exit. The throttling process keeps enthalpy constant, so $$h_4 = h_3 = 269.85 \text{ kJ/kg}$$. The quality at state 4 is then:

$$
\begin{aligned}
x_4 &= \frac{h_3 - h_f}{h_g - h_f} \\
&= \frac{269.85 \text{ kJ/kg} - 206.51 \text{ kJ/kg}}{366.52 \text{ kJ/kg} - 206.51 \text{ kJ/kg}} \\
&= 0.395850 \approx \boxed{0.396}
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
\begin{aligned}
x_{2s} &= \frac{s_{2s} - s_f}{s_g - s_f} \\
&= \frac{1.5987 \text{ kJ/(kg·K)} - 1.2312 \text{ kJ/(kg·K)}}{1.6092 \text{ kJ/(kg·K)} - 1.2312 \text{ kJ/(kg·K)}} \\
&= 0.972222 \approx \boxed{0.972}
\end{aligned}
$$

The enthalpy at state 2s is then:

$$
\begin{aligned}
h_{2s} &= h_f + x_{2s}\,(h_g - h_f) \\
&= 269.85 \text{ kJ/kg} + 0.972222\,(391.98 \text{ kJ/kg} - 269.85 \text{ kJ/kg}) \\
&= 388.5875 \text{ kJ/kg} \approx \boxed{389 \text{ kJ/kg}}
\end{aligned}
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
&= 366.52 \text{ kJ/kg} + \frac{388.5875 \text{ kJ/kg} - 366.52 \text{ kJ/kg}}{0.75} \\
&= 395.9433 \text{ kJ/kg} \approx \boxed{396 \text{ kJ/kg}}
\end{aligned}
$$

Since $$h_2$$ is greater than $$h_g = 391.98 \text{ kJ/kg}$$ at 50 °C, state 2 is a superheated vapor, so $$T_2$$ comes from the superheated-vapor table. The condenser pressure of 13.02 bar falls between the 13 bar and 14 bar sections, so first interpolate in temperature at 13 bar and at 14 bar, then in pressure.

At 13 bar, $$h = 395.9433 \text{ kJ/kg}$$ falls between the 50 °C and 55 °C rows:

$$
\begin{aligned}
T_{13} &= 50^\circ\text{C} + \frac{395.9433 \text{ kJ/kg} - 392.00 \text{ kJ/kg}}{398.30 \text{ kJ/kg} - 392.00 \text{ kJ/kg}}\,(55^\circ\text{C} - 50^\circ\text{C}) \\
&= 53.1296^\circ\text{C}
\end{aligned}
$$

At 14 bar, it falls between the 55 °C and 60 °C rows:

$$
\begin{aligned}
T_{14} &= 55^\circ\text{C} + \frac{395.9433 \text{ kJ/kg} - 395.80 \text{ kJ/kg}}{402.20 \text{ kJ/kg} - 395.80 \text{ kJ/kg}}\,(60^\circ\text{C} - 55^\circ\text{C}) \\
&= 55.1120^\circ\text{C}
\end{aligned}
$$

Interpolating in pressure to 13.02 bar:

$$
\begin{aligned}
T_2 &= T_{13} + \frac{13.02 \text{ bar} - 13 \text{ bar}}{14 \text{ bar} - 13 \text{ bar}}\,(T_{14} - T_{13}) \\
&= 53.1296^\circ\text{C} + (0.02)(55.1120^\circ\text{C} - 53.1296^\circ\text{C}) \\
&= 53.1693^\circ\text{C} \approx \boxed{53.2^\circ\text{C}}
\end{aligned}
$$

#### State summary

| State | Phase | x | P (bar) | T (°C) | v (m³/kg) | h (kJ/kg) | s (kJ/kg·K) |
|:---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Saturated vapor | 1 | 3.73 | 5 | 0.0482 | 366.52 | 1.5987 |
| 2s | Two-phase | 0.972 | 13.02 | 50 | – | 389 | 1.5987 |
| 2 | Superheated vapor | – | 13.02 | 53.2 | – | 396 | – |
| 3 | Saturated liquid | 0 | 13.02 | 50 | – | 269.85 | – |
| 4 | Two-phase | 0.396 | 3.73 | 5 | – | 269.85 | – |
{: .state-table}

A dash marks a value that wasn't needed for the analysis. Quality has no meaning for state 2, since it is a superheated vapor.

### Part C: Calculate R-1234yf system performance

#### Refrigeration effect

$$
\begin{aligned}
q_e &= h_1 - h_4 = 366.520 \text{ kJ/kg} - 269.85 \text{ kJ/kg} \\
&= 96.67 \text{ kJ/kg} \approx \boxed{96.7 \text{ kJ/kg}}
\end{aligned}
$$

#### Refrigerant mass flow rate

The evaporator cooling capacity is the mass flow rate times the refrigeration effect:

$$
\dot{Q}_e = \dot{m}\,q_e
$$

Solving for the mass flow rate:

$$
\dot{m} = \frac{\dot{Q}_e}{q_e} = \frac{6.50 \text{ kW}}{96.67 \text{ kJ/kg}} = 0.0672391 \text{ kg/s} \approx \boxed{0.0672 \text{ kg/s}}
$$

#### Compressor power

$$
\begin{aligned}
\dot{W}_c &= \dot{m}\,(h_2 - h_1) \\
&= (0.0672391 \text{ kg/s})(395.9433 \text{ kJ/kg} - 366.52 \text{ kJ/kg}) \\
&= 1.978397 \text{ kW} \approx \boxed{1.98 \text{ kW}}
\end{aligned}
$$

#### Coefficient of performance

$$
COP_R = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50 \text{ kW}}{1.978397 \text{ kW}} = 3.285488 \approx \boxed{3.29}
$$

#### Condenser heat-rejection rate

$$
\begin{aligned}
\dot{Q}_c &= \dot{Q}_e + \dot{W}_c = 6.50 \text{ kW} + 1.978397 \text{ kW} \\
&= 8.478397 \text{ kW} \approx \boxed{8.48 \text{ kW}}
\end{aligned}
$$

#### Compressor inlet volumetric flow rate

$$
\begin{aligned}
\dot{V}_1 &= \dot{m}\,v_1 \\
&= (0.0672391 \text{ kg/s})(0.0482 \text{ m}^3\text{/kg}) \\
&= 0.00324092 \text{ m}^3\text{/s} \approx \boxed{0.00324 \text{ m}^3\text{/s}} \\
&= 11.66732 \text{ m}^3\text{/h} \approx \boxed{11.7 \text{ m}^3\text{/h}}
\end{aligned}
$$

### Part D: Comparing R-134a and R-1234yf

| Quantity | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Evaporator pressure (bar) | 3.626 | 3.73 | +2.87% |
| Condenser pressure (bar) | 13.189 | 13.02 | −1.28% |
| Compressor pressure ratio | 3.64 | 3.49 | −4.03% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.7 | −25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.0672 | +33.6% |
| Compressor power (kW) | 1.79 | 1.98 | +10.5% |
| Cooling COP | 3.63 | 3.29 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.67 | +14.5% |
{: .state-table}

Each change is measured from R-134a, using the unrounded R-1234yf values:

$$
\%\,\text{change} = \frac{X_{1234yf} - X_{134a}}{X_{134a}} \times 100\%
$$

where $$X$$ is the quantity in that row.

#### Summary of results

We can see that for both the mass flow rate (+33.6%) and the compressor intake volumetric flow rate (+14.5%), switching to the R-1234yf refrigerant causes an increase in the necessary system flow rates. Since the volumetric flow rate increases while the system's volumetric efficiency and speed remain constant, according to

$$
\dot{V}_1 = \eta_v V_d N
$$

the volumetric displacement must increase to maintain the same cooling capacity. Because the speed and volumetric efficiency are the same for both refrigerants, the ratio of the required displacements equals the ratio of the volumetric flow rates:

$$
\frac{V_{d,1234yf}}{V_{d,134a}} = \frac{\dot{V}_{1,1234yf}}{\dot{V}_{1,134a}} = \frac{11.66732 \text{ m}^3\text{/h}}{10.19 \text{ m}^3\text{/h}} = 1.144978 \approx \boxed{1.14}
$$

so the compressor needs about 14.5% more displacement. Compressor power increases by 10.5% as a result of the switch to the new refrigerant. The coefficient of performance, on the other hand, decreases by 9.49% as a result of the change. The condenser must reject heat at a slightly higher rate, 2.27% higher than for R-134a. The evaporator pressure increases by 2.87% and the condenser pressure decreases by 1.28%.

#### Necessary changes to the system's hardware

The compressor must be designed to accommodate the 14.5% higher volumetric flow rate, and will also need to draw 10.5% more power. Thus, the compressor may need resizing to accommodate this larger flow rate, with about 14.5% more displacement. The expansion valve has a significant 33.6% increase in mass flow rate across it, which would involve increasing the size of its orifice. The pressure difference across the expansion valve, from the condenser to the evaporator, changes very little:

$$
\begin{aligned}
\Delta P_{1234yf} &= 13.02 \text{ bar} - 3.73 \text{ bar} = \boxed{9.29 \text{ bar}} \\
\Delta P_{134a} &= 13.189 \text{ bar} - 3.626 \text{ bar} = 9.563 \text{ bar} \approx \boxed{9.56 \text{ bar}}
\end{aligned}
$$

$$
\begin{aligned}
\%\,\text{difference} &= \frac{\Delta P_{1234yf} - \Delta P_{134a}}{\Delta P_{134a}} \times 100\% \\
&= \frac{9.29 \text{ bar} - 9.563 \text{ bar}}{9.563 \text{ bar}} \times 100\% \\
&= -2.85475\% \approx \boxed{-2.85\%}
\end{aligned}
$$

So the larger orifice is needed because of the increased mass flow rate rather than a change in pressure. In addition, most valves are specified to operate on a specific saturation curve, meaning that the expansion valve must be suited to function with R-1234yf.
