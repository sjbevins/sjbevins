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
  <a href="https://sjbevins.com"><strong>Website · sjbevins.com</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://sjbevins.github.io/qldpc-lean4-suite/"><strong>qLDPC Lean 4 Portal</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://sjbevins.github.io/LieCohomology/"><strong>LieCohomology Wiki</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://theater.sjbevins.com"><strong>Tableau Theater</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://orcid.org/0009-0009-7710-9614"><strong>ORCID</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="mailto:sjbevins@wm.edu"><strong>sjbevins@wm.edu</strong></a>
</p>

---

Theoretical physics PhD candidate at **William & Mary** researching **quantum error correction**, **monitored Clifford dynamics**, **machine-checked Lean 4 formalization & autoformalization**, and **algebraic topology of graph nilmanifolds**. I build high-performance exact GF(2) simulators, interactive browser instruments, and independently verified Lean 4 proof suites.

### Machine-Verified qLDPC Suite in Lean 4 ([Hub](https://github.com/sjbevins/qldpc-lean4-suite) · [Interactive Portal](https://sjbevins.github.io/qldpc-lean4-suite/))

Five standalone Apache-2.0 **Lean `v4.36.0` / Mathlib4** formalizations and companion REVTeX 4.2 preprints (with Yunus Bidav): **37** comparator-verified `Challenge.lean` targets · **`0` `sorry`** · **`0` custom axioms** · multi-kernel CI (`leanchecker --fresh`, `lake comparator` with `con-ron` + `nanoda`, `formalization.yaml` v0.4 provenance).

