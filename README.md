<p align="center">
  <a href="https://sjbevins.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
      <img alt="Samuel Bevins — PhD Candidate in Quantum Information Theory at William &amp; Mary" src="./assets/banner-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://sjbevins.com"><strong>sjbevins.com</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://theater.sjbevins.com"><strong>Tableau Theater</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://sjbevins.github.io/qldpc-lean4-suite/"><strong>qLDPC Lean 4 Index</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://sjbevins.github.io/LieCohomology/"><strong>LieCohomology Wiki</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://orcid.org/0009-0009-7710-9614"><strong>ORCID</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/samuel-bevins/"><strong>LinkedIn</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="mailto:sjbevins@wm.edu"><strong>Email</strong></a>
</p>

---

I am a physics PhD candidate at **William & Mary** working in **quantum information theory**, specifically **quantum error correction** — including monitored stabilizer dynamics, small-world quantum codes, and qLDPC code constructions. Alongside my main QEC research, I also work on graph Lie algebra cohomology and maintain several side experiments in Lean 4 formalization and research tooling.

### Preprints (2026)

| Title | Authors | Links |
| :--- | :--- | :--- |
| **Small-world networks yield tunable quantum codes at short circuit depth** | S. Bevins, G. Bentsen | [`arXiv:2611.31224`](https://arxiv.org/abs/2611.31224) · [`SparseGF2`](https://github.com/sjbevins/SparseGF2) · [Explainer](https://sjbevins.com/notes/explainers/small-world-quantum-codes) |
| **Symmetry-guided constructions of absolutely maximally entangled states in five open cases** | S. Bevins, Y. Bidav | [`arXiv:2608.05781`](https://arxiv.org/abs/2608.05781) · [`AME-paper-materials`](https://github.com/sjbevins/AME-paper-materials) |
| **Poincaré polynomials of nilmanifolds associated with path graphs** | M. Aldi, S. Bevins, E. Chatzitheodoridis, S. Da Silva, Q. Frias, T. Mejía Gómez | [`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014) · [`LieAlgebraCohomology`](https://github.com/sjbevins/LieAlgebraCohomology) · [Explainer](https://sjbevins.com/notes/explainers/path-graph-nilmanifolds) |

### Research Code & Tools

| Project | Description |
| :--- | :--- |
| [**`SparseGF2`**](https://github.com/sjbevins/SparseGF2) | Stabilizer simulator for monitored random Clifford circuits, tested against Stim, with reproducibility scripts for [`arXiv:2611.31224`](https://arxiv.org/abs/2611.31224). |
| [**`Tableau Theater`**](https://theater.sjbevins.com) | Browser-based visualizer for watching stabilizer tableaux evolve in monitored random Clifford circuits. |
| [**`AME-paper-materials`**](https://github.com/sjbevins/AME-paper-materials) | Reproducibility package and stand-alone verification scripts for the five AME state constructions in [`arXiv:2608.05781`](https://arxiv.org/abs/2608.05781). |
| [**`LieAlgebraCohomology`**](https://github.com/sjbevins/LieAlgebraCohomology) | SageMath scripts and notebooks for computing Chevalley–Eilenberg cohomology of graph-associated 2-step nilpotent Lie algebras ([`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014)). |

### Lean 4 Formalization Experiments

Outside my primary research, I have been experimenting with Lean 4 / Mathlib formalizations and working drafts on several qLDPC problems (indexed in [**`qldpc-lean4-suite`**](https://github.com/sjbevins/qldpc-lean4-suite) and its [web portal](https://sjbevins.github.io/qldpc-lean4-suite/)). Comments, corrections, and bug reports are always welcome via GitHub Issues.

| # | Repository | Problem | Spec & Draft | CI |
| :---: | :--- | :--- | :--- | :---: |
| **01** | [**`fast-qldpc-staircase-lean4`**](https://github.com/sjbevins/fast-qldpc-staircase-lean4) | Linear-size, logarithmic-depth Clifford encoders for lifted-product qLDPC codes with almost-linear distance | [`Challenge.lean`](https://github.com/sjbevins/fast-qldpc-staircase-lean4/blob/main/Challenge.lean) · [`Draft PDF`](https://github.com/sjbevins/fast-qldpc-staircase-lean4/blob/main/manuscript/fast_qldpc_staircase_preprint.pdf) | [![CI](https://github.com/sjbevins/fast-qldpc-staircase-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/fast-qldpc-staircase-lean4/actions/workflows/lean_ci.yml) |
| **02** | [**`css-systole-cut-lean4`**](https://github.com/sjbevins/css-systole-cut-lean4) | Per-class systole–cut inequality and distance bounds for CSS codes with a graph-like sector | [`Challenge.lean`](https://github.com/sjbevins/css-systole-cut-lean4/blob/main/Challenge.lean) · [`Draft PDF`](https://github.com/sjbevins/css-systole-cut-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/css-systole-cut-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/css-systole-cut-lean4/actions/workflows/lean_ci.yml) |
| **03** | [**`qldpc-depth-hierarchy-lean4`**](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4) | Fixed-depth algebraic encoding hierarchy (`U(4)`, `Sp₄(F₂)`, `GL₂(F₂)`) and Bell-Ricochet depth separation | [`Challenge.lean`](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/blob/main/Challenge.lean) · [`Draft PDF`](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/actions/workflows/lean_ci.yml) |
| **04** | [**`qldpc-encoding-barriers-lean4`**](https://github.com/sjbevins/qldpc-encoding-barriers-lean4) | Structural encoding barriers for binary CSS quantum LDPC codes | [`Challenge.lean`](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/blob/main/Challenge.lean) · [`Draft PDF`](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/actions/workflows/lean_ci.yml) |
| **05** | [**`qldpc-energy-barrier-presentation-lean4`**](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4) | Presentation-dependent energy barriers via queue differentiators and cycle-fibre bundles | [`Challenge.lean`](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/blob/main/Challenge.lean) · [`Draft PDF`](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/actions/workflows/lean_ci.yml) |

- [**`LieCohomology`**](https://github.com/sjbevins/LieCohomology) — Side project formalizing Chevalley–Eilenberg Lie algebra cohomology, Dixmier & Gysin exact sequences, and Dani–Mainkar graph Lie algebras in Lean 4 ([wiki](https://sjbevins.github.io/LieCohomology/)).
- [**`constant6a-upper-bound-palomar`**](https://github.com/sjbevins/constant6a-upper-bound-palomar) — Lean 4 proof of the `C₆ₐ ≤ 1/2` upper bound for Tao's Optimization Constant 6a ([`google-deepmind/formal-conjectures#10806`](https://github.com/google-deepmind/formal-conjectures/pull/10806)).

### Other Projects & Contributions

- [**`unitaryfoundation/qldpc-challenge`**](https://github.com/unitaryfoundation/qldpc-challenge) — Contributing stabilizer and qLDPC code constructions and 2D layouts.
- [**`unitaryfoundation/stabrank`**](https://github.com/unitaryfoundation/stabrank) — Contributions to stabilizer-rank bounds on quantum magic states.
- [**`google-deepmind/formal-conjectures`**](https://github.com/google-deepmind/formal-conjectures) — Occasional Lean 4 proof contributions.
- [**`n8n-arxiv-digest`**](https://github.com/sjbevins/n8n-arxiv-digest) — Automated daily arXiv digest workflow built for our research group.
