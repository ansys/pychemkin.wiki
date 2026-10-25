# Chemkin 0-D Direct-Injection (DI) Engine Model

> **Availability:** The 0-D DI engine model is part of Ansys Chemkin only.[^pychemkin]

## Contents

- [Overview](#overview)
- [Key advantages](#key-advantages)
- [How the model works](#how-the-model-works)
- [Major sub-models](#major-sub-models)
- [Typical applications](#typical-applications)
- [Setting up a DI engine simulation](#setting-up-a-di-engine-simulation)
- [Practical tips](#practical-tips)
- [Further reading](#further-reading)

---

## Overview

The Chemkin Direct-Injection (DI) engine model is a **zero-dimensional (0-D) spray-combustion model**. It uses detailed gas-phase reaction chemistry to predict auto-ignition timing, heat release, and pollutant formation in direct-injection engines.

The model gives fast, reliable answers during the exploration phase of DI engine development, when many design options and operating points have to be screened. It is much faster than a full 3-D CFD simulation, but it still represents the spray and the fuel chemistry in enough detail to capture the trends that matter.

## Key advantages

| Feature | Benefit |
|---|---|
| **Detailed gas-phase combustion chemistry** | More accurate prediction of auto-ignition timing, heat release rate, and emissions than empirical combustion models. |
| **Multi-component liquid fuel** | Supports a wide range of fuel surrogates, from single-component n-heptane to multi-component blends. |
| **Multiple injections** | Each injection event is set up separately, so custom injection strategies (pilot, main, post) can be modeled. |

## How the model works

The spray-combustion model is a collection of **phenomenological sub-models**. Together they follow the sequence of physical processes in a direct-injection engine: liquid injection, jet break-up, liquid fuel vaporization, mixing of fuel vapor with air, and finally auto-ignition and combustion.

The Chemkin 0-D DI engine model largely follows **HIDECS** (Hiroshima University Diesel Engine Combustion Simulation), the spray-combustion model developed by Hiroyasu and co-workers at the University of Hiroshima, with some modifications to the sub-models.

![Chemkin 0-D DI engine model: combustion chamber, model components, and spray parcel life cycle](images/di_engine_model.png)

*Figure 1. The DI engine combustion chamber (left) is represented by an injector, a set of spray parcels, and a single air zone (center). Each spray parcel goes through its own life cycle (right): liquid injection, jet break-up and vaporization, mixing with entrained air, auto-ignition, then premixed and diffusion combustion.*

### Spray parcels and the air zone

The cylinder contents are split into two kinds of zones:

- **Spray parcels.** After injection, the liquid spray is divided into concentric cones in the radial direction (around the nozzle centerline) and into chunks along the injection direction. Each parcel travels at its own speed, heats up, vaporizes, entrains air, and ignites according to the detailed chemistry. Parcels at the edge of the spray break up earlier and meet hotter air than parcels near the spray axis, which is why this discretization improves accuracy.
- **Air zone.** The rest of the cylinder gas is treated as a single, well-stirred air zone. It supplies air to the parcels through entrainment, and it carries the wall heat loss.

![Multi-package spray discretization](images/multi_package_spray_3d.png)

*Figure 2. Cutaway of a discretized spray. The spray is divided into packages (parcels) along the injection axis and in the radial direction. Large, dense droplets sit near the nozzle and spray axis, while smaller, sparse droplets are found downstream and at the periphery.*

All parcels share a uniform cylinder pressure, and the total cylinder volume is conserved. The droplet variables and the gas-phase variables of every parcel are solved together as one coupled system, with no operator splitting or sub-cycling.

## Major sub-models

All sub-models are phenomenological. Because of this, they do not work perfectly under every condition, and some calibration of model parameters is generally needed.

| Sub-model | What it does |
|---|---|
| **In-nozzle flow** | Determines the state of the liquid jet at the nozzle exit, such as the pressure drop across the nozzle and the jet velocity. It uses the same nozzle flow model as Ansys Forte. |
| **Solid-cone liquid spray** | Describes the spray as a solid cone. It estimates the liquid jet break-up time (shorter for parcels at the spray edge), the initial droplet size (Sauter mean diameter) after break-up, and the spray-tip penetration of each parcel. |
| **Air entrainment** | Computes how fast air from the air zone is drawn into each parcel, based on the assumption that the spray momentum is conserved. As a parcel slows down, it entrains more air. |
| **Spray parcel back-mixing** | Represents the average effect of parcel-to-parcel interactions. Instead of pairing parcels directly, each parcel leaks part of its gas mixture to the well-stirred air zone, and those species are then redistributed to all parcels through entrainment. This matters most when there are multiple injections. |
| **Fuel vaporization** | Computes the vaporization rate of each liquid component from the droplet surface into the surrounding gas, so multi-component liquid fuels are supported. |
| **Wall impingement** | Accounts for spray parcels that reach the cylinder wall. |

### Liquid fuel properties

Each liquid fuel species needs a full set of liquid properties: critical temperature, vapor pressure, heat of vaporization, density, specific heat, viscosity, thermal conductivity, and surface tension. These are supplied as special tags placed before the gas-phase thermodynamic data of the matching vapor species. Properties for commonly used fuel species come in the fuel library data file `fuel_library.inp`, which must be included in the chemistry set of any DI engine simulation. New liquid species can be added to that file.

## Typical applications

- **Performance and emissions trends.** Predict how engine performance and emissions change with operating conditions, such as engine operating parameters and fuel composition.
- **Injection optimization.** Explore injection timing, injection profile, and injected fuel mass.
- **System-level simulation.** Serve as a combustion component in powertrain system-level simulations. For example, Chemkin can provide the in-cylinder combustion for a DI engine in GT-SUITE through the External Cylinder model.

## Setting up a DI engine simulation

The DI engine model is a "balloon" reactor, because liquid fuel mass is added to the cylinder during the cycle. This makes its setup a little different from the other Chemkin engine models:

1. **Engine parameters.** Bore, stroke, connecting rod length, engine speed, compression ratio, start and end crank angles, and the initial gas state at intake valve closure are set up the same way as in the other Chemkin IC engine models.
2. **Injections as inlets.** Each injection event is a separate inlet connected to the DI engine reactor in the Chemkin diagram, and it switches on at its own start of injection. Two injections per cycle means two inlets.
3. **Injector parameters.** For each injector, specify nozzle diameter, discharge coefficient, number of nozzle holes, spray cone angle, start and duration of injection, injected fuel mass, liquid temperature, and liquid fuel composition.
4. **Chemistry set.** Use a gas-phase mechanism for the fuel surrogate, together with thermodynamic data that includes the liquid property tags (see [Liquid fuel properties](#liquid-fuel-properties)).
5. **Wall heat transfer.** Uses the same heat transfer options as the other Chemkin IC engine models.

A ready-to-run sample project, `ic_engine__DI_engine.ckprj`, simulates a Sandia DI diesel engine running in low-temperature combustion mode with an n-heptane surrogate. It is in the Chemkin `samples` directory and is described in the Chemkin Tutorials manual.

## Practical tips

- **Keep the parcel count moderate.** All parcels are solved as one coupled system, so runtime grows quickly with the number of parcels. Keep the total under a few hundred. About 3 to 5 parcels in the radial direction and 5 to 15 along the injection direction is a good starting point.
- **Calibrate once, then vary.** Heat transfer and nozzle/spray parameters are good candidates for calibrating a baseline case. Keep them fixed when you study variations in operating conditions or fuel blends.
- **Late ignition or misfire.** A 0-D model cannot resolve the hot spots near hot walls that start ignition in a real engine. Raising the initial gas temperature slightly is one of the few ways to compensate and advance ignition timing.
- **Heavy fuels.** Increasing the initial gas volume of the spray parcels increases mixing and vaporization, which can help with heavier, higher-boiling-point diesel fuels.

## Further reading

- *Ansys Chemkin Theory Manual*, "Direct-Injection Diesel Engine Simulator" section, for detailed descriptions of the model and each sub-model.
- *Ansys Chemkin Tutorials*, "Direct Injection Diesel Engine Simulation" and "Internal Combustion Engine Simulation in GT-SUITE".
- H. Hiroyasu and T. Kadota, SAE Technical Paper 760129, 1976.
- H. Hiroyasu and T. Kadota, *Bulletin of the JSME* 26:214, 1983.
- D. Jung and D. N. Assanis, SAE Paper 2001-01-1246, 2001.
- Z. Bazari, SAE Technical Paper 920462, 1992.

---

[^pychemkin]: The 0-D DI engine model is available only in Ansys Chemkin. It has not been ported to PyChemkin.
