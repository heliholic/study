# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

`tail_rotor_dynamics.tex` — a single, self-contained LaTeX note deriving a control-oriented tail-rotor model for an RC helicopter (Rotorflight project).

## Build

```bash
make            # latexmk -pdf -> tail_rotor_dynamics.pdf
make view       # open the PDF (xdg-open; override with VIEWER=...)
make clean      # remove aux files (latexmk -c)
make distclean  # also remove the PDF (latexmk -C)
make install    # apt-get the required TeX Live packages (texlive-latex-recommended/-extra/-science, latexmk, ...)
```

`latexmk` runs with `-halt-on-error`, so a build failure stops at the first error. Only `tail_rotor_dynamics.tex` and `Makefile` are tracked; all `*.aux/*.log/*.fdb_latexmk/*.fls/*.out/*.toc` are generated and git-ignored (see `.gitignore`).

## Document structure

The note builds one argument end to end — do not reorder sections without following the dependency chain:

1. **BEMT** (`sec:bemt`) — blade-element thrust-vs-pitch relation `T(θ)`.
2. **Momentum theory** (`sec:inflow`) — induced inflow `v_i`, edgewise + axial (yaw-rate) flow, then Pitt–Peters first-order *dynamic* inflow (wake inertia / time constant).
3. **Inverse problem** (`sec:inverse`) — invert the coupled system to get blade pitch from commanded thrust; this is the inner control loop the firmware runs.
4. **Transfer-function analysis** (`sec:linear`) — linearise about hover trim, expose the lead–lag plant structure and the lead compensator.
5. **Non-dimensional inverse** (`sec:nondim`) — minimum parameter set / dimensionless update law.
6. **Control-loop implementation** (`sec:impl`) — exposed parameters, I/O/state, the update law, common simplifications. This section is what `../scripts/` mirrors.
7. **Parameter selection & sensitivity** (`sec:params`) — per-heli-class parameters, error sensitivity, the 700-class worked example whose numbers (`rho=1.225`, `A_t=0.0616`) appear in `../scripts/thrust_solver.py`.
8. **Airframe yaw dynamics** (`sec:yaw`), **Caveats** (`sec:caveats`), and **Appendix** (`app:helicopters`) with worked numbers for 420/450/500/550/700 classes.

## Conventions

- **Equation labels are an API.** ~78 `\label{eq:...}` plus `sec:`/`ssec:` labels are referenced from sibling Python docstrings and comments (e.g. `eq:viss_implicit`, `eq:impl_viss`, `eq:viss_implicit_axial`). Renaming or renumbering a label silently desynchronizes the prototypes from the theory — keep labels stable and grep `../scripts/` and `../geometry/` before changing one.
- **Notation macros** are defined in the preamble (e.g. `\viss` = `v_{i,ss}`, `\Tcmd` = commanded thrust, `\OmegaT`, `\At`, `\bvi`, `\bCT`). Use the existing macros instead of writing raw symbols, so notation stays consistent across the document.
- `\section` is redefined to prepend `\clearpage`, so every top-level section starts on a new page. Don't add manual page breaks before sections.
- Author byline is the pen name "Dr. Rudder"; keep it.
- Symbols are catalogued up front in the `Nomenclature` section — add new symbols there when you introduce them.
