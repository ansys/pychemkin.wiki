## Workflow Consistency with Ansys Chemkin
The overall process for setting up and running reactor simulations in PyChemkin aligns closely with the established workflow of Ansys Chemkin. Users define initial mixture conditions, select a reactor model, configure operational parameters, and execute the simulation to obtain species evolution, thermodynamic properties, and other relevant outputs.

Unlike the Ansys Chemkin graphical environment, PyChemkin does not display a visual reactor layout. Instead, all configuration steps are performed through Python objects and scripts. For experienced Chemkin users, this difference represents only a minor adjustment, as the underlying methodologies, concepts, and data structures remain consistent and intuitive.

<div align="center">
  <img src="images/workflow.png" alt="Simulation workflow" width="600">
</div>

## Examples
PyChemkin offers a collection of <a href="https://chemkin.docs.pyansys.com/version/stable/examples/index.html">online examples</a> designed to help users quickly understand and apply its simulation capabilities. These examples demonstrate how to construct mixtures, configure reactor models, and perform post‑processing within Python. All examples can be downloaded from <a href="https://github.com/ansys/pychemkin/tree/main/examples">here</a>.

## Types of Example Applications
### Fundamental Tasks
PyChemkin’s introductory examples focus on basic operations frequently required in chemical kinetics simulations, including:

- Evaluating thermodynamic and transport properties of mixtures
- Computing adiabatic flame temperatures for specified fuel–oxidizer combinations

These examples are ideal for users new to PyChemkin or for validating mechanism files before running more complex simulations.

### Advanced Applications
More sophisticated examples showcase PyChemkin’s ability to support in‑depth analysis and automation in research workflows. These include:

- Performing brute‑force or parameter‑based sensitivity analyses
- Exploring ignition delay behavior under various operating conditions
- Optimizing engine operating parameters using customizable simulation sequences

These advanced examples help users leverage PyChemkin for mechanistic exploration, performance prediction, and optimization studies.
