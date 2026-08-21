# Optimal Operating Parameter Determination for an SI Engine

## Overview

Identifying optimal operating parameters is a central task in research and development activities, particularly in the optimization of combustion systems. In applications involving **PyChemkin**, common optimization targets include:

- Chemical reaction mechanism parameters (e.g., rate constants)
- Fuel surrogate blend compositions
- Process and reactor operating conditions

This project demonstrates an integrated workflow that combines **PyChemkin** with **pymoo**, a Python-based multi-objective optimization framework, to identify optimal operating parameters for a spark-ignition (SI) engine.

---

## Optimization Objectives

The primary goal is to determine the optimal combination of:

- **Start of Combustion (SOC) timing**
- **Exhaust Gas Recirculation (EGR) ratio**

such that the engine achieves:

- **Maximum power output** [objective]
- **Minimal nitric oxide (NO) emissions** [objective]
- **Zero engine knock occurrences** [constraint]

---

## Performance Metrics

The optimization process evaluates engine performance using the following metrics:

### Engine Power Output
- Measured by the **Indicated Mean Effective Pressure (IMEP)**
- Calculated over the crank-angle window between:
  - Intake Valve Close (IVC)
  - Exhaust Valve Open (EVO)

### NO Emissions
- Quantified by the **cylinder-averaged peak NO mass fraction**
- Evaluated over the same IVC–EVO interval

### Engine Knock Constraint
- Engine knock is defined as **auto-ignition of the end-gas**, which corresponds to the unburned gas mixture in the combustion chamber.
- Knock intensity is represented by the **peak total thermicity of the end-gas**.
- If the peak thermicity exceeds a predefined threshold:
  - The operating condition is classified as knocking
  - The corresponding solution is discarded from the optimization space

---

## Optimization Methodology

- The **NSGA-II (Non-dominated Sorting Genetic Algorithm II)** is employed to perform the multi-objective optimization.
- The algorithm explores the SOC–EGR design space while enforcing the **no-knock constraint**.
- A **decision-making method** available in the *pymoo* package is applied to select the best compromise solution from the Pareto-optimal set.

---

## Results Visualization

To analyze the optimization results:

- Objective metrics are plotted in the **objective space** with the **Pareto frontier** approximated by the "best" solutions
- Operating parameters of the "best" solutions are visualized in the **design space**
- The selected optimal solution can be clearly identified by the markings on both plots
- **Correlation** between the operating parameter and the objective can be visualized

<div align="center">
  <img src="images/SI_opt_obj_space.png" alt="Objective space" width="600">

  <img src="images/SI_opt_designspace.png" alt="Design Space" width="600">

  <img src="images/plot_SI_engine_optimization_correlation2.png" alt="Correlation" width="600">
</div>

---

## References and Additional Resources

- Detailed documentation of the **Chemkin 0-D SI engine model** is available on the *Ansys Product Help* website
- Additional information on multi-objective optimization techniques and tools can be found at **https://pymoo.org**