| # | Repository | Headline Machine-Verified Result | Targets | Artifacts | Live CI |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **01** | [**`fast-qldpc-staircase-lean4`**](https://github.com/sjbevins/fast-qldpc-staircase-lean4) | Linear-size `O(N)`-gate, `O(log N)`-depth, `a = 0` Clifford encoders for `K/N > 1/13`, `Θ(N/log²N)`-distance lifted-product qLDPC codes + light-cone lower bound *(HLMRZ binder; 6/7 pillars unconditional)* | `1` *(+7)* | [`Spec`](https://github.com/sjbevins/fast-qldpc-staircase-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/fast-qldpc-staircase-lean4/blob/main/manuscript/fast_qldpc_staircase_preprint.pdf) | [![CI](https://github.com/sjbevins/fast-qldpc-staircase-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/fast-qldpc-staircase-lean4/actions/workflows/lean_ci.yml) |
| **02** | [**`css-systole-cut-lean4`**](https://github.com/sjbevins/css-systole-cut-lean4) | Unconditional per-class systole–cut inequality & CSS distance bounds `d_X(d_Z − 1) ≤ 4N ln(N + 1)` for graph-like CSS sectors + `K₃` tightness witness | `8` | [`Spec`](https://github.com/sjbevins/css-systole-cut-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/css-systole-cut-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/css-systole-cut-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/css-systole-cut-lean4/actions/workflows/lean_ci.yml) |
| **03** | [**`qldpc-depth-hierarchy-lean4`**](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4) | Unconditional 3-tier fixed-depth algebraic encoding hierarchy (`U(4) → Sp₄(F₂) τ → GL₂(F₂) φ`, zero `a`-dilution) & exact **21.0%** Bell-Ricochet separation | `8` | [`Spec`](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/qldpc-depth-hierarchy-lean4/actions/workflows/lean_ci.yml) |
| **04** | [**`qldpc-encoding-barriers-lean4`**](https://github.com/sjbevins/qldpc-encoding-barriers-lean4) | Four unconditional structural encoding barriers (syndrome-inverter density, uncertainty/butterfly, accumulate, RU gap & cyclic feedback) framing QIQCOP `op_62c9d73ced040f87` | `12` | [`Spec`](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/qldpc-encoding-barriers-lean4/actions/workflows/lean_ci.yml) |
| **05** | [**`qldpc-energy-barrier-presentation-lean4`**](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4) | Unconditional presentation-dependent energy-barrier collapse (`Ω(N¹/²) → O(1)` under sparse invertible queue differentiators on HGP codes) & cycle-fibre bundle bounds | `8` | [`Spec`](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/blob/main/Challenge.lean) · [`PDF`](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/blob/main/manuscript/main.pdf) | [![CI](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/sjbevins/qldpc-energy-barrier-presentation-lean4/actions/workflows/lean_ci.yml) |

### Additional Formal Mathematics & Software

| Project | Focus | Highlights |
| :--- | :--- | :--- |
| [**`LieCohomology`**](https://github.com/sjbevins/LieCohomology) | Lean 4 · Algebraic Topology | Lean `v4.38.0-rc2` / Mathlib `master` formalization of Chevalley–Eilenberg cohomology, Dixmier & Gysin exact sequences, and Dani–Mainkar graph Lie algebras ([`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014)) with a live [MkDocs Wiki & Graph Atlas](https://sjbevins.github.io/LieCohomology/). |
| [**`constant6a-upper-bound-palomar`**](https://github.com/sjbevins/constant6a-upper-bound-palomar) | Lean 4 · Combinatorics | Machine-checked proof of Tao's Optimization Constant 6a upper bound (`C₆ₐ ≤ 1/2`, Frankl's union-closed sets conjecture), targeting [`google-deepmind/formal-conjectures#10806`](https://github.com/google-deepmind/formal-conjectures/pull/10806) and the Palomar Registry. |
| [**`SparseGF2`**](https://github.com/sjbevins/SparseGF2) | Stabilizer Simulation · QEC | Monitored random Clifford simulator (**3–15× faster than Stim** for `n ≥ 64`, bit-exact verified against Stim) with compiled parallel kernels, CLI/MCP server, and full reproducibility suite for [`arXiv:2611.31224`](https://arxiv.org/abs/2611.31224). |
| [**`Tableau Theater`**](https://theater.sjbevins.com) | Live WebGL2 Instrument | Interactive browser visualizer for layer-by-layer stabilizer tableau evolution, entanglement profiles, and small-world interaction graphs (bit-exact TypeScript port of `SparseGF2`). |
| [**`AME-paper-materials`**](https://github.com/sjbevins/AME-paper-materials) | Exact Certification · QIS | Stand-alone exact verification package certifying five open absolutely maximally entangled states — `AME(12,5)`, `AME(17,11)`, `AME(18,11)`, `AME(17,13)`, `AME(18,13)` — via Hermitian self-dual MDS codes ([`arXiv:2608.05781`](https://arxiv.org/abs/2608.05781)). |
| [**`LieAlgebraCohomology`**](https://github.com/sjbevins/LieAlgebraCohomology) & [**`n8n-arxiv-digest`**](https://github.com/sjbevins/n8n-arxiv-digest) | SageMath · Research Tooling | SageMath CDGA/cocycle notebooks accompanying [`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014) and a Dockerized daily arXiv semantic digest for the BQIS research group. |

### Selected Preprints (2026)

| Paper | Authors | Artifacts |
| :--- | :--- | :--- |
| **Small-world networks yield tunable quantum codes at short circuit depth** | S. Bevins, G. Bentsen | [`arXiv:2611.31224`](https://arxiv.org/abs/2611.31224) · [`SparseGF2`](https://github.com/sjbevins/SparseGF2) · [Explainer](https://sjbevins.com/notes/explainers/small-world-quantum-codes) |
| **Poincaré polynomials of nilmanifolds associated with path graphs** | M. Aldi, S. Bevins, E. Chatzitheodoridis, S. Da Silva, Q. Frias, T. Mejía Gómez | [`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014) · [`LieCohomology`](https://github.com/sjbevins/LieCohomology) · [`SageMath`](https://github.com/sjbevins/LieAlgebraCohomology) · [7-Beat Explainer](https://sjbevins.com/notes/explainers/path-graph-nilmanifolds) |
| **Symmetry-guided constructions of absolutely maximally entangled states in five open cases** | S. Bevins, Y. Bidav | [`arXiv:2608.05781`](https://arxiv.org/abs/2608.05781) · [`AME-paper-materials`](https://github.com/sjbevins/AME-paper-materials) |

### Open Research & Benchmark Contributions

- [**`unitaryfoundation/qldpc-challenge`**](https://github.com/unitaryfoundation/qldpc-challenge) — **987+ merged PRs** contributing explicit stabilizer & qLDPC code constructions, exact distance verifications, and 2D-local / bilayer hardware layouts.
- [**`google-deepmind/formal-conjectures`**](https://github.com/google-deepmind/formal-conjectures) — Formalized Lean 4 / Mathlib proof submissions ([`#10806`](https://github.com/google-deepmind/formal-conjectures/pull/10806)).
- [**`unitaryfoundation/stabrank`**](https://github.com/unitaryfoundation/stabrank) — Merged contributions to stabilizer-rank bounds on quantum magic states.

### Technical Stack

- **Formal Verification & Algebra:** Lean 4 · Mathlib4 · `lake comparator` (`con-ron` + `nanoda`) · SageMath · SymPy
- **Quantum & Simulation:** Python · C / Cython · Stim · Exact GF(2) Symplectic Linear Algebra · Numba
- **Interactive Instruments:** TypeScript · Astro · React · WebGL2 / Canvas 2D
