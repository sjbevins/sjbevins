<p align="center">
  <a href="https://sjbevins.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
      <img alt="Samuel Bevins — Theoretical Physics PhD Candidate at William &amp; Mary" src="./assets/banner-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://sjbevins.com"><strong>sjbevins.com</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://sjbevins.github.io/qldpc-lean4-suite/"><strong>qLDPC Lean 4 Portal</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://sjbevins.github.io/LieCohomology/"><strong>LieCohomology Wiki</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://theater.sjbevins.com"><strong>Tableau Theater</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://orcid.org/0009-0009-7710-9614"><strong>ORCID</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/samuel-bevins/"><strong>LinkedIn</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="mailto:sjbevins@wm.edu"><strong>Email</strong></a>
</p>

---

I am a theoretical physics PhD candidate at **William & Mary** studying **quantum error correction**, **monitored quantum dynamics**, and **machine-checked mathematics in Lean 4**, alongside research in **algebraic topology and Lie algebra cohomology**. My work combines analytic theory, high-performance exact stabilizer simulation, and formally verified proofs for quantum LDPC codes.

### Machine-Verified Quantum LDPC Code Theory ([Suite Hub](https://github.com/sjbevins/qldpc-lean4-suite) · [Interactive Portal](https://sjbevins.github.io/qldpc-lean4-suite/))

A five-paper Lean 4 / Mathlib formalization suite establishing constructive fast encoders alongside unconditional systolic, fixed-depth algebraic, structural, and energy-barrier bounds for quantum LDPC codes (**37** verified theorem targets, zero `sorry`, zero custom axioms, independently checked in CI).

