# TEBD-Numerical-Methods

Final project: Time-Evolving Block Decimation (TEBD) for quantum spin chains.

Authors: Han Zhao and Katharina Gudat

We implement TEBD on top of the MPS toy code from TP2, benchmark it, and use it to compare the dynamics of an XXZ chain in a random field and in a quasi-periodic Aubry-André field after a quench from the Néel state:

$$H = J_\perp \sum_i (S_i^x S_{i+1}^x + S_i^y S_{i+1}^y) + J_z \sum_i S_i^z S_{i+1}^z + \sum_i h_i S_i^z$$

- random field: $h_i$ uniform in $[-\eta, \eta]$
- Aubry-André field: $h_i = \eta \cos(2\pi\alpha i + \varphi)$ with $\alpha = (\sqrt{5}-1)/2$, averaged over the phase $\varphi$

## Structure

| File or folder | Content |
|---|---|
| `1_benchmarks.ipynb` | TEBD implementation, comparison with TeNPy and with the exact solution of the XX chain, Trotter and truncation errors, ground state with imaginary-time TEBD compared with DMRG |
| `2_simulations.ipynb` | Final implementation (TEBD with precomputed gates, exact diagonalisation), check of TEBD against ED, simulations saved in `results/` |
| `3_plots.ipynb` | Reads `results/` and makes the figures of the quench: entanglement growth, staggered magnetization, phase diagram |
| `results/` | Saved simulations, one file for every field realisation |
| `figures/` | Figures |
| `archive/` | Earlier work, not needed to reproduce the figures: first version of the code with the first Néel quenches (`TEBD.ipynb`), notes and preliminary figures |
| `AI_USAGE.md` | How AI tools were used |

## How to run

```
pip install -r requirements.txt
```

Start the notebooks from the main folder, because the paths to `results/` and `figures/` are relative to it. Every notebook can be run on its own.

- **Only the figures:** run `3_plots.ipynb`. The saved simulations are enough, nothing has to be computed. The parameters are chosen in section 2 of the notebook.
- **New simulations:** in `2_simulations.ipynb`, choose the parameters and set the corresponding switch `run_...` at the beginning of section 2 to `True`. Runs that already exist are skipped, so a simulation can be interrupted and restarted. With `False`, the notebook only prints how many runs are missing.

## Saved simulations

```
results/<field>/Neel_state/L.._W.._Jz.._T.._dt.._max-weight../run_<seed or phi>.npz    TEBD
results/<field>/Neel_state_ED/L.._W.._Jz.._T../run_<seed or phi>.npz                   exact diagonalisation
```

- `<field>` is `random_field` or `audry_field` (Aubry-André; the spelling is kept because the code uses it).
- `W` is the field strength, called $\eta$ in the figures and in the report. `L` is the number of sites, `T` the final time, `dt` the time step and `max-weight` the maximum discarded weight per gate. Energies are in units of $J_\perp$ and times in units of $\hbar/J_\perp$.
- Every file contains the half-chain entanglement entropy (`half_chain_ent`) and the staggered magnetization (`staggered_mag`), and for TEBD also the bond dimension (`max_bond`). Newer files also contain the measurement times (`times`) and, for TEBD, the bond dimension of the middle bond (`mid_bond`).
- `random_field/random_state` and `random_field/stationary_ms` are earlier tests (random initial state, time-averaged magnetization) that the notebooks do not use.
