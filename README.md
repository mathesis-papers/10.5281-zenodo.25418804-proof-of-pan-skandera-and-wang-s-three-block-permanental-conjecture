# Proof of Pan, Skandera, and Wang's three-block permanental conjecture

**Authors:** Haobo Ma, Wenlin Zhang

We prove Pan, Skandera, and Wang’s Conjecture 10.1 (arXiv:2610.04809v2, §10, p. 62) by comparing row counts for three consecutive intervals with those for the three residue classes modulo 3. For the antiadjacency matrix of a naturally labeled unit interval order, delete any k indices and split the remaining list into r consecutive blocks. The product of their principal permanents dominates the corresponding product on the original residue classes modulo r+k. This modulus is best possible uniformly in the matrix size.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25418805](https://doi.org/10.5281/zenodo.25418805)
- Concept DOI: [https://doi.org/10.5281/zenodo.25418804](https://doi.org/10.5281/zenodo.25418804)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [psw-three-block-permanental-inequality](https://mathesis-omega-research.apps.chrono-ai.fun/papers/psw-three-block-permanental-inequality?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Proof of Pan, Skandera, and Wang's three-block permanental conjecture. Mathesis, version 2. https://doi.org/10.5281/zenodo.25418805

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/101c743d1193636d29495843004f36eec0e9621d/D5/S3/Combinatorics/Permanental/PanSkanderaWangThreeBlocks.lean#L808) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/101c743d1193636d29495843004f36eec0e9621d/D5/S3/Combinatorics/Permanental/PanSkanderaWangThreeBlocks.lean#L808) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/101c743d1193636d29495843004f36eec0e9621d/D5/S3/Combinatorics/Permanental/PanSkanderaWangThreeBlocks.lean#L808) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
