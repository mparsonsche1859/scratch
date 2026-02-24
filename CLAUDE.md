# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**ORG_OPT** — Optimal control of electric motors using piecewise affine (PWA) flux-current maps. Minimizes motor losses (Joule + core) subject to torque, voltage, and current constraints.

## Running Examples

This is a pure MATLAB project with no build system. Entry points are:

```matlab
setup_project_path()   % Must run first to add all required paths
results = SDP_example();      % SDP solver (fast, approximate)
results = Gurobi_example();   % Gurobi MIQCP solver (requires license)
```

**Requirements:** MATLAB R2020b+, Optimization Toolbox. Solvers: YALMIP + MOSEK/SeDuMi (SDP), or Gurobi 11.0+ (MIQCP).

## Running MATLAB from WSL (Claude's terminal)

MATLAB is not installed in WSL but can be invoked via Windows interop using the R2025b executable. The WSL repo path is accessible to Windows MATLAB via `\\wsl$\Ubuntu\...`.

**General pattern:**
```bash
"/mnt/c/Program Files/MATLAB/R2025b/bin/matlab.exe" -batch \
  "cd('\\\\wsl$\\Ubuntu\\home\\max\\Research\\org_opt'); setup_project_path(); YOUR_COMMAND_HERE"
```

**Run Gurobi example:**
```bash
"/mnt/c/Program Files/MATLAB/R2025b/bin/matlab.exe" -batch \
  "cd('\\\\wsl$\\Ubuntu\\home\\max\\Research\\org_opt'); setup_project_path(); results = Gurobi_example()"
```

**Run SDP example:**
```bash
"/mnt/c/Program Files/MATLAB/R2025b/bin/matlab.exe" -batch \
  "cd('\\\\wsl$\\Ubuntu\\home\\max\\Research\\org_opt'); setup_project_path(); results = SDP_example()"
```

Notes:
- Startup warnings about missing paths are harmless (old MATLAB startup.m references)
- `-batch` mode runs headlessly with no GUI and exits automatically on completion
- Change `R2025b` if a different version is needed

## Architecture

### Dual-Solver Design
Two independent solvers target the same optimization problem:
- **`lib/solvers/gurobi_pwa_solver.m`** — Native MIQCP formulation; uses binary variables to select which PWA region is active. Variables: 6 continuous (currents/fluxes) + 48 binary (region selectors).
- **`lib/solvers/refgen_yalmip_sdp.m`** — SDP relaxation via YALMIP; lifts the bilinear torque constraint into a 4×4 PSD matrix.

### PWA Map
The motor's nonlinear flux-current relationship is approximated as a PWA function over 48 triangular simplices in current space `[Ir, Id, Iq]`. The map is stored as:
- **`data_PWA/tbl_vtx.csv`** — Vertex coordinates
- **`data_PWA/tbl_tes.csv`** — Simplex (tesselation) indices
- **`lib/load_pwa_map.m`** — Loads CSVs and builds MPT3 `Polyhedron` objects with affine maps (`L_arr`, `o_arr` per region)

### Visualization
`visualization/plot_results_tp_w.m` plots grid sweep results from either solver and outputs PDFs. Run after `Gurobi_example()` or `SDP_example()` to generate figures.

### PWA Generation Pipeline
`generate_PWA/PWA_generate_map.m` converts raw FEA measurement data (in `data_confidential/`) into PWA maps. The `generate_PWA/lib/` directory contains ~30 helper functions for convex hull computation, PWA fitting, error metrics, and visualization.

### Optimization Problem
- **Objective:** minimize `i'*R*i + ω²*λ'*G*λ` (Joule + core loss)
- **Constraints:** torque `= i'*J*λ`, voltage `≤ vmax`, current `≤ imax`
- **PWA coupling:** `λ = L_k * i + o_k` for the active region `k`

## Figure Workflow

Figures are generated in `org_opt` and consumed by LaTeX in the `presentations`
and `papers` repos.

### How figures get to a presentation

`plot_results_tp_w` accepts an optional `'out_dir'` parameter. When a
presentation's `figures/` folder is known, pass it directly — no manual copy
needed:

```matlab
plot_results_tp_w(results, 'out_dir', ...
    '/home/max/Research/presentations/Weekly/<name>/latex/figures')
```

`exec.m` already does this conditionally for `exec_comparison_02232026`:
if the presentation's `figures/` directory exists it writes there directly,
otherwise it falls back to `visualization/plot_results_figure/`.

For new presentations, add a similar conditional block in the relevant script.

### Filename convention

Output filenames are prefixed with the solver name (from `results.solver_name`):
- `gurobi_peak_2d.pdf`, `gurobi_peak_3d.pdf`
- `exhaustive_peak_2d.pdf`, `exhaustive_peak_3d.pdf`
- `sdp_peak_2d.pdf`, `sdp_peak_3d.pdf`

LaTeX source uses relative paths (`figures/gurobi_peak_2d.pdf`). Never put
absolute Linux paths in `.tex` files — they break portability for anyone else
compiling the document.

## Branching Workflow

- **`claude-init` branch** — Claude's default working branch. All edits go here unless otherwise specified.
- **`dev` branch** — Integration branch. Claude and user merge `claude-init` → `dev` together after reviewing changes.
- **`main` branch** — Stable branch. Managed by the user independently: feature branches are created from `dev` and merged into `main` via GitLab merge requests on the web GUI. Claude does not touch `main`.
