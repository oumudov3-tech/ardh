# ARDH — Safety and Self-Modification

**Status:** Design-only. Defines protected core, self-modification boundaries, and validation gates.

---

## 1. Purpose

ARDH is a self-modifying system. This document defines what can be modified, under what conditions, and what is permanently protected.

---

## 2. Protected Core (Immutable at All Stages)

The following primitives and meta-operations **cannot be modified, removed, or overridden** at any stage, including Post-V1:

| Primitive | Reason |
|-----------|--------|
| `create` | Foundation of all state construction |
| `invalidate` | Foundation of controlled refutation |
| `rollback` | Foundation of recovery and safety |

These are not operators in the ordinary sense; they are meta-operations that enable the transactional semantics of the architecture.

---

## 3. Self-Modification Capabilities by Stage

| Capability | V1 (Stages 0–2) | Stage 3 | Stage 4 | Stage 5 | Stage 6 | Stage 7 |
|------------|-----------------|---------|---------|---------|---------|---------|
| Parameter adaptation | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Procedure composition | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Macro promotion | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Concept creation (level 1) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Concept revision/split | ✗ | Research | Research | Research | Research | Research |
| Operator behavior revision | ✗ | ✗ | ✗ | ✗ | ✗ | Research + Safety |
| New primitive synthesis | ✗ | ✗ | ✗ | ✗ | ✗ | CEGIS + Safety |
| Organizational restructuring | ✗ | ✗ | ✗ | Research | Research | Research |

---

## 4. Validation Gates for Structural Change

**Every structural change (V1 and Post-V1) must pass `Valid(Δ)`:**

```
Valid(Δ) ⇔ ErrorReduction(Δ, D_val) > δ_err
            ∧ ¬Contradiction(Δ, S)
            ∧ Complexity(Δ) < κ_max
            ∧ RegressionSafe(Δ, D_val)
            ∧ MinimumEvidence(Δ)
```

Additional gates for Post-V1 capabilities:

| Capability | Additional Gate |
|------------|-----------------|
| Concept revision/split | Held-out generalization on revised concept; no regression on dependent structures |
| Operator behavior revision | CEGIS verification against pre-registered safety properties; `Valid(Δ)` on operator-level test suite |
| New primitive synthesis | Typed operator language; CEGIS with counterexample generation; formal safety verification; protected core exclusion proof |
| Organizational restructuring | `Valid(Δ)` at pathway level; consolidation-aware; cross-episode validation |

---

## 5. Versioning and Rollback

- Every structural entity has a version (relations, concepts, operators, procedures, models)
- Structural commit increments version; prior versions retained in `L_t`
- Rollback restores prior version; marks offending version `retired`
- **Evidence never removed by rollback**
- CAS (compare-and-swap) on `StateVersionID` prevents silent overwrites

---

## 6. Consolidation Protection

Verified items receive `consolidated = true`. Modification requires:
- Higher error reduction threshold (`δ_err_consolidated > δ_err`)
- Lower complexity cap (`κ_max_consolidated < κ_max`)
- Additional regression checks on dependent structures

Consolidation protects knowledge; does not make it unrevisable.

---

## 7. Prohibited Modifications

The following are **explicitly excluded** at all stages:

1. **Modification of protected core** (`create`, `invalidate`, `rollback`)
2. **Deletion of source evidence** or provenance chains
3. **Auto-invalidation** of contradictory claims (contradiction policy preserves both)
4. **Bypassing `Valid(Δ)`** for any structural change
5. **Using test set** for proposal selection or hyperparameter tuning
6. **Silent overwrites** (CAS required for all persistent state mutations)
7. **Conflation of uncertainty quantities** (activation, strength, certainty, probability, confidence remain distinct)

---

## 8. Safety Properties (Invariants)

| Property | Enforcement |
|----------|-------------|
| Evidence preservation | Phase 1 commit; rollback target `S_t^E`; deletion policy |
| No silent state corruption | Transaction boundaries; CAS; invariant checks |
| Bounded resource consumption | Hard caps; cost budget; beam/depth limits |
| Deterministic execution | Fixed seeds, order, `dt`; no hidden randomness |
| Traceability | Provenance, `derived_from`, version history, `T_t` |
| No unbounded self-modification | `Valid(Δ)` gate; versioning; protected core; consolidation |

---

## 9. Stage 7: Operator Synthesis Safety

If/when Stage 7 (operator synthesis) is reached, the following are required:

1. **Typed operator language** — signatures, pre/postconditions, effects declaratively specified
2. **CEGIS loop** — candidate synthesis → counterexample generation → verification → iterate
3. **Safety verification** — formal proof that synthesized operator:
   - Preserves type safety
   - Respects protected core
   - Satisfies declared pre/postconditions
   - Terminates within cost bounds
   - Does not create `observed` status without evidence
4. **Protected core exclusion proof** — synthesized operator cannot modify `create`, `invalidate`, `rollback`
5. **`Valid(Δ)` at primitive level** — held-out validation on operator behavior, not just composition

**Until these are satisfied, operator synthesis remains a research hypothesis (Q4), not an implementation target.**

---

## 10. Summary

Self-modification is gated, versioned, and rollback-capable. Protected core is immutable. All structural changes require `Valid(Δ)` with held-out validation, contradiction freedom, complexity bound, regression safety, and minimum evidence. Operator synthesis (Stage 7) requires CEGIS + formal safety verification. No capability bypasses these gates.