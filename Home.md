# PyChemkin and Ansys Chemkin

## Overview
<table>
  <tr>
    <td valign="top">
      <b><strong>Ansys Chemkin</strong> is a leading software suite for modeling complex, chemically reacting systems. Extensively validated across a broad range of chemistry applications, it is recognized for its exceptional computational speed and its ability to model idealized reacting flows. These capabilities allow engineers and researchers to obtain critical insights prior to physical or production‑level testing.
      <br><br>
      <b><strong>PyChemkin</string> extends Chemkin functionality into the Python ecosystem, enabling programmatic control, customization, and automation of Chemkin workflows. It provides access to core Chemkin property utilities, reaction rate functions, and commonly used reactor models.
    </td>
    <td align="center" width="250px" valign="middle">
      <img src="images/chemkin_core_logo.png" alt="chemkin logo" width="200"><br>
      <sub><b>Powered by Chemkin</b></sub>
    </td>
  </table>

---

## Supported Reactor Models
PyChemkin offers interfaces to a variety of reactor and flame models, including:

- **Batch reactor model**
- **0‑D HCCI and SI engine models**
- **Perfectly stirred reactor**
- **Plug flow reactor**
- **Premixed flame models**
- **Opposed‑flow flame models**
- **Shock tube (ZND) models**

---

## Enhanced Functionality
PyChemkin facilitates several tasks that are not directly available or are difficult to perform through the Chemkin GUI:

- Calculation of **fuel‑mixture heating values**
- **Brute‑force sensitivity analysis** for derived variables (e.g., ignition delay)
- Allowing the creation of complex models that integrate interactions across different baseline reactor models
- Support for **flexible input/output workflows** for **Python‑based or file‑based communication** with third‑party applications
- **Post‑processing and plotting** of simulation results

---

## PyChemkin Objects
Additionally, PyChemkin introduces several concepts to take advantages of the object-orient nature of the Python framework. These objects are:

- **[[Chemistry Set | Chemistry_Set]]**: A collection of utilities for managing reaction mechanism, evaluating species properties, and querying rate parameters
- **[[Mixture/Stream | Mixture_Stream]]**: A key feature in PyChemkin that represents a gas mixture/stream based on a **Chemistry Set**
- **[[Reactor | Reactor_Models]]**: An instance of a Chemkin reactor model that takes an initial **Mixture/Stream** and turn it into a new **Mixture/Stream** (e.g., the solution) by the given model parameters

---

## Advanced Examples

- **[[Pseudo-chastic SCCI Eninge Model | PSCCI_Engine_Model]]**
- **[[Engine Operating Parameters Optimization | Multi_Objective_Optimization]]**
- **[[Simulating Atomic Layer Deposition Process | Atomic_Layer_Deposition]]**
- **[[Soot Prediction in Diffusion Flame | Diffusion_Flame_Soot]]**

---

## Advanced Ansys Chemkin Reactor Models
Some Chemkin reactor models that are *NOT* ported to PyChemkin:

- **[[Ansys Chemkin 0-D DI Engine Model | Chemkin_0D_DI_Engine_Model]]**

---

## Summary
PyChemkin provides a modern, Pythonic interface to the powerful Chemkin [[simulation framework | Running_Simulation]], enabling enhanced automation, customization, and streamlined integration into scientific and engineering workflows.

---

## Download

The PyChemkin package wheel file can be downloaded directly from the *PyPI* repository: [*ansys-chemkin-core* project page](https://pypi.org/project/ansys-chemkin-core/).
