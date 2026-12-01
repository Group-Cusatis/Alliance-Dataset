# Simulation Procedure and Data Organization

This dataset contains Lattice Discrete Particle Model (LDPM) simulations of concrete specimens subjected to three-point bending. Nine cases combine three specimen heights with three notch configurations. Each case includes six mesh realizations, giving 54 simulations in total.

## Specimen Geometry and Meshes

The specimen height, $D$, is 50, 100, or 200 mm. The specimen length is $3.5D$, the width is fixed at 50 mm, and the support span is $2.5D$. Three specimen families are considered: `fifth`, with a notch depth of $0.2D$; `half`, with a notch depth of $0.5D$; and `unnotched`, without a notch. The nominal notch width is 2 mm for the notched specimens.

The minimum and maximum particle diameters are 5 and 10 mm, respectively. Each case contains six mesh realizations, labeled `mesh1` through `mesh6`.

## Material Model and Simulation Procedure

The LDPM material parameters are listed in [Appendix A, Table A1](docs/appendix-a-material-parameters.md). The same nominal parameter set is used throughout the dataset.

Spatial variability is introduced through two correlated random multiplier fields applied to material strengths and fracture energies. The fields are evaluated at facet centers using EOLE, with a nominal coefficient of variation of 14%, a correlation length of 40 mm, and a cross-correlation coefficient of 0.8.

The simulations are performed in OAS under displacement-controlled loading at the top midspan, using rigid loading and support plates. The prescribed vertical displacement increases linearly from zero to −0.2 mm over a loading-time interval of 0.5 s. The steady-state nonlinear solver uses PardisoLDLT, a convergence tolerance of $5\times10^{-4}$, and a maximum of 150 iterations per step.

Each simulation contains **1,000 loading steps**, with a fixed time increment of **Δt = 0.0005 s**. Both `LD.out` and `solver.out` contain records for all 1,000 steps, covering times from 0.0005 to 0.5 s. Convergence flags and error measures are recorded in `solver.out` for each step.

## Cell Stress and Strain Reconstruction

Facet-level outputs are converted into cell-level stress and strain tensors using a joint energy-preserving reconstruction method, labeled **EP-J**, with $k_0=1$. The method adjusts both tensors to preserve the cell-averaged stress–strain work measure while remaining close to their least-squares estimates. The formulation is summarized in [Appendix D](docs/appendix-d-joint-energy-preserving-reconstruction.md).

Each simulation includes **100 cell-result snapshots**, saved at selected steps using the same nonuniform sampling schedule across all 54 simulations. The complete list of saved steps and corresponding times is provided in [Appendix B, Table B1](docs/appendix-b-snapshot-schedule.md).

Each snapshot contains one row per cell, including its identifier, six strain components, six stress components, total, strain, and dissipated energies, the corresponding energy densities, and cell volume. Shear components follow the $\sqrt{2}$-scaled tensor convention. The complete column definitions and units are provided in [Appendix C, Table C1](docs/appendix-c-cell-result-columns.md).

The file header identifies the loading time, solver step, reconstruction method, and column names. Filenames encode the solver step; for example, `cell_results_00006.txt` corresponds to step 6 at 0.003 s.

## Repository Organization

The repository contains two main data directories:

- **[Original Mesh](Original%20Mesh/)** stores the original mesh exports, visualization files, mesh-generation parameters, and cell geometry data.
- **[Simulation Results](Simulation%20Results/)** stores the global simulation histories and reconstructed cell results.

Original mesh paths follow `Original Mesh/<family>_<size>/mesh<number>/`, whereas simulation-result paths follow `Simulation Results/<family><size>/mesh<number>/`. For example, `Original Mesh/half_50/mesh1/` corresponds to `Simulation Results/half50/mesh1/`.

Each simulation-result directory contains:

- **`LD.out`** — global load, displacement, available displacement gauges, and energy histories for all 1,000 steps.
- **`solver.out`** — iteration counts, restarts, error measures, convergence flags, and elapsed time for all 1,000 steps.
- **`cell_results/`** — 100 snapshots of reconstructed cell stress, strain, energy, and volume data.

Only `mesh1` through `mesh6` are included, and subdirectories named `old` are excluded. The simulation-results collection contains **5,508 files**: 54 `LD.out` files, 54 `solver.out` files, and 5,400 cell-result snapshots.

Large mesh files and simulation-result files are stored using Git LFS, which is required to download their full contents.

## Appendices

- [Appendix A — LDPM material parameters](docs/appendix-a-material-parameters.md)
- [Appendix B — Saved cell-result steps and times](docs/appendix-b-snapshot-schedule.md)
- [Appendix C — Cell-result column definitions](docs/appendix-c-cell-result-columns.md)
- [Appendix D — Joint energy-preserving reconstruction](docs/appendix-d-joint-energy-preserving-reconstruction.md)
