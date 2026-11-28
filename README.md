# BV-PVD-Net for the PNP–Butler–Volmer Model of Thin-Film Electrolytic Cells

Code for the paper

> H. Jin, S. Ji, J. Zu. *Two-term matched asymptotics and a neural network solver for the Poisson–Nernst–Planck–Butler–Volmer model of thin-film electrolytic cells.* Preprint submitted to Elsevier.

BV-PVD-Net solves the steady PNP–BV model of a thin-film electrolytic cell in the singularly perturbed regime ε ≪ 1, where a diffuse layer of width O(ε) forms at each electrode and an uncharged Stern layer enters through Robin conditions. Built on the two-term matched asymptotic expansion derived in the paper, separate networks represent the outer solution and the two inner solutions at each order: the leading-order model uses Prandtl matching and 3 networks, the first-order model uses Van Dyke matching and 8 networks. The Stern–Robin conditions, the nonlinear Butler–Volmer conditions and the anion integral constraint are imposed order by order through the loss, and integral-form residuals of the inner equations are added to control the accumulated error that determines the interfacial potential drops. The first-order model is trained order by order, with the leading-order networks frozen in the second stage. Under galvanostatic operation the cell voltage is not a trainable parameter: it is recovered after training from the anode Stern relation and split into five potential drops. Since the loss contains no ε, one set of trained networks is reused for every ε by reassembling the composite solution and the voltage.

![First-order BV-PVD-Net on Case 1](figs_ex1/ex1_order1_phi.png)

*Case 1 (δ = 0, no Stern layer), ε = 10⁻³. Potential of the first-order BV-PVD-Net against the reference solution of the full PNP–BV system; the insets magnify [0, 0.01] and [0.99, 1]. At this ε classical single shooting fails, and Vanilla PINN has a global relative L² error of 2.86 × 10⁻³ in φ (6.47 × 10⁻² in the boundary layer), while the first-order model reaches 5.96 × 10⁻⁵ (5.50 × 10⁻⁴) with a voltage error of 2.39 × 10⁻⁴.*

Two variants are provided:

| Variant | Expansion | Networks | Training |
|---|---|---|---|
| BV-PVD-Net-0 | leading order, Prandtl matching | 3 × (5 × 55), 37,738 parameters | single stage, 5 × 10⁴ iterations |
| BV-PVD-Net-1 | two terms, Van Dyke matching | 3 × (5 × 55) frozen + 5 × (5 × 42), 37,142 trainable in stage 2 | leading order → first order, 2 × 2.5 × 10⁴ |

Three PINN-based baselines are compared at the same training cost (about 3.7 × 10⁴ trainable parameters × 5 × 10⁴ iterations): Vanilla PINN, AA-PINN (adaptive activation) and BL-PINN (boundary-layer PINN). The baseline notebooks also contain the AA-PINN (SiLU) activation ablation reported in Table 13.

BV-PVD-Net inherits its architecture from PVD-Net; the original code for scalar singularly perturbed problems is available at [PVD-ONet-for-singularly-perturbed-problems](https://github.com/zuj100/PVD-ONet-for-singularly-perturbed-problems).

## Results

![Failure of classical single shooting](figs_shooting/shooting_phi_ex1.png)

*Single shooting for Case 1 at ε = 1, 0.1, 0.01, 0.001 (left to right; solid: reference solution, dashed: shooting solution). For ε ≤ 0.01 the trajectory started from the reference values at x = 0 departs from the reference near x ≈ 0.31 / 0.034 and then overflows, so the Newton iteration cannot proceed (Section 5.2, Table 3, Fig. 3).*

![First-order BV-PVD-Net on Case 2](figs_ex2/ex2_order1_phi.png)

*Case 2: δ = 3, ε = 10⁻³. The hatched regions are the Stern layers (thickness δε = 0.003), across which the potential varies linearly; the insets magnify [−δε, 0.01] and [0.99, 1 + δε]. The leading-order model has a voltage error of 4.48 × 10⁻³; the two-term expansion reduces it to 2.22 × 10⁻⁴ (Table 9, Fig. 5).*

![Error decomposition versus ε](figs_eps_decomp/all_examples_eps_scan_overall_row.png)

*Relative L² error of φ on [0, 1] for ε ∈ {0.1, 0.05, 0.02, 0.01, 0.005, 0.002, 0.001}, split into the asymptotic truncation error E_asym, the network error E_net and the total error E_total for both orders. The same trained networks are used for all ε. E_asym follows O(ε) for the leading-order and O(ε²) for the first-order model, while E_net stays at an ε-independent floor, so the total error levels off once the truncation error falls below it (Section 5.7, Table 11, Fig. 7).*

![Pointwise error in the (x, ε) plane](heatmap_all_cases_2.png)

*Supplementary figure, not in the paper: log₁₀ of the pointwise error of φ, c₊ and c₋ for the leading- and first-order models in all three cases; dashed lines mark the inner truncation x = εξ_max. Produced by `Combine_heatmap.ipynb` from the `heatmap_data.npz` files saved by the three main notebooks.*

## Repository structure

```
.
├── BV-PVD-Net_Ex1.ipynb      Case 1: leading-order / first-order BV-PVD-Net
├── BV-PVD-Net_Ex2.ipynb      Case 2
├── BV-PVD-Net_Ex3.ipynb      Case 3
├── Baselines_Ex1.ipynb       Case 1: PINN-type baselines
├── Baselines_Ex2.ipynb       Case 2
├── Baselines_Ex3.ipynb       Case 3
├── Shooting_eps_scan.ipynb   Classical single shooting for ε = 1, 0.1, 0.01, 0.001
├── eps_plot.ipynb            Standalone error-decomposition plots (reads scan_data.npz)
├── Combine_heatmap.ipynb     (x, ε) error heatmaps (supplementary)
├── figs_ex1/ figs_ex2/ figs_ex3/   Solutions, error plots, histories, checkpoints, heatmap data
├── figs_baselines_ex1/ …           Baseline figures and checkpoints
├── figs_eps_decomp/                Error-decomposition figures and scan_data.npz
├── figs_shooting/                  Shooting figures, cached reference solutions, shooting_results.json
├── figs/                           Stern-layer thickness study (supplementary)
└── heatmap_all_cases*.png, heatmap_regions_case*.png   Combined heatmaps (supplementary)
```

Each `BV-PVD-Net_ExX.ipynb` is self-contained: it defines the problem, computes the reference solution of the full model and the semi-analytical asymptotic theory, builds and trains the 3 + 5 networks, evaluates the four error metrics and the voltage, and runs the ε sweep and the ablations. Each `Baselines_ExX.ipynb` trains PINN, AA-PINN and BL-PINN (plus the extra variants listed in the version note) with the same parameters, evaluation grid and metrics.

Correspondence with the paper:

| File | Paper |
|---|---|
| `Shooting_eps_scan.ipynb`, `figs_shooting/` | Section 5.2, Table 3, Fig. 3 |
| `Baselines_Ex1/2/3.ipynb` | Section 5.3, Tables 5, 8–10 and 13 |
| `BV-PVD-Net_Ex1.ipynb` | Section 5.4, Tables 6–8, Fig. 4; Section 5.7, Table 11; Section 5.8, Table 12 |
| `BV-PVD-Net_Ex2.ipynb` | Section 5.5, Table 9, Fig. 5; Sections 5.7–5.8 |
| `BV-PVD-Net_Ex3.ipynb` | Section 5.6, Table 10, Fig. 6; Sections 5.7–5.8 |
| `eps_plot.ipynb`, `figs_eps_decomp/` | Section 5.7, Fig. 7, Table 11 |
| `Combine_heatmap.ipynb`, `heatmap*.png` | Supplementary, not reported in the paper |

Parameter counts (Tables 4–5), first-order quantities (Table 6), the five potential drops (Table 7) and training times (Tables 8–10) are printed in the notebooks. Figures and trained weights are written to the corresponding `figs_*/` directories; `.pt` checkpoints include the full model, the ablations and the activation variants.

## Problem settings

All main experiments use ε = 10⁻³ and α_c = α_a = 1/2. The parameters are taken from Bazant et al. (2005) and Chu & Bazant (2005); ξ_max = max{15, ⌈12/√(1−j)⌉}.

| Case | j | k_c | j_r | δ | ξ_max | v_ref | v⁽⁰⁾ | Source |
|---|---|---|---|---|---|---|---|---|
| 1 | 0.5 | 10 | 10 | 0 | 17 | 2.2949 | 2.2973 | Bazant et al. (2005), Fig. 4 |
| 2 | 0.3 | 0.05 | 1.5 | 3 | 15 | 2.6495 | 2.6539 | Bazant et al. (2005), Fig. 2 (δ = 3 chosen here) |
| 3 | 0.7 | 1 | 2 | 1 | 22 | 4.2789 | 4.2985 | Chu & Bazant (2005), Fig. 7 |

Case 1 has no Stern layer and weak diffuse layers; in Case 2 the interfacial voltage falls mainly across the Stern layers; Case 3 has a large current and comparable cathode Stern- and diffuse-layer drops. The ε sweep uses ε ∈ {0.1, 0.05, 0.02, 0.01, 0.005, 0.002, 0.001} with all other parameters unchanged and the same trained networks.

## Requirements

- Python 3.9+
- PyTorch, NumPy, SciPy, Matplotlib, Jupyter

```bash
pip install torch numpy scipy matplotlib jupyter
```

For a CUDA build of PyTorch, use the selector at [pytorch.org](https://pytorch.org/get-started/locally/). A GPU is strongly recommended; the notebooks fall back to the CPU automatically if none is found. The results in the paper were obtained on an NVIDIA GeForce RTX 4090 with double precision throughout.

## Usage

Open a notebook and run all cells. The three main notebooks and the three baseline notebooks need no external data: they define the problem in `make_config`, compute the reference solution of the full PNP–BV system with `scipy.integrate.solve_bvp` (final tolerance 10⁻⁸, continuation in j, mesh refined at both ends), train the networks with Adam followed by L-BFGS, evaluate the four error metrics on a grid with 2500 nodes in each boundary layer and 200 in the bulk, and save the figures. `eps_plot.ipynb` and `Combine_heatmap.ipynb` are standalone plotting notebooks that read the `.npz` data saved by the others.

Change ε and the physical parameters in the single cell containing `make_config(eps=0.001, ...)`; the ε sweep is controlled by `EPS_LIST`. Set `QUICK = True` for a short smoke test of the whole notebook, then `QUICK = False` for the full run. Trained weights and histories are cached as `.pt` files under `figs_*/checkpoints/`; a run whose settings match an existing checkpoint reloads it instead of retraining, and the reported training time is the original one. Set `LOAD_CKPT = False` (or delete the corresponding `.pt` file) to retrain. The notebooks are documented in Chinese, while the paper is in English.

The outputs of the runs reported in the paper are kept in the notebooks, so the results can be inspected without re-running. On the RTX 4090 used for the paper, one model takes between about 0.4 h (Vanilla PINN, Case 1) and 1.9 h (first-order BV-PVD-Net, Case 2); a full main notebook additionally contains the ε sweep and several ablations. `Shooting_eps_scan.ipynb` takes about 5 minutes, and the standalone plotting notebooks only read cached data.

## Citation

If you use this code, please cite:

```bibtex
@article{jin2026bvpvdnet,
  title   = {Two-term matched asymptotics and a neural network solver for the {Poisson--Nernst--Planck--Butler--Volmer} model of thin-film electrolytic cells},
  author  = {Jin, Haoran and Ji, Shuguan and Zu, Jian},
  note    = {Preprint submitted to Elsevier},
  year    = {2026}
}
```

## Contact

Jian Zu (corresponding author), School of Mathematics and Statistics, Northeast Normal University: zuj100@nenu.edu.cn

## Version note

The notebooks were written against an earlier draft of the manuscript. Section, table, figure and equation numbers in their Chinese markdown do not match the current preprint — use the correspondence table above. The baseline notebooks and Section 15 of the main notebooks additionally contain a Cauchy-PINN baseline, a Cauchy-activation ablation, an "integral-only" residual ablation and (x, ε) heatmaps that are not reported in the paper. These are extra experiments, not discrepancies in the reported results: every number in Tables 2–13 of the paper has been checked against the saved notebook outputs.
