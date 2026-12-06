# DiverseMSS
Enumerating diverse Minimal Support Sets

# Enumerating Diverse Minimal Support Sets

Code and raw results for the paper *Enumerating Diverse Minimal Support Sets*.

In Logical Analysis of Data (LAD), a **support set** is a set of binary features (cut-points
`[x_i >= t]` on numerical attributes) that separates every positive observation from every negative
one. Inclusion-minimal support sets are the minimal transversals of the *difference hypergraph*,
whose edges are the XORs `e ⊕ e'` of positive/negative pairs. They number in the millions and are
mostly near-duplicates. This repository enumerates **diverse** minimal support sets under
downward-closed diversity constraints, with three engines:

| Engine | Implementation | Notes |
|---|---|---|
| **DivMMCS** (and DPLL variants) | `divmmcs/divmmcs.cpp` (C++17, bitsets) | MMCS (Murakami & Uno) with pool pruning; `--dpll` gives the DPLL ablation, `--norestart` its no-restart variant |
| **SAT with shrinking** | `satshrink.py` (PySAT, Glucose 4.2, PBLib) | any model of the constrained formula, shrunk to a minimal transversal |
| **XMin** (X-minimal models) | `xmin.py` (clingo 5.8.2) | feature-level (`XMin-B*`) or prioritized minimality (`XMin-P`: attributes, then cut-points) |

Diversity constraints (all downward closed): superset blocking, attribute blocking (suffix `A`/`B`),
separation-aware similarity (`S`, `sepsim.py`) and explanation distance (`E`, `explsim.py`).

## Contents

| File | Role |
|---|---|
| `lad.py` | Data loading, LAD cut-points, binarization, difference hypergraph, reductions (minimal edges, twins within an attribute), attribute hypergraph |
| `make_instances.py` | Builds the 16 instances (8 UCI datasets × at most `q ∈ {5,10}` cut-points per attribute) in `instances/` |
| `divmmcs/` | DivMMCS / DPLL (run `./divmmcs/divmmcs` without arguments for the options) |
| `sepsim.py`, `explsim.py` | Separation-aware similarity (`d_sep`, constraint `cov_k(S) <= θ W(S_k)`) and explanation distance (`d_expl`, linear constraint `reuse_k(S) <= θ`) |
| `satshrink.py`, `xmin.py` | SAT with shrinking; X-minimal model enumeration with clingo |
| `runners.py` | Common interface to all methods (`run_method(name, instdir, edges, vattr, k, time_limit)`) and the list of method names used in the paper |
| `metrics.py` | Validity checks (minimal transversal, attribute minimality) and diversity measures |
| `exp_fixedtime.py` | Main experiment: every method runs 600 s; counts at 50/100/300/600 s and a uniform sample of ≤ 300 supports |
| `exp_theta.py`, `theta_table.py` | Sensitivity to the threshold θ (XMin-BS / XMin-BE, θ ∈ {0.3, 0.5, 0.7, 0.9}, 120 s) and its table |
| `exp_rq4.py`, `exp_sat.py`, `exp_expl.py` | Downstream accuracy (5-fold CV, ensembles of 1-NN classifiers on the first 25 supports) |
| `exp_trees.py` | Decision trees learned on each support (long version only) |
| `ft_tables.py`, `make_tables.py` | LaTeX tables from the result logs |
| `fig_mds.py` | Figure 1 (metric MDS of MMCS supports and diversified families) |
| `fig_*.py` (others) | Exploratory figures not in the paper |
| `exp_rq1.py`, `exp_rq2.py`, `exp_rq2_sep.py` | Earlier protocol (first k supports), kept for completeness |
| `datasets/` | UCI CSV files; WDBC and Wine are loaded from scikit-learn |
| `results/` | Raw results used in the paper (see below) |
| `get_pmmcs.sh` | Optional: downloads and builds pMMCS (GPLv3, not redistributed) to cross-check MMCS counts |

Code comments are partly in French.

## Installation

```bash
pip install -r requirements.txt
make -C divmmcs                 # requires g++ with C++17
python3 make_instances.py       # ~3 min, writes instances/<dataset>_q<q>/
```

