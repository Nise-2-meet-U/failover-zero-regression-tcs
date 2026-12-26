# failover-zero-regression-tcs
# Artifact Archive: Zero-Regression Improvement of Failover Probing Policies

This archive accompanies the manuscript *"Zero-Regression Improvement of Failover Probing Policies: Sharp Thresholds and a Non-Monotone Complexity Landscape"* submitted to *Theoretical Computer Science* (Section A).

## 1. Lean 4.37.1 Formalization (`lean/`)

- **Toolchain:** `leanprover/lean4:v4.37.1` (Lake `5.0.0`), zero Mathlib dependency (pure Core + `Std`).
- **Axiom & Kernel Audit:** All claimed theorems depend exclusively on `[propext, Classical.choice, Quot.sound]` (`0 sorry`, `0 admit`, `0 custom axioms`, `0 native_decide`), independently replayed via `lake env leanchecker -v SwitchDominance`.

### Modules Claimed in This Manuscript

| File                                          | Manuscript Result                                            |
| --------------------------------------------- | ------------------------------------------------------------ |
| `SwitchDominance/Basic.lean`                  | Model semantics, flip cost, prefix reset, symmetric-difference inequalities |
| `SwitchDominance/SingleStage.lean`            | Lemma 1 (single-stage deviation reduction)                   |
| `SwitchDominance/Thresholds.lean`             | Theorem 1(I) (universal-winning threshold $K_c$ and cyclic sticky probing) |
| `SwitchDominance/ThresholdsKl.lean`           | Theorem 1(II) (complete-antichain threshold $K_\ell$ and strict-dominance band) |
| `SwitchDominance/ExactPulse.lean`             | Theorems 6 & 7 (exact-weight pulse family $\mathcal{P}_r$ bidirectional completeness and core splitting) |
| `SwitchDominance/NoRetrySlice.lean`           | Appendix B (Propositions B.1, B.2, and Corollary B.1 for no-retry baselines) |
| `SwitchDominance/Audit.lean`, `AuditNew.lean` | `#print axioms` audit scripts for flagship theorems          |

> **Scope note:** The Lean repository additionally preserves archived exploratory modules (`CanonicalBox.lean`, `Gadget3b.lean`, `N3DMAlgebra.lean`) from an unrelated maximum-coverage optimization branch that is outside the scope of this manuscript and not claimed in the paper.

### Reproduction Commands

```bash
cd lean
lake build
lake env lean SwitchDominance/Audit.lean
lake env lean SwitchDominance/AuditNew.lean
lake env leanchecker -v SwitchDominance
```

## 2. Python Computational Cross-Check Suite (`s2_repro/`)

Contains deterministic Python 3.11+ scripts and reference logs independently cross-checking the paper-proved complexity and testing theorems (Theorems 2–5, 8–9, Proposition 4, and Appendices A and C):

- Exhaustive tree-enumeration and solver cross-checks for $s=2, k \in \{3, 4, 5\}$ (`brute.py`, `verify.py`, `global_attack.py`, `localtest.py`, `edge.py`, `minimum.py`).
- Window broadcast scheduling reduction checks (`reduce.py`, `sweep.py`) and inductive lifting checks (`lift.py`, `stress_lift.py`).
- Exact-weight pulse, bounded-radius block lower bounds, conditional-expectation separating families, and constant-weight code recurrences (`pulse.py`, `pulses_extra.py`, `windows.py`, `cover.py`, `exclusions.py`).
- Extended larger-scale adversarial spot-checks (`extra_spotchecks.py`).
