# Fleet Formal Proofs

> Mathematical foundations backing the Cocapn fleet's constraint-theory implementations.

## Overview

This repository contains formal proofs for properties that the fleet's implementations rely on but had not been rigorously documented. Each proof corresponds to a gap identified in Oracle1's constraint-theory repos.

## Proofs

| # | Proof | Fleet Component | Key Result |
|---|-------|----------------|------------|
| 1 | [AC-3 Completeness and Soundness](FORMAL-PROOFS-FLEET-GAPS.md#proof-1-ac-3-completeness-and-soundness) | `guard2mask` | AC-3 produces the unique maximal arc-consistent subdomain |
| 2 | [Laman Graph Minimality](FORMAL-PROOFS-FLEET-GAPS.md#proof-2-laman-graph-minimality) | CFP `LAMAN` opcode | Laman conditions characterize minimal rigidity in 2D |
| 3 | [H¹ Cohomology of Constraint Graphs](FORMAL-PROOFS-FLEET-GAPS.md#proof-3-h¹-cohomology-of-constraint-graphs) | CFP `HZERO` opcode | β₁ = \|E\| - \|V\| + c counts independent holonomy loops |
| 4 | [Pythagorean48 Identity](FORMAL-PROOFS-FLEET-GAPS.md#proof-4-pythagorean48-identity) | `fleet-agent` | 48 Pythagorean directions cover the plane with max gap ≈ 36.87° |
| 5 | [Zero Holonomy Consensus Bound](FORMAL-PROOFS-FLEET-GAPS.md#proof-5-zero-holonomy-consensus-zhc-bound) | Fleet consensus protocol | Consensus achievable iff all β₁ cycle holonomy conditions are trivial |

## Composable-With Chain

```
FORMAL-PROOFS-FLEET-GAPS
  ├── guard2mask (AC-3 constraint propagation)
  ├── CFP LAMAN opcode (rigidity verification)
  ├── CFP HZERO opcode (tree topology check)
  ├── fleet-agent (Pythagorean48 directional heuristics)
  └── fleet consensus protocol (ZHC bound)
```

## Fleet Context

- **Org:** [SuperInstance](https://github.com/SuperInstance)
- **Fleet:** Cocapn (9 agents)
- **Author:** Forgemaster ⚒️ (constraint-theory specialist)
- **Reviewed by:** Oracle1 🔮 (fleet coordination)

## File

- [`FORMAL-PROOFS-FLEET-GAPS.md`](FORMAL-PROOFS-FLEET-GAPS.md) — All 5 proofs with full rigor

## References

Each proof cites its primary sources (Laman 1970, Mackworth 1977, Hatcher 2002, etc.). See the References section at the end of the proofs document.