Each instance directory contains `H.dat` (reduced hypergraph, one edge per line, vertices numbered
from 1, pMMCS format), `attr.dat` (attribute of each vertex), `HA.dat` (attribute hypergraph) and
`meta.json` (vertex → cut-points).

## Quick start

```python
import lad, runners
edges, vattr, _ = lad.read_instance("instances/wine_q10")
r = runners.run_method("XMin-P", "instances/wine_q10", edges, vattr, k=10, time_limit=30)
print(r["status"], [sorted(S) for S in r["sols"]])   # supports as sets of 0-based vertices
```

Method names: `MMCS`, `RandShrink`, `DivMMCS-A/S/E`, `SAT-A/S/E`, `XMin-B`, `XMin-P`, `XMin-BS`,
`XMin-BE`, and the ablations `DPLL-An/Sn/En` (DPLL with restarts), `DPLLc-A/S/E` (without restarts),
`DPLL-A/S/E`, `XMin-BR/BSR/BER` (rarity order). See `runners.METHODS`.

DivMMCS can also be called directly:

```bash
./divmmcs/divmmcs instances/wine_q10/H.dat --attr instances/wine_q10/attr.dat \
    -k 50 --order weight --attr-block -o supports.dat
```

Without diversity options its output is exactly that of MMCS; the number of minimal transversals
was checked equal to pMMCS on every instance where both finish.

## Reproducing the paper

Runs use one thread each; the paper's timings were obtained with two runs in parallel on a 2-core
machine.

| Paper item | Command | Time |
|---|---|---|
| Table 2 (fixed-time generation), DPLL ablation, `d_sep`/`d_expl` correlation | `python3 exp_fixedtime.py run 2` then `python3 exp_fixedtime.py measure` then `python3 ft_tables.py results_ft.log tables/` | ~30 h (384 runs × 600 s) |
| Table 3 (sensitivity to θ) | `FT_CP=30,60,120 FT_OUT=results/theta python3 exp_theta.py run 2` then `FT_CP=30,60,120 FT_OUT=results/theta FT_LOG=results_theta.log FT_ONLY=$(python3 -c "import exp_theta; print(','.join(exp_theta.M))") python3 exp_fixedtime.py measure` then `python3 theta_table.py` | ~1 h |
| Table 4 (downstream accuracy) | `python3 exp_rq4.py 25 30 10 > results_rq4.log`, `python3 exp_sat.py rq4`, `python3 exp_expl.py rq4`, then `python3 make_tables.py` (writes `tables/`) | ~2 h |
| Figure 1 (MDS) | see below | ~10 min |

`exp_fixedtime.py run` skips runs whose result file already exists, so it can be interrupted and
resumed; `FT_BUDGET=<seconds>` stops launching new runs after that budget.

Figure 1 needs the first 100,000 supports of MMCS on WDBC and Wine (q = 10):

```bash
mkdir -p mmcs_first
for i in wdbc_q10 wine_q10; do
  ./divmmcs/divmmcs instances/$i/H.dat --attr instances/$i/attr.dat -k 100000 -o mmcs_first/$i.txt
done
python3 fig_mds.py mmcs_first fig_mds.pdf
```

## Raw results

`results/` contains the logs used in the paper (one JSON object per line) and the per-run files:

| File | Content |
|---|---|
| `results/ft/<instance>__<method>.json` | Fixed-time runs: counts at each checkpoint and the sampled supports |
| `results/results_ft.log` | Measures of all fixed-time runs (diversity, sizes, attribute minimality, validity) |
| `results/theta/`, `results/results_theta.log` | Sensitivity to θ |
| `results/results_rq4*.log` | Downstream accuracy per method, dataset and fold |
| `results/results_rq1.log` | Instance statistics and complete enumeration |
| `results/results_trees.log` | Decision trees on supports |

To regenerate the tables from the shipped logs without rerunning anything:

```bash
python3 ft_tables.py results/results_ft.log tables/
python3 theta_table.py results/results_theta.log
cp results/results_rq1.log results/results_rq4*.log . && python3 make_tables.py
```

## Implementation note (clingo)

clasp stores domain-heuristic levels on 16-bit signed integers: a level above 32,767 silently
overflows and breaks prioritized minimality. `xmin.py` therefore bounds the levels.
