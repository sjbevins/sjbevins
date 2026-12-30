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
  <a href="https://theater.sjbevins.com"><strong>Tableau Theater</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://orcid.org/0009-0009-7710-9614"><strong>ORCID</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/samuel-bevins/"><strong>LinkedIn</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="mailto:sjbevins@wm.edu"><strong>sjbevins@wm.edu</strong></a>
</p>

---

Theoretical physics PhD candidate at **William & Mary** researching **quantum error correction**, **monitored Clifford dynamics**, **machine-checked Lean 4 verification**, and **algebraic topology of graph nilmanifolds**. I build high-performance exact GF(2) simulators, interactive browser instruments, and formal mathematical proofs.

### Featured Software & Formal Verification

| Project | Focus | Highlights |
| :--- | :--- | :--- |
| [**`SparseGF2`**](https://github.com/sjbevins/SparseGF2) | Stabilizer Simulation · QEC | Monitored random Clifford simulator (**3–15× faster than Stim** for `n ≥ 64`, bit-exact verified against Stim) with compiled parallel kernels, CLI/MCP interface, and full reproducibility suite for [`arXiv:2611.31224`](https://arxiv.org/abs/2611.31224). |
| [**`Tableau Theater`**](https://theater.sjbevins.com) | Live WebGL2 Instrument | Interactive browser visualizer for layer-by-layer stabilizer tableau evolution, entanglement profiles, and small-world interaction graphs (bit-exact TypeScript port of `SparseGF2`). |
| [**`constant6a-upper-bound-palomar`**](https://github.com/sjbevins/constant6a-upper-bound-palomar) | Lean 4 · Mathlib | Machine-checked proof of Tao's Optimization Constant 6a upper bound (`C₆ₐ ≤ 1/2`, Frankl's union-closed sets conjecture), targeting [`google-deepmind/formal-conjectures#10806`](https://github.com/google-deepmind/formal-conjectures/pull/10806) and the Palomar Registry. |
| [**`AME-paper-materials`**](https://github.com/sjbevins/AME-paper-materials) | Exact Certification · QIS | Stand-alone exact verification package certifying five open absolutely maximally entangled states — `AME(12,5)`, `AME(17,11)`, `AME(18,11)`, `AME(17,13)`, `AME(18,13)` — via Hermitian self-dual MDS codes ([`arXiv:2608.05781`](https://arxiv.org/abs/2608.05781)). |
| [**`LieAlgebraCohomology`**](https://github.com/sjbevins/LieAlgebraCohomology) | Algebraic Topology · SageMath | Computational toolkit for Chevalley–Eilenberg cohomology, differential graded algebras, and cocycle classifications of graph-associated 2-step nilpotent Lie algebras ([`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014)). |
| [**`n8n-arxiv-digest`**](https://github.com/sjbevins/n8n-arxiv-digest) | Research Automation | Dockerized daily arXiv digest pipeline with semantic ranking and LLM paper summaries built for the BQIS research group. |

### Selected Preprints (2026)

| Paper | Authors | Artifacts |
| :--- | :--- | :--- |
| **Small-world networks yield tunable quantum codes at short circuit depth** | S. Bevins, G. Bentsen | [`arXiv:2611.31224`](https://arxiv.org/abs/2611.31224) · [`SparseGF2`](https://github.com/sjbevins/SparseGF2) · [Explainer](https://sjbevins.com/notes/explainers/small-world-quantum-codes) |
| **Poincaré polynomials of nilmanifolds associated with path graphs** | M. Aldi, S. Bevins, E. Chatzitheodoridis, S. Da Silva, Q. Frias, T. Mejía Gómez | [`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014) · [`LieAlgebraCohomology`](https://github.com/sjbevins/LieAlgebraCohomology) · [7-Beat Explainer](https://sjbevins.com/notes/explainers/path-graph-nilmanifolds) |
| **Symmetry-guided constructions of absolutely maximally entangled states in five open cases** | S. Bevins, Y. Bidav | [`arXiv:2608.05781`](https://arxiv.org/abs/2608.05781) · [`AME-paper-materials`](https://github.com/sjbevins/AME-paper-materials) |

### Open Research & Benchmark Contributions

- [**`unitaryfoundation/qldpc-challenge`**](https://github.com/unitaryfoundation/qldpc-challenge) — **987 merged PRs** contributing explicit stabilizer & qLDPC code constructions, exact distance verifications, and 2D-local / bilayer hardware layouts.
- [**`google-deepmind/formal-conjectures`**](https://github.com/google-deepmind/formal-conjectures) — Formalized Lean 4 / Mathlib proof submissions ([`#10806`](https://github.com/google-deepmind/formal-conjectures/pull/10806)).
- [**`unitaryfoundation/stabrank`**](https://github.com/unitaryfoundation/stabrank) — Merged contributions to stabilizer-rank bounds on quantum magic states.

### Technical Stack

- **Quantum & Simulation:** Python · C / Cython · Stim · Exact GF(2) Symplectic Linear Algebra · Numba
- **Formal Methods & Algebra:** Lean 4 · Mathlib4 · SageMath · SymPy
- **Interactive Instruments:** TypeScript · Astro · React · WebGL2 / Canvas 2D
