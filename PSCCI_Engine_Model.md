# Pseudo‑chastic Stratified‑Charged CI (PSCCI) Engine Model

## Overview
This wiki documents the Pseudo‑chastic Stratified‑Charged Compression‑Ignition (PSCCI) engine model, a PyChemkin-only feature designed to capture turbulence micro‑mixing effects in stratified Charged CI engines.

---

## Multi‑zone Stratified‑Charged CI Engine Model
The base multi‑zone SCCI model is built on the following assumptions:

- The in‑cylinder gas is non‑uniform in temperature and composition at initialization.
  The total gas mass is divided into multiple fluid material zones based on:
    - Local gas temperature
    - Local fuel species concentration

- Wall heat transfer in each zone depends on:
    - Zone temperature
    - Zone‑specific wall contact area

- Zones interact only through pressure–volume work at their boundaries.
    - No direct inter‑zonal species or enthalpy transport.


## Pseudo‑chastic Stratified‑Charged CI Engine Model
On top of the deterministic fluid‑zone formulation, a stochastic particle framework is introduced to represent turbulence micro‑mixing.

- The gas inside the cylinder is represented by equal‑mass stochastic particles.
- Each fluid zone contains a constant fraction of particles equal to its zonal mass fraction.
- Bulk fluid motion does not directly transport species or enthalpy between zones.
- A micro‑scale turbulence mixing process governs exchange between particles originating from different zones.

<div align="center">
  <img src="images/PSCCI_zones.png" alt="PSCCI zones" width="600">
</div>

The model is called “pseudo‑chastic” because:

Mixing events occur less frequently than in fully stochastic PDF models.
This approach bridges deterministic multi‑zone modeling and stochastic turbulence representation at manageable computational cost.

---

## Micro‑mixing Effects on HCCI Simulation Results
A representative multi‑zone SCCI case demonstrates the impact of micro‑mixing.
- Number of zones: 5
- Zonal stratification: Different equivalence ratios (φ)
- Number of particles: $N_{part}$ = 400
- Scalar mixing time scale: τ = 0.01 s
- Modified Curl’s mixing coefficient: $C_{mix}$ = 1.0

<div align="center">
  <img src="images/PSCCI_compare_model.png" alt="SCCI vs PSCCI" width="600">
</div>

---

## Effects of the Scalar Mixing Time Scale
The scalar mixing time scale τ controls turbulence mixing intensity.

- Shorter τ

   - Stronger turbulence mixing
   - Faster homogenization of species and temperature

- Longer τ

   - Weaker mixing
   - Results closer to the no‑mixing case

<div align="center">
  <img src="images/PSCCI_compare_mixing_time.png" alt="mixing time impact" width="600">
</div>

Key Observation

For τ = 0.1 s, the predicted pressure trace shows minimal deviation from no‑mixing results, indicating weak turbulence interaction at large time scales.

---

## Effects of the Mixing Model Parameter
The parameter $C_{mix}$ governs how completely particle pairs mix during a micro‑mixing event.

- Larger $C_{mix}$ values move particle states closer to their pair‑wise mean.
- Smaller $C_{mix}$ values result in incomplete mixing.

<div align="center">
  <img src="images/PSCCI_compare_Cmix.png" alt="model coeff impact" width="600">
</div>


Observed Trends

- $C_{mix}$ = 0.5:

   - Mixing is noticeably less effective.


- Larger $C_{mix}$ values:

   - Mixing effect saturates once particle pairs reach their mean.
   - Further increases do not significantly improve mixing.

