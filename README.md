# FORM-21081: Disproof of Questions 1.3, 1.4, and 1.8 from arXiv:2109.11299

[![Verify Lean 4](https://github.com/sntntHb/super-h-sober-questions-1-3-1-4-1-8-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/super-h-sober-questions-1-3-1-4-1-8-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264765.svg)](https://doi.org/10.5281/zenodo.25264765)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234959-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4959)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Complete, machine-verified disproof in pure Lean 4 (`v4.36.0`, `Init`-only) of **Questions 1.3, 1.4, and 1.8** from:

- M. Jin, H. Miao, and Q. Li, On some open problems concerning strong $d$-spaces and super $\mathrm{H}$-sober spaces, [arXiv:2109.11299](https://arxiv.org/abs/2109.11299) (citing X. Xu, On $\mathrm{H}$-sober spaces and $\mathrm{H}$-sobrifications of $`T_0`$ spaces, Topology Appl. 289 (2021) 107548 / [arXiv:2003.07737](https://arxiv.org/abs/2003.07737)).

> Note: Proposition 4.7 and Question 1.5 of arXiv:2109.11299 are explicitly excluded (covered separately by PR #4726).

## Main Results

We construct an explicit irreducible subset system ($R$-subset system) $`\mathrm{H}_{\mathrm{ce}}`$ and the $`T_0`$ space $`X = (\mathbb{N}, \tau_{\mathrm{upper}})`$ such that:

1. **Question 1.3 is FALSE** (`SuperHSoberCounterexample.question_1_3_false`):
   $X$ is super $`\mathrm{H}_{\mathrm{ce}}`$-sober, yet the product space $X \times X$ is **not** super $`\mathrm{H}_{\mathrm{ce}}`$-sober.
2. **Question 1.4 is FALSE** (`SuperHSoberCounterexample.question_1_4_false`):
   For the 2-point discrete $`T_0`$ space $T = \{0, 1\}$, $X$ is super $`\mathrm{H}_{\mathrm{ce}}`$-sober, yet the function space $`\mathbf{Top}_0(T, X)`$ equipped with the topology of pointwise convergence (homeomorphic to $X \times X$) is **not** super $`\mathrm{H}_{\mathrm{ce}}`$-sober.
3. **Question 1.8 is FALSE** (`SuperHSoberCounterexample.question_1_8_false`):
   The $`T_0`$ space $X \times X$ has **no super $`\mathrm{H}_{\mathrm{ce}}`$-sobrification; equivalently, the category $\mathbf{SH\text{-}Sob}$ is not** reflective in $`\mathbf{Top}_0`$.

## Verification

Run the portable verification script (Python 3 standard library + Lean 4 `v4.36.0`):

```bash
python verify_all.py
```

Or compile `Main.lean` directly with Lean 4 `v4.36.0`:

```bash
lean Main.lean
```

## Files

- `lean-toolchain`: Pinned Lean 4 version (`leanprover/lean4:v4.36.0`).
- `Main.lean`: Self-contained pure Lean 4 (`Init`-only) formalization with zero external imports, zero custom axioms, and `#print axioms` verification for all three main theorems.
- `verify_all.py`: Independent Python combinatorics check + Lean 4 build and axiom audit.
- `REPORT.md`: Full mathematical exposition, literature audit (2021–2026), and proof details.
