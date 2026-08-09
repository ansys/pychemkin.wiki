# Mixture and Stream Objects in PyChemkin

## Overview
**Mixture** and **Stream** are the central data objects in PyChemkin, used to represent and manipulate gas‑phase conditions within simulations.

- A **Mixture** describes the thermodynamic and compositional state of a gas mixture, including:
  - pressure
  - temperature
  - species mass or mole fractions

- A **Stream** extends the Mixture concept by adding a **flow‑rate** attribute, making it suitable for open‑system reactor models.

Closed‑system reactors operate on Mixtures, while open‑system reactors use Streams. Most PyChemkin workflows consist of creating, modifying, and transforming these objects.

---

## Capabilities
Mixture/Stream objects include a wide set of utilities for:

- computing mixture properties  
  (e.g., mean molar weight, density, enthalpy, viscosity)
- evaluating reaction rates under specified conditions
- merging or combining mixtures
- computing equilibrium states subject to constraints

<div align="center">
  <img src="images/mixture_stream.png" alt="Mixture features" width="600">
</div>

Running a PyChemkin simulation can be viewed as executing a structured sequence of Mixture/Stream transformations that evolve initial conditions into final results (also represented by Mixtures or Streams).

<div align="center">
  <img src="images/mixture_concept.png" alt="Mixture concept" width="600">
</div>

---

## Creating Mixtures and Streams
A Mixture or Stream is instantiated by associating it with a **Chemistry Set**, which supplies all chemical and thermodynamic data from the reaction mechanism. Before use, the object must be assigned:

- pressure  
- temperature  
- species composition  

---

## Defining Species Composition
PyChemkin supports multiple approaches for specifying species composition:

1. Full fraction array:
> Create a NumPy array whose length matches the number of species in the mechanism. Assign fraction values based on species indices provided in the Chemistry Set.

2. Composition recipe list:
> A list of (species, fraction) tuples can be supplied, eliminating the need to reference species by index:

> ```python
> [("O2", 0.21), ("N2", 0.79)]
> ```

For combustion applications, PyChemkin can also construct fuel‑oxidizer mixtures using an equivalence ratio, provided the individual fuel and oxidizer Mixtures/Streams have already been defined.

<div align="center">
  <img src="images/create_operation.png" alt="Ways to set Mixture composition" width="300">
</div>