## Overview
The Chemistry Set is a core component in PyChemkin, responsible for managing all reaction mechanism data required for chemical kinetics simulations. It ensures that the necessary mechanism files are properly loaded, validated, and prepared before any reactor calculations can be executed.

## Required Mechanism Data
Before initiating a simulation, PyChemkin must preprocess a consistent collection of mechanism inputs, which may include:

- Gas‑phase reaction mechanism file
- Thermodynamic data file
- Optional surface mechanism file
- Optional transport property file

Once preprocessing is completed without errors, the Chemistry Set becomes active and available for use in simulations.

## Multiple Chemistry Sets
PyChemkin allows multiple Chemistry Sets to exist within the same project environment. While only one can be active at a time, users may activate an alternative Chemistry Set at any stage. This design provides flexibility for:

- Comparing different reaction mechanisms
- Performing mechanism reduction studies
- Conducting optimization tasks
- Evaluating sensitivity to alternative datasets

## Workflow Integration
Reactive simulation workflows in PyChemkin—whether involving batch reactors, PSRs, PFRs, or flame models—all depend on the currently active Chemistry Set. By switching active sets, users can rapidly iterate through different mechanisms while maintaining a consistent simulation script.

<div align="center">
  <img src="images/chemistry_set.png" alt="Chemistry set" width="600">
</div>