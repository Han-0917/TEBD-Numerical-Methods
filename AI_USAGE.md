# Use of AI tools

This file describes how Claude (Anthropic) was used for the notebooks `2_simulations.ipynb` and `3_plots.ipynb` and for the organisation of this repository.

## Written without AI assistance

- MPS toy code: from TP2, adapted by us
- Two-site gate update with truncation (`tebd_update_bond`)
- Model with interaction and on-site fields (`InteractingModel`), random and Aubry-André fields
- Observables (staggered magnetization, entanglement entropy)
- Original versions of the TEBD time evolution (first and second order Trotter) and of the exact diagonalisation (ED), in `archive/TEBD.ipynb`
- Original saving procedure without parallel runs

## Written or modified with Claude

**Implementation (`2_simulations.ipynb`, section 1)**

- `time_evolution`: extended our version with measurements at selected time steps, merging of neighbouring half steps (helper function `apply_gates`) and the bond dimension of the middle bond
- `heisenberg_ed` and `exact_evolution`: extended our version with $J_z$, on-site fields and a single diagonalisation for all times

**Simulations (`2_simulations.ipynb`, section 2)**

- Running runs in parallel (`run_and_save`, `run_all`) with joblib

**Plots (`3_plots.ipynb`)**

- Loading the saved runs, averages and errors, all plotting functions

**Other**

- Clean-up of the repository: file names and folders, `README.md`, `requirements.txt`
- Code review: Claude pointed out an error in the time step of one of our earlier second-order Trotter functions
- Discussion of parameters, run times and the interpretation of the results

The choice of the physical questions, the models and the final parameters is ours.
