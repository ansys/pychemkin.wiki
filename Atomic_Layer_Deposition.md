# Modeling Atomic Layer Deposition in a Transient PSR

## Overview

Atomic Layer Deposition (ALD) is a thin-film deposition process that uses alternating gas pulses.  
Unlike conventional CVD, ALD is a transient process with ideally self-limiting surface chemistry, enabling layer-by-layer growth. Film thickness is primarily controlled by the number of ALD cycles.

The advantages of the ALD process are:
- Better process control than CVD
- More conformal film deposition
- Tradeoff: lower deposition rates, longer process times, and higher cost

## Why Use a Transient PSR Model

A standard PSR is typically a 0-D steady-state model at constant pressure.  
ALD behavior is pulse-driven and time-dependent, so transient simulation is needed.

The transient PSR model helps:
- Optimize pulse sequences
- Optimize cycle timing
- Achieve target pattern and film thickness
- Develop and validate ALD reaction mechanisms

---

## Process Optimization Goal

A key objective is to reduce precursor waste by minimizing gas that passes through the reactor without reacting at the surface, while still achieving complete substrate coverage.

The transient PSR model with multiple inlets is employed to set up and run an ALD process simulation.
Since the ALD process runs in cycles, the inlets of different gas compositions will be turned ON and OFF in terms.
This is achieved by assigning different flow-rate profiles to the inlets. The inlet flow rates can be plotted to visually confirm that only one inlet is ON at any given moments.

The reaction mechanism is **alumina ALD** from *trimethylaluminum (TMA)* and *ozone*. This mechanism is deliberately simplistic *for illustration purposes only*
and not used as a source of kinetic data for this process. Detail information about this alumina ALD mechanism is given in Section 5.4.4 of the **Chemkin Tutorial** manual.

---

## Result Visualization

Typical results from an ALD simulation include the time profiles of
- the mole fractions of the gas reagents
- the site fractions of the surface species
- the linear deposition rate

<div align="center">
  <img src="images/plot_trans_PSR_ALD.png" alt="0-D ALD results" width="600">
</div>

---

## References and Additional Resources

- Detailed documentation of the **Atomic Layer Deposition** is available on the *Ansys Product Help* website.
- The 1-D **Transient Stagnation Flow Reactor** is also applied to simulate the same ALD process, see Section 5.2.1.2.2 of the **Chemkin Tutorial** manual for more information.