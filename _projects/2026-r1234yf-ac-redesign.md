---
layout: project
title: Car A/C Refrigerant Conversion
description: Switching a car air conditioner from R-134a to R-1234yf for MAE 2210
technologies:
  - Thermodynamics
  - Vapor-compression cycle
featured: false
image: /assets/images/r1234yf-ph.png
imagealt: Pressure-enthalpy diagram of the R-1234yf refrigeration cycle with states 1 to 4
---

## Problem

In this MAE 2210 project I switched a car air conditioner from R-134a to R-1234yf. The new system has to give the same 6.50 kW of cooling, with the evaporator at 5 °C and the condenser at 50 °C.

I assumed steady state and no pressure losses. Saturated vapor goes into the compressor and saturated liquid leaves the condenser. The expansion valve is isenthalpic and the compressor has a 75% isentropic efficiency. I ignored changes in kinetic and potential energy. All pressures are absolute.

## Operating pressures

- P₁ = P₄ = Psat(5 °C) = 3.731 bar
- P₂ = P₃ = Psat(50 °C) = 13.023 bar
- Pressure ratio P₂/P₁ = 13.023 / 3.731 = 3.49 (R-134a is 3.64)

## State calculations

State 1 (saturated vapor, 5 °C): h₁ = 366.52 kJ/kg, s₁ = 1.5987 kJ/(kg·K), v₁ = 0.048235 m³/kg

State 3 (saturated liquid, 50 °C): h₃ = 269.85 kJ/kg

State 4 (h₄ = h₃): x₄ = (269.85 − 206.51) / 160.01 = 0.396

State 2s (s₂ₛ = s₁ at 13.023 bar): s₁ = 1.5987 is less than s_g = 1.6092 at 50 °C, so state 2s is inside the saturation dome. It isn't superheated.

- x₂ₛ = (1.5987 − 1.2312) / 0.3780 = 0.9722
- h₂ₛ = 269.85 + 0.9722 × 122.13 = 388.59 kJ/kg

State 2 (actual outlet): h₂ = h₁ + (h₂ₛ − h₁)/0.75 = 366.52 + (388.59 − 366.52)/0.75 = 395.94 kJ/kg

h₂ is above h_g = 391.98, so state 2 is superheated. I interpolated in two steps.

1. At 55 °C, between 13 bar (h = 398.3, s = 1.629) and 14 bar (h = 395.8, s = 1.617), at 13.023 bar: h = 398.24, s = 1.6287.
2. Between saturated vapor (50 °C, h = 391.98, s = 1.6092) and that point: T₂ = 50 + 5 × (395.94 − 391.98)/(398.24 − 391.98) = 53.2 °C, s₂ = 1.622.

## State table

| State | Phase | P (bar) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---|---|---|---|---|
| 1 | Saturated vapor | 3.731 | 5 | 366.52 | 1.5987 | 0.048235 |
| 2s | Mixture, x = 0.972 | 13.023 | 50 | 388.59 | 1.5987 | |
| 2 | Superheated vapor | 13.023 | 53.2 | 395.94 | 1.622 | |
| 3 | Saturated liquid | 13.023 | 50 | 269.85 | 1.2312 | |
| 4 | Mixture, x = 0.396 | 3.731 | 5 | 269.85 | | |

## System performance

- Refrigeration effect: qₑ = h₁ − h₄ = 366.52 − 269.85 = 96.67 kJ/kg
- Mass flow: ṁ = 6.50 / 96.67 = 0.06724 kg/s
- Compressor power: Ẇ = ṁ(h₂ − h₁) = 0.06724 × 29.42 = 1.98 kW
- COP = 6.50 / 1.978 = 3.29
- Condenser heat rejection: 6.50 + 1.98 = 8.48 kW
- Inlet volume flow: V̇₁ = ṁv₁ = 0.06724 × 0.048235 = 0.003243 m³/s = 11.68 m³/h

## Comparison

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Mass flow (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.94 | see note |
| Compressor power (kW) | 1.79 | 1.98 | +10.5% |
| Cooling COP | 3.63 | 3.29 | −9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |

I don't compare the two discharge enthalpies directly, because the property tables use different reference values.

If compressor speed and volumetric efficiency stay the same, displacement scales with inlet volume flow. That gives V_d,yf / V_d,134a = 11.68 / 10.19 = 1.146, so the compressor needs about 14.6% more displacement.

## What has to change

The compressor has to get bigger or spin faster. R-1234yf absorbs less heat per kilogram, so the system needs more mass flow. The suction vapor is denser, which makes up for part of that, but volume flow still goes up 14.6%. The drive also has to supply about 10.5% more power.

The expansion valve has to pass about 34% more mass with a slightly smaller pressure drop (9.29 bar instead of 9.56 bar). It needs to be resized or recalibrated.

The condenser has to reject a bit more heat (2.3% more).

This is a simplified model. Isentropic compression ends slightly wet, and the actual outlet only has about 3 K of superheat. A real system would probably add some superheat before the compressor to protect it.
