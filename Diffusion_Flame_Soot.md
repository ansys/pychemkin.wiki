# Chemkin soot model in diffusion flames

## Overview

Chemkin can model soot formation and evolution in chemically reactive flows by coupling gas-phase chemistry, particle-size statistics, and heterogeneous surface chemistry. In a diffusion flame, this capability can be used to predict the spatial development of soot volume fraction and to analyze the particle size distribution at selected locations in the flame.

The model has three principal parts:

- A gas-phase mechanism that forms soot precursors, including polycyclic aromatic hydrocarbons (PAHs).
- A particle-tracking model that evolves moments or sections of the soot particle size/class distribution.
- A surface mechanism that describes particle inception, mass growth, oxidation, adsorption, desorption, and surface restructuring.

The particle is represented as a dispersed condensed-phase bulk species, `C(B)`. Its total mass, surface area, and average size are obtained from moments of the particle population. Surface species compete for sites on the particle, so the surface state controls how readily the particles grow or are oxidized. This formulation also permits the particle temperature to differ from the surrounding gas when the reactor model provides that information.

> **Note:** PyChemkin does not run the Chemkin Particle Tracking Module (PTM) through its Python API. The workflow described here uses PyChemkin to import and analyze XML solution data produced by a Chemkin soot calculation.

## Model formulation

### Particle inception

The documented soot mechanism uses homogeneous nucleation of pyrene (`A4`) into soot nuclei. A representative inception reaction is:

```text
A4 + A4 => 32 C(B) + 20 H(se) + 28.72 (se)
```

Here, `C(B)` is the soot bulk species, `H(se)` is a surface-bound hydrogen site, and `(se)` is an available surface site. The coefficient `32` defines the minimum soot class used by this mechanism, while the surface products define the initial coverage of the nucleus. The particle-tracking framework can support multiple inception reactions, although the documented mechanism uses the pyrene-dimer pathway.

### Particle growth and oxidation

All particle-gas interactions are expressed as surface reactions. Reactions that produce net `C(B)` increase particle mass and shift the size distribution toward larger particles. Reactions that consume `C(B)` oxidize or otherwise reduce the particle population. The mechanism can include:

- H-abstraction-C2H2-addition (HACA) growth.
- Deposition of PAHs such as benzene, phenylacetylene, naphthalene, phenanthrene, and pyrene.
- Adsorption and desorption of gas species.
- Oxidation and other bulk-species consumption.
- Thermal restructuring of the particle surface.

Because these rates scale with the available particle surface area, soot mass growth and oxidation vanish where no particles are present. Surface coverage also provides a statistical description of the average reactivity of a local particle population. For example, a reduction in surface hydrogen coverage can be used as an indicator of thermal aging, although a different indicator may be needed in oxygen-rich environments.

### Method of moments

The model solves transport equations for moments of the particle-size/class distribution instead of tracking every particle. This is computationally efficient and directly supplies population properties such as number density, total mass or volume fraction, and average size. The moments do not uniquely define the complete distribution, so a distribution shape must be assumed when a full particle size distribution is required.

The example workflow assumes a lognormal distribution and reconstructs it from the zeroth, first, and second moments. Consequently, the reconstructed curve is an interpretation of the stored moments, not a directly resolved particle-by-particle distribution.

## Diffusion-flame quantities

For an opposed-flow diffusion flame, the independent coordinate is typically distance between the fuel and oxidizer nozzles. The most useful profiles for soot analysis include:

- `Particle_volume_fraction`: The local soot volume fraction. Its profile
    identifies where soot is formed, transported, and consumed in the flame.

- `A4`: The gas-phase pyrene precursor used by the documented inception
    mechanism. Comparing this profile with soot volume fraction helps relate
    precursor consumption to particle inception and growth.

- `0th_moment_of_particle_size_distribution`: A population-count moment used
    in reconstructing the particle distribution.

- `1st_moment_of_particle_size_distribution` and
    `2nd_moment_of_particle_size_distribution`: Additional size moments used
    with the zeroth moment to estimate the local distribution under the
    lognormal assumption.

The volume-fraction profile is the primary prediction for soot loading. The particle-size reconstruction adds information about how the population changes with position, for example between an early inception region and a downstream growth or oxidation region. Use the precursor profile and the size moments together when interpreting a peak: a high volume fraction can result from fewer larger particles or from many smaller particles.

## PyChemkin post-processing workflow

The example `examples/post_process/post_process_flame_solution.py` demonstrates the following workflow:

1. Create a `ChemkinSolutionImporter` and point it to the XML solution archive.
2. Import and process the solution into solution groups.
3. Read the distance coordinate and the soot volume fraction and precursor profiles.
4. Extract the three particle-size moments at selected flame locations.
5. Configure `PDF` with the soot material properties and reconstruct a lognormal distribution.

The essential extraction pattern is:

```python
group = ck_solution.get_group_object(solution_groups[0])
distance = group.get_variable_array("Distance").to_numpy(
    dtype=float, copy=False
)
volume_fraction = group.get_variable_array(
    "Particle_volume_fraction"
).to_numpy(dtype=float, copy=False)
pyrene = group.get_variable_array("A4").to_numpy(
    dtype=float, copy=False
)
```

The example reconstructs distributions at `1.2`, `1.3`, and `1.4 cm` using:

```python
soot_pdf = PDF(core_wt=12.0, bulk_density=1.8)
soot_pdf.set_moments(m0, m1, m2, class_min=32.0)
diameter, number_density = soot_pdf.get_lognormal_pdf(
    samples=1000, limit=0.001, mode="volume"
)
```

The values in this example correspond to a carbon core unit of `12 g/mol`, a soot bulk density of `1.8 g/cm3`, and a minimum inception class of `32`. They must be consistent with the mechanism and solution being analyzed. The returned size coordinate is converted to primary-particle volume in `micron3` by the example, and the plotted ordinate is number density in `1/cm3`.

<div align="center">
  <img src="images/plot_diffusion_flame_soot.png" alt="diffusion flame soot results" width="600">
</div>

## Interpreting and validating results

When using the model for a new diffusion flame, check the following items:

- Confirm that the XML solution contains the requested variable names and units. Variable labels and units can be queried from the solution group.
- Confirm that the gas mechanism contains the intended PAH precursor chemistry and that the surface mechanism contains the intended inception, growth, and oxidation reactions.
- Keep the inception class, core molecular mass, and bulk density used for post-processing consistent with the particle definition in the mechanism.
- Sample locations from the actual distance array rather than assuming that a requested coordinate is an exact solution point.
- Compare predicted volume fraction and size statistics with measurements or published correlations for the same pressure, strain rate, fuel, oxidizer, and boundary conditions.
- Use rate-of-production and sensitivity analyses to determine whether a volume-fraction trend is controlled by precursor formation, nucleation, surface growth, PAH deposition, or oxidation.

The soot model is sensitive to the gas-phase precursor mechanism, surface rate parameters, particle properties, transport assumptions, and the assumed distribution shape. Agreement in soot volume fraction alone does not establish that the predicted particle number or size distribution is correct.

## Related example

See `examples/post_process/post_process_flame_solution.py` for the complete post-processing script and the XML solution data used to generate the profiles and reconstructed distributions.
