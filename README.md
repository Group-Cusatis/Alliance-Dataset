# Original Mesh

Original mesh files for fifth, half, and unnotched cases at sizes 50, 100, and 200.
Each case contains mesh1 through mesh6, with the original filenames and contents preserved.

Data are stored under `Original Mesh/<case>_<size>/mesh<number>/`.
Large `.dat`, `.npy`, and `.vtk` files are stored using Git LFS.

## Download

Install Git LFS, then run:

```sh
git lfs install
git clone https://github.com/Group-Cusatis/Stress-Strain-data.git
```

## Simulation Results

Results for fifth, half, and unnotched cases at sizes 50, 100, and 200, meshes 1 through 6.

Paths follow `Simulation Results/<case><size>/mesh<number>/`, with the contents of each original `results` directory placed directly inside. Directories named `old` are excluded. Result files use Git LFS.

## Simulation Documentation

See [Simulation Procedure and Data Organization](SIMULATION_DETAILS.md) for geometry, material variability, loading, time stepping, reconstruction, and data organization. Detailed tables and the reconstruction formulation are provided separately:

- [Appendix A — LDPM material parameters](docs/appendix-a-material-parameters.md)
- [Appendix B — Saved cell-result steps and times](docs/appendix-b-snapshot-schedule.md)
- [Appendix C — Cell-result column definitions](docs/appendix-c-cell-result-columns.md)
- [Appendix D — Joint energy-preserving reconstruction](docs/appendix-d-joint-energy-preserving-reconstruction.md)
