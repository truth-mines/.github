# Truth Mines

Machine-checked Lean 4 proofs and independently verified computational certificates for open mathematical problems.

All active research, shared formalization libraries, computational verifiers, and the mathematical frontier map live in the canonical repository **[tomato414941/truth-mines](https://github.com/tomato414941/truth-mines)** (Zenodo Concept DOI: [`10.5281/zenodo.24754230`](https://doi.org/10.5281/zenodo.24754230), with automated Sigstore provenance attestation and Software Heritage archival on verified commits).

This organization hosts standalone publication packages derived from that repository (one topic per repository for independent Lean 4 / Comparator verification, Palomar Registry versioning, and reproducible citation).

## Palomar-Registered Lean 4 Proofs

| Repository | Result | Palomar Registry |
| --- | --- | --- |
| [`hypercube-c6-turan`](https://github.com/truth-mines/hypercube-c6-turan) | Hypercube $C_6$ Turán edge density upper bound $\pi_e(C_6) \le \frac{36037459}{100663296} < 0.358$ via $Q_4$ flag-algebra SDP certificate | [`PALOMAR-2026-12-03-000065`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000065&version=1) |
| [`krzyz-uniform-bound`](https://github.com/truth-mines/krzyz-uniform-bound) | Closed-form uniform all-$n$ bound for Krzyż's conjecture: $|a_n| < 0.86587$ (improving 1978/1990 uniform bounds) | [`PALOMAR-2026-12-03-000074`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000074&version=1) |
| [`lu-qi-keng-bergman-zeros`](https://github.com/truth-mines/lu-qi-keng-bergman-zeros) | Explicit Bergman kernel zero obstructions for the Lu Qi-Keng problem | [`PALOMAR-2026-12-05-000038`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000038&version=1) |
| [`rado-unit-ball-covering`](https://github.com/truth-mines/rado-unit-ball-covering) | Rado's congruent unit-ball covering bounds in 2D, 3D, 4D, 8D, and universal strict non-sharpness of Blichfeldt's bound for all $d \ge 2$ | [`PALOMAR-2026-12-05-000039`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000039&version=1) |
| [`kuperberg-quadrilateral-bound`](https://github.com/truth-mines/kuperberg-quadrilateral-bound) | Explicit global upper bound $\frac{141}{100}$ for Kuperberg's planar quadrilateral conjecture | [`PALOMAR-2026-12-05-000045`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000045&version=1) |
| [`alpern-symmetric-rendezvous`](https://github.com/truth-mines/alpern-symmetric-rendezvous) | Tight symmetric rendezvous bounds on the line: $\frac{4199}{1000} \le R_U \le R^s \le \frac{425452}{100000}$ | [`PALOMAR-2026-12-05-000052`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000052&version=1) |
| [`disconnected-realization-space`](https://github.com/truth-mines/disconnected-realization-space) | 12-element simple rank-3 oriented matroid with disconnected realization space (lowering Tsukamoto 2013's 13-element bound on Ringel 1956) | [`PALOMAR-2026-12-05-000064`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000064&version=1) |
| [`planar-opaque-set-bounds`](https://github.com/truth-mines/planar-opaque-set-bounds) | Explicit planar opaque set lower bounds for the unit square, unit disk, and equilateral triangle | [`PALOMAR-2026-12-05-000065`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000065&version=1) |
| [`bondy-longest-cycle`](https://github.com/truth-mines/bondy-longest-cycle) | Self-contained Lean 4 proof of Bondy's 1980 longest-cycle conjecture (minimum-degree version, $k = 4$, all $n$) | [`PALOMAR-2026-12-05-000066`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000066&version=1) |
| [`gallai-path-decomposition`](https://github.com/truth-mines/gallai-path-decomposition) | Sub-$\frac{2}{3}$ linear-coefficient path decomposition bounds for regular ($d \ge 4$) and bounded-ratio connected graphs (Erdős Problem #583) | [`PALOMAR-2026-12-05-000070`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000070&version=1) |
| [`firsching-f374225-polytopality`](https://github.com/truth-mines/firsching-f374225-polytopality) | 4-dimensional polytope realizability of Firsching's 12-vertex neighborly 3-sphere $F_{374225}$ (settling Firsching 2017, Question 4) | [`PALOMAR-2026-12-05-000095`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000095&version=1) |
| [`higher-dim-erdos-szekeres`](https://github.com/truth-mines/higher-dim-erdos-szekeres) | Exact higher-dimensional Erdős–Szekeres and convex-hole lower bounds $g^{(5)}(9) \ge 13$, $h^{(5)}(9) \ge 13$, $g^{(4)}(8) \ge 13$, and $h^{(4)}(8) \ge 13$ | [`PALOMAR-2026-12-05-000096`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000096&version=1) |
| [`ear-intersecting-triangulations`](https://github.com/truth-mines/ear-intersecting-triangulations) | Exact ear-intersecting Kalai–Meagher conjecture for convex $n$-gon triangulations ($|\mathcal{F}| \le C_{n-3}$ with ear-star uniqueness, all $n \ge 4$) | [`PALOMAR-2026-12-06-000008`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000008&version=1) |
| [`kriesell-minimally-tough`](https://github.com/truth-mines/kriesell-minimally-tough) | Universal minimum-degree bound $\delta(G) < \frac{33}{100}|V(G)| + 6$ and regular-graph exclusions for minimally unit-tough graphs (Kriesell's conjecture) | [`PALOMAR-2026-12-06-000009`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000009&version=1) |
| [`shortest-shadow-paths-on-cubes`](https://github.com/truth-mines/shortest-shadow-paths-on-cubes) | Fixed-objective shortest shadow paths and simultaneous endpoint catalogs on every realized combinatorial $d$-cube (Black Open Problem 3.5) | [`PALOMAR-2026-12-06-000010`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000010&version=1) |

## Additional Standalone Packages

| Repository | Result | Verification / Archive |
| --- | --- | --- |
| [`rado-three-variable-bound`](https://github.com/truth-mines/rado-three-variable-bound) | Three-variable Rado boundedness sharpened from 24 to 12 colours and 4-colourability for $|a_i| \le 8$ | Lean 4.35.0, [`10.5281/zenodo.24713080`](https://doi.org/10.5281/zenodo.24713080) |
| [`hadwiger-covering-bounds`](https://github.com/truth-mines/hadwiger-covering-bounds) | Improved Hadwiger covering bounds and explicit low-dimensional coverings | Independently verified computational certificates |
| [`landau-harnack-bound`](https://github.com/truth-mines/landau-harnack-bound) | Rigorous lower bound on Landau's constant | Independently verified interval certificates |

## Verification Standards

- **Lean 4 packages** target Lean 4.35.0 with zero `sorry` warnings, zero `native_decide`, and standard axioms only (`propext`, `Classical.choice`, `Quot.sound`), audited across independent Lean kernels (`nanoda`, `con-ron`).
- **Computational certificate packages** ship self-contained rational/interval/LRAT certificates with pinned dependencies and independent replay tests.
- **Archived repositories** in this organization are read-only standalone packages preserved for their permanent Zenodo DOIs.
