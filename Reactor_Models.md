## Overview
Reactor models in PyChemkin represent computational modules that simulate the evolution of chemically reacting systems under defined initial conditions. Each reactor acts as a transformation engine that converts one or more input Mixtures into a resulting state—or a trajectory of states—based on the governing physics and chemical kinetics. PyChemkin adopts a “black‑box” treatment of reactors, where users supply initial Mixture or Stream conditions and retrieve the calculated outputs as Mixtures or Streams.

<div align="center">
  <img src="images/mixture_concept.png" alt="Mixture concept" width="500">
</div>

## Reactor Model Categories
PyChemkin supports a range of Chemkin‑compatible reactor models commonly used for combustion, kinetics studies, and mechanism validation. These models are grouped into two primary categories.

## Idealized Reactor Models
These models represent spatially simplified reactors useful for fundamental kinetics studies, ignition delay predictions, sensitivity analysis, and parametric sweeps. PyChemkin provides access to the following idealized configurations:

- 0‑D closed homogeneous reactor*
- 0‑D single‑ and multi‑zone HCCI engine models
- 0‑D SI engine model
- Plug Flow Reactor (PFR)*
- Perfectly Stirred Reactor (PSR)*
- Transient Perfectly Stirred Reactor (Trans PSR)*
- Shock tube models
- ZND detonation wave model
- PSR network model

These models are widely used to study ignition behavior, reaction pathways, emissions formation, and overall mechanism performance.

## 1‑D Flame Models
For simulations requiring spatial resolution of flame structure, transport, and flame speed, PyChemkin includes access to the following one‑dimensional Chemkin flame models:

- Premixed flame speed model
- Burner‑stabilized premixed flame model
- Opposed‑flow flame model

These models support detailed flame structure analysis, laminar flame speed evaluation, and mechanism benchmarking.

## Surface Chemistry Support
Models marked with an asterisk (*) include integrated support for surface reactions, enabling simulations of heterogeneous catalysis, surface‑mediated combustion, and related processes.