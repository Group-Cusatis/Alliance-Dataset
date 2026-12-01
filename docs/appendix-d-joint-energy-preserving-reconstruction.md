# Appendix D Joint Energy Preserving Reconstruction

[Back to the simulation description](../SIMULATION_DETAILS.md)

The EP-J method reconstructs a pair of symmetric cell-level strain and stress tensors from the LDPM facet quantities. Both tensors are represented as six-component vectors using the $\sqrt{2}$-scaled shear convention, so their vector inner product equals the tensor contraction $\boldsymbol{\sigma}:\boldsymbol{\varepsilon}$.

For each cell, let $\mathbf{P}_k$ denote the projection matrix associated with facet contribution $k$, and let $w_k=A_kh_k$, where $A_k$ is the facet area and $h_k$ is its associated geometric length. The reconstruction matrix and cell volume are

$$
\mathbf{H}=\sum_k w_k\mathbf{P}_k^{T}\mathbf{P}_k,
\qquad
V=\frac{1}{3}\sum_k w_k.
$$

Initial least-squares estimates, $\boldsymbol{\varepsilon}_{\mathrm{LS}}$ and $\boldsymbol{\sigma}_{\mathrm{LS}}$, are obtained by projecting the facet strains and stresses onto the cell tensors. These estimates are then jointly corrected by solving

$$
\min_{\boldsymbol{\varepsilon},\,\boldsymbol{\sigma}}
\left[
(\boldsymbol{\varepsilon}-\boldsymbol{\varepsilon}_{\mathrm{LS}})^T
\mathbf{H}
(\boldsymbol{\varepsilon}-\boldsymbol{\varepsilon}_{\mathrm{LS}})
+
\left(\frac{k_0}{E_0}\right)^2
(\boldsymbol{\sigma}-\boldsymbol{\sigma}_{\mathrm{LS}})^T
\mathbf{H}
(\boldsymbol{\sigma}-\boldsymbol{\sigma}_{\mathrm{LS}})
\right],
$$

subject to

$$
\boldsymbol{\varepsilon}^{T}\boldsymbol{\sigma}
=
\frac{1}{V}\sum_k w_k\,\mathbf{e}_k^{T}\mathbf{t}_k,
$$

where $\mathbf{e}_k$ and $\mathbf{t}_k$ are the facet strain and stress vectors. The constraint preserves the cell-averaged facet stress–strain work measure. The parameter $k_0$ controls the relative weighting of stress and strain corrections; all results in this dataset use $k_0=1$ and $E_0=57.18$ GPa.

The constrained problem is solved numerically using SLSQP with analytical derivatives and multiple feasible starting points. The best converged candidate is retained; a certified global minimum is not claimed.

The total, strain, and dissipated energies reported in the cell-result files are integrated separately from the corresponding facet energy densities. For any of these energy densities, $u_k$, the cell energy is

$$
U=\sum_k\frac{w_k}{3}u_k,
\qquad
u_{\mathrm{cell}}=\frac{U}{V}.
$$

These energies are not calculated by treating the reconstructed stress–strain product as stored energy.
