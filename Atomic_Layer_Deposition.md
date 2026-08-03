# Modeling Atomic Layer Deposition in a Transient PSR

## Overview

Atomic Layer Deposition (ALD) is a thin-film deposition process that uses alternating gas pulses.  
Unlike conventional CVD, ALD is a transient process with ideally self-limiting surface chemistry, enabling layer-by-layer growth. Film thickness is primarily controlled by the number of ALD cycles.

---

## Why ALD Is Useful

- Better process control than CVD
- More conformal film deposition
- Tradeoff: lower deposition rates, longer process times, and higher cost

## Process Optimization Goal

A key objective is to reduce precursor waste by minimizing gas that passes through the reactor without reacting at the surface, while still achieving complete substrate coverage.

## Why Use a Transient PSR Model

A standard PSR is typically a 0-D steady-state model at constant pressure.  
ALD behavior is pulse-driven and time-dependent, so transient simulation is needed.

The transient PSR model helps:
- Optimize pulse sequences
- Optimize cycle timing
- Achieve target pattern and film thickness
- Develop and validate ALD reaction mechanisms

---

## What This Example Demonstrates

This project shows how to set up and run an ALD process simulation using the transient PSR model with multiple inlets.
The ALD process runs in cycles in which the inlets of different gas compositions will be turned ON and OFF in terms.
The inlets have different flow-rate profiles, and only one inlet can be ON at any given moments.  
The reaction mechanism is alumina ALD and is described in Section 5.4.4 of the **Chemkin Tutorial** manual.

## Result Visualization

Typical results from an ALD simulation include the time profiles of
- the mole fractions of the gas reagents
- the site fractions of the surface species
- the linear deposition rate

<img src="images/plot_trans_PSR_ALD.png" alt="0-D ALD results" width="600">

---

## References and Additional Resources

- Detailed documentation of the **Atomic Layer Deposition** is available on the *Ansys Product Help* website