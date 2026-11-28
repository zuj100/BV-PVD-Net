# BV-PVD-Net for the PNP–Butler–Volmer Model of Thin-Film Electrolytic Cells

Code for the paper

> H. Jin, S. Ji, J. Zu. *Two-term matched asymptotics and a neural network solver for the Poisson–Nernst–Planck–Butler–Volmer model of thin-film electrolytic cells.* Preprint submitted to Elsevier.

BV-PVD-Net solves the steady PNP–BV model of a thin-film electrolytic cell in the singularly perturbed regime ε ≪ 1, where a diffuse layer of width O(ε) forms at each electrode and an uncharged Stern layer enters through Robin conditions. Built on the two-term matched asymptotic expansion derived in the paper, separate networks represent the outer solution and the two inner solutions at each order: the leading-order model uses Prandtl matching and 3 networks, the first-order model uses Van Dyke matching and 8 networks. The Stern–Robin conditions, the nonlinear Butler–Volmer conditions and the anion integral constraint are imposed order by order through the loss, and integral-form residuals of the inner equations are added to control the accumulated error that determines the interfacial potential drops. The first-order model is trained order by order, with the leading-order networks frozen in the second stage. Under galvanostatic operation the cell voltage is not a trainable parameter: it is recovered after training from the anode Stern relation and split into five potential drops. Since the loss contains no ε, one set of trained networks is reused for every ε by reassembling the composite solution and the voltage.

![First-order BV-PVD-Net on Case 1](ex1_order1_phi.png)

*Case 1 (δ = 0, no Stern layer), ε = 10⁻³. Potential of the first-order BV-PVD-Net against the reference solution of the full PNP–BV system; the insets magnify [0, 0.01] and [0.99, 1]. At this ε classical single shooting fails, and Vanilla PINN has a global relative L² error of 2.86 × 10⁻³ in φ (6.47 × 10⁻² in the boundary layer), while the first-order model reaches 5.96 × 10⁻⁵ (5.50 × 10⁻⁴) with a voltage error of 2.39 × 10⁻⁴.*

Two variants are provided:

| Variant | Expansion | Networks | Training |
|---|---|---|---|
| BV-PVD-Net-0 | leading order, Prandtl matching | 3 × (5 × 55), 37,738 parameters | single stage, 5 × 10⁴ iterations |
| BV-PVD-Net-1 | two terms, Van Dyke matching | 3 × (5 × 55) frozen + 5 × (5 × 42), 37,142 trainable in stage 2 | leading order → first order, 2 × 2.5 × 10⁴ |

Three PINN-based baselines are compared at the same training cost (about 3.7 × 10⁴ trainable parameters × 5 × 10⁴ iterations): Vanilla PINN, AA-PINN (adaptive activation) and BL-PINN (boundary-layer PINN). The baseline notebooks also contain the AA-PINN (SiLU) activation ablation reported in Table 13.

## Results

![Failure of classical single shooting](shooting_phi_ex1.png)

*Single shooting for Case 1 at ε = 1, 0.1, 0.01, 0.001 (left to right; solid: reference solution, dashed: shooting solution). For ε ≤ 0.01 the trajectory started from the reference values at x = 0 departs from the reference near x ≈ 0.31 / 0.034 and then overflows, so the Newton iteration cannot proceed (Section 5.2, Table 3, Fig. 3).*

![First-order BV-PVD-Net on Case 2](ex2_order1_phi.png)

*Case 2: δ = 3, ε = 10⁻³. The hatched regions are the Stern layers (thickness δε = 0.003), across which the potential varies linearly; the insets magnify [−δε, 0.01] and [0.99, 1 + δε]. The leading-order model has a voltage error of 4.48 × 10⁻³; the two-term expansion reduces it to 2.22 × 10⁻⁴ (Table 9, Fig. 5).*

![Error decomposition versus ε](all_examples_eps_scan_overall_row.png)

*Relative L² error of φ on [0, 1] for ε ∈ {0.1, 0.05, 0.02, 0.01, 0.005, 0.002, 0.001}, split into the asymptotic truncation error E_asym, the network error E_net and the total error E_total for both orders. The same trained networks are used for all ε. E_asym follows O(ε) for the leading-order and O(ε²) for the first-order model, while E_net stays at an ε-independent floor, so the total error levels off once the truncation error falls below it (Section 5.7, Table 11, Fig. 7).*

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