| # | Repository | Core Result | Spec & Preprint | CI |
| :---: | :--- | :--- | :--- | :---: |
| **01** | [**`fast-qldpc-staircase-lean4`**](https://github.com/sjbevins/fast-qldpc-staircase-lean4) | Linear-size, logarithmic-depth, zero-ancilla Clifford encoders for constant-rate (`K/N > 1/13`), almost-linear-distance (`Θ(N / log² N)`) lifted-product qLDPC codes and matching depth lower bound | [`Challenge.lean`](https://github.com/sjbevins/fast-qldpc-staircase-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/fast-qldpc-staircase-lean4/blob/main/manuscript/fast_qldpc_staircase_preprint.pdf) | [![CI](https://github.com/sjbevins/fast-qldpc-staircase-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/fast-qldpc-staircase-lean4/actions/workflows/lean_ci.yml) |
| **02** | [**`css-systole-cut-lean4`**](https://github.com/sjbevins/css-systole-cut-lean4) | Unconditional per-class systole–cut inequality and distance bounds `d_X(d_Z − 1) ≤ 4N ln(N + 1)` for CSS codes with a graph-like sector | [`Challenge.lean`](https://github.com/sjbevins/css-systole-cut-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/css-systole-cut-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/css-systole-cut-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/css-systole-cut-lean4/actions/workflows/lean_ci.yml) |
| **03** | [**`qldpc-depth-hierarchy-lean4`**](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4) | Exact three-tier fixed-depth algebraic encoding hierarchy (`U(4) → Sp₄(F₂) → GL₂(F₂)`) and an unconditional **21.0%** Bell-Ricochet depth separation | [`Challenge.lean`](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/actions/workflows/lean_ci.yml) |
| **04** | [**`qldpc-encoding-barriers-lean4`**](https://github.com/sjbevins/qldpc-encoding-barriers-lean4) | Four unconditional structural barriers constraining linear-size, logarithmic-depth encoders for asymptotically good binary CSS qLDPC codes | [`Challenge.lean`](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/actions/workflows/lean_ci.yml) |
| **05** | [**`qldpc-energy-barrier-presentation-lean4`**](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4) | Presentation-dependent energy-barrier collapse (`Ω(N¹/²) → O(1)`) under sparse invertible generator transformations and cycle-fibre bundle bounds | [`Challenge.lean`](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/actions/workflows/lean_ci.yml) |

### Software, Simulators & Formal Mathematics

| Project | Domain | Overview |
| :--- | :--- | :--- |
| [**`SparseGF2`**](https://github.com/sjbevins/SparseGF2) | Stabilizer Simulation | High-performance stabilizer simulator for monitored random Clifford circuits (**3–15× faster than Stim** for `n ≥ 64`, verified against Stim), with compiled parallel kernels and reproducibility code for [`arXiv:2611.31224`](https://arxiv.org/abs/2611.31224). |
| [**`Tableau Theater`**](https://theater.sjbevins.com) | Interactive Visualizer | Live WebGL2 browser simulator showing layer-by-layer stabilizer tableau evolution, entanglement profiles, and small-world interaction graphs. |
| [**`LieCohomology`**](https://github.com/sjbevins/LieCohomology) | Lean 4 · Topology | Lean 4 / Mathlib formalization of Chevalley–Eilenberg cohomology, Dixmier & Gysin exact sequences, and Dani–Mainkar graph Lie algebras ([live wiki & graph atlas](https://sjbevins.github.io/LieCohomology/)). |
| [**`AME-paper-materials`**](https://github.com/sjbevins/AME-paper-materials) | Exact Certification | Stand-alone verification package certifying five new absolutely maximally entangled states via Hermitian self-dual MDS codes ([`arXiv:2608.05781`](https://arxiv.org/abs/2608.05781)). |
| [**`constant6a-upper-bound-palomar`**](https://github.com/sjbevins/constant6a-upper-bound-palomar) | Lean 4 · Combinatorics | Machine-checked proof of Tao's Optimization Constant 6a bound (`C₆ₐ ≤ 1/2`, Frankl's union-closed sets conjecture) for [`google-deepmind/formal-conjectures#10806`](https://github.com/google-deepmind/formal-conjectures/pull/10806) and the Palomar Registry. |
| [**`LieAlgebraCohomology`**](https://github.com/sjbevins/LieAlgebraCohomology) | SageMath · Algebra | SageMath notebooks for computing Chevalley–Eilenberg CDGAs and cocycle classifications of graph-associated Lie algebras ([`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014)). |
| [**`n8n-arxiv-digest`**](https://github.com/sjbevins/n8n-arxiv-digest) | Research Tooling | Automated daily arXiv digest with semantic ranking and paper summaries built for our quantum information research group. |

### Selected Preprints (2026)

| Title | Authors | Links |
| :--- | :--- | :--- |
| **Small-world networks yield tunable quantum codes at short circuit depth** | S. Bevins, G. Bentsen | [`arXiv:2611.31224`](https://arxiv.org/abs/2611.31224) · [`SparseGF2`](https://github.com/sjbevins/SparseGF2) · [Explainer](https://sjbevins.com/notes/explainers/small-world-quantum-codes) |
| **Poincaré polynomials of nilmanifolds associated with path graphs** | M. Aldi, S. Bevins, E. Chatzitheodoridis, S. Da Silva, Q. Frias, T. Mejía Gómez | [`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014) · [`LieCohomology`](https://github.com/sjbevins/LieCohomology) · [`SageMath`](https://github.com/sjbevins/LieAlgebraCohomology) · [Explainer](https://sjbevins.com/notes/explainers/path-graph-nilmanifolds) |
| **Symmetry-guided constructions of absolutely maximally entangled states in five open cases** | S. Bevins, Y. Bidav | [`arXiv:2608.05781`](https://arxiv.org/abs/2608.05781) · [`AME-paper-materials`](https://github.com/sjbevins/AME-paper-materials) |

### Open Research Benchmarks

- [**`unitaryfoundation/qldpc-challenge`**](https://github.com/unitaryfoundation/qldpc-challenge) — **987+ merged PRs** contributing explicit stabilizer and qLDPC code constructions, exact distance certificates, and 2D-local / bilayer layouts.
- [**`google-deepmind/formal-conjectures`**](https://github.com/google-deepmind/formal-conjectures) — Machine-checked Lean 4 / Mathlib proof contributions ([`#10806`](https://github.com/google-deepmind/formal-conjectures/pull/10806)).
- [**`unitaryfoundation/stabrank`**](https://github.com/unitaryfoundation/stabrank) — Merged contributions to stabilizer-rank bounds on quantum magic states.

### Technical Focus

- **Formal Verification & Algebra:** Lean 4 · Mathlib4 · SageMath · SymPy
- **Quantum Simulation:** Python · C / Cython · Stim · Exact GF(2) Symplectic Linear Algebra
- **Scientific Web Instruments:** TypeScript · Astro · React · WebGL2 / Canvas 2D
