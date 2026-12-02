# Truth Mines

Standalone machine-checked Lean 4 proofs and independently verified computational certificates for open mathematical problems.

All active research, shared formalization libraries, computational verifiers, and the 30-field mathematical frontier map live in the canonical repository **[tomato414941/truth-mines](https://github.com/tomato414941/truth-mines)** (Zenodo Concept DOI: [`10.5281/zenodo.24754230`](https://doi.org/10.5281/zenodo.24754230), with automated Sigstore provenance attestation and Software Heritage archival on verified commits).

This organization hosts standalone publication packages derived from that repository.

## Flagship Monographs

| Repository | Result | Verification | Archive |
| --- | --- | --- | --- |
| [`fejes-toth-sausage-conjecture`](https://github.com/truth-mines/fejes-toth-sausage-conjecture) | Fejes Tóth's sausage conjecture proved for every dimension $d \ge 34$ (improving published Betke–Henk 1998 $d \ge 42$ and Chun–Henk $d \ge 36$) | Arb (`python-flint`) + `mpmath.iv` | Main repo (`Sigstore` + Zenodo) |
| [`krzyz-uniform-bound`](https://github.com/truth-mines/krzyz-uniform-bound) | Closed-form uniform all-$n$ bound for Krzyż's conjecture: $\|a_n\| \le \frac{10}{13}(1 - \frac{\arccos(10/13)}{\pi}) + \frac{\sqrt{69}}{13\pi} + \frac{18}{91\pi} < \frac{86587}{100000}$ | Lean 4.35.0 (6 kernels) | Main repo (`Sigstore` + Zenodo) |
| [`alpern-symmetric-rendezvous`](https://github.com/truth-mines/alpern-symmetric-rendezvous) | Tight symmetric rendezvous bounds on the line: $\frac{4199}{1000} \le R_U \le R^s \le \frac{425452}{100000}$ | Lean 4.35.0 (6 kernels) | Main repo (`Sigstore` + Zenodo) |
| [`rado-unit-disk-covering`](https://github.com/truth-mines/rado-unit-disk-covering) | Rado's congruent unit-ball covering constant in 2D, 3D, 4D, 8D, and universal strict non-sharpness of Blichfeldt's bound for all $d \ge 2$ | Lean 4.35.0 (6 kernels) | [`10.5281/zenodo.24729971`](https://doi.org/10.5281/zenodo.24729971) |
| [`three-d-unit-distance-density`](https://github.com/truth-mines/three-d-unit-distance-density) | Upper density bound for 3D unit-distance-avoiding sets: $m_1(\mathbb{R}^3) \le \frac{93}{625} = 0.148800$ | Exact rational + interval (`python-flint`) | Main repo (`Sigstore` + Zenodo) |
| [`kuperberg-quadrilateral-bound`](https://github.com/truth-mines/kuperberg-quadrilateral-bound) | Explicit global upper bound $\frac{141}{100}$ for Kuperberg's planar quadrilateral conjecture | Lean 4.35.0 (6 kernels) | [`10.5281/zenodo.24748267`](https://doi.org/10.5281/zenodo.24748267) |
| [`planar-opaque-set-bounds`](https://github.com/truth-mines/planar-opaque-set-bounds) | Explicit planar opaque set lower bounds for the unit square, unit disk, and equilateral triangle | Lean 4.35.0 (6 kernels) | [`10.5281/zenodo.24748306`](https://doi.org/10.5281/zenodo.24748306) |
| [`rado-three-variable-bound`](https://github.com/truth-mines/rado-three-variable-bound) | Three-variable Rado boundedness sharpened from 24 to 12 colours and 4-colourability for $\|a_i\| \le 8$ | Lean 4.35.0 (6 kernels) | [`10.5281/zenodo.24713080`](https://doi.org/10.5281/zenodo.24713080) |

## Verification Standards

- **Lean 4 packages** target Lean 4.35.0 with zero `sorry` warnings, zero `native_decide`, and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`), audited across independent Lean kernels.
- **Computational certificate packages** ship self-contained rational/interval/LRAT certificates with pinned dependencies and independent replay tests.
- **Archived repositories** in this organization are read-only standalone packages preserved for their permanent Zenodo DOIs.
