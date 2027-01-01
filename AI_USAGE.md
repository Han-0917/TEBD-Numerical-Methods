# Use of AI tools

This file describes how Claude (Anthropic) was used for the notebook `TEBD_final_v2.ipynb`.

## Written without AI assistance

- MPS toy code: from TP2, adapted by us
- Two-site gate update with truncation (`tebd_update_bond`)
- Model with interaction and on-site fields (`InteractingModel`), random and Aubry-André fields
- Observables (staggered magnetization, entanglement entropy)
- Original versions of the TEBD time evolution (first and second order Trotter) and of the exact diagonalisation (ED), in `TEBD.ipynb`

## Written or modified with Claude

**Implementation (section 1)**

- `time_evolution`: extended our version with measurements at selected time steps, merging of neighbouring half steps (helper function `apply_gates`) and the bond dimension of the middle bond
- `heisenberg_ed` and `exact_evolution`: extended our version with $J_z$, on-site fields and a single diagonalisation for all times
- Check of TEBD against ED (section 1.6), docstring of `InteractingModel`

**Simulations (section 2)**

- Saving the runs, skipping existing runs and running them in parallel (`run_and_save`, `run_all`)

**Plots (section 3)**

- Loading the saved runs, averages and errors, all plotting functions

**Other**

- Code review: Claude pointed out that the truncation threshold (`max_weight = 1e-6`) was too large for long times, and an error in the time step of one of our earlier second-order Trotter functions
- Discussion of parameters, run times and the interpretation of the results

The choice of the physical questions, the models and the final parameters is ours.
