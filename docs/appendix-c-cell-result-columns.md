# Appendix C Cell Result Column Definitions

[Back to the simulation description](../SIMULATION_DETAILS.md)

Each `cell_results_<step>.txt` file contains two comment-header lines followed by one row per cell. The first header identifies the loading time, step, and reconstruction method (`EP-J, k0 = 1`); the second lists the columns. Cell identifiers are zero-based and refer to the corresponding mesh cell ordering.

**Table C1. Column definitions in each cell-result snapshot.**

| Column | Header | Description | Unit |
|---:|---|---|---|
| 1 | `cell_id` | Cell identifier | — |
| 2 | `e11` | Normal strain $\varepsilon_{11}$ | — |
| 3 | `e22` | Normal strain $\varepsilon_{22}$ | — |
| 4 | `e33` | Normal strain $\varepsilon_{33}$ | — |
| 5 | `sqrt2e12` | Scaled shear strain $\sqrt{2}\varepsilon_{12}$ | — |
| 6 | `sqrt2e13` | Scaled shear strain $\sqrt{2}\varepsilon_{13}$ | — |
| 7 | `sqrt2e23` | Scaled shear strain $\sqrt{2}\varepsilon_{23}$ | — |
| 8 | `s11[Pa]` | Normal stress $\sigma_{11}$ | Pa |
| 9 | `s22[Pa]` | Normal stress $\sigma_{22}$ | Pa |
| 10 | `s33[Pa]` | Normal stress $\sigma_{33}$ | Pa |
| 11 | `sqrt2s12[Pa]` | Scaled shear stress $\sqrt{2}\sigma_{12}$ | Pa |
| 12 | `sqrt2s13[Pa]` | Scaled shear stress $\sqrt{2}\sigma_{13}$ | Pa |
| 13 | `sqrt2s23[Pa]` | Scaled shear stress $\sqrt{2}\sigma_{23}$ | Pa |
| 14 | `total_energy[J]` | Cell total energy | J |
| 15 | `strain_energy[J]` | Cell strain energy | J |
| 16 | `dissipated_energy[J]` | Cell dissipated energy | J |
| 17 | `total_energy_density[J/m^3]` | Total energy divided by cell volume | J/m³ |
| 18 | `strain_energy_density[J/m^3]` | Strain energy divided by cell volume | J/m³ |
| 19 | `dissipated_energy_density[J/m^3]` | Dissipated energy divided by cell volume | J/m³ |
| 20 | `volume[m^3]` | Cell volume | m³ |

The strain and stress vectors use the same $\sqrt{2}$ scaling for shear components, rather than engineering shear strain. See [Appendix D](appendix-d-joint-energy-preserving-reconstruction.md) for the reconstruction and energy integration definitions.
