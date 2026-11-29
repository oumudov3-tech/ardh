# ARDH — Learning Architecture

**Status:** Design-only. **Authoritative** learning and versioning specification.

---

## 1. Purpose

ARDH learning is gated, versioned, and rollback-capable. Six mechanisms are separated. V1 implements mechanisms 1–5. Organizational learning (mechanism 6) is Post-V1 (Stage 5).

---

## 2. Six Learning Mechanisms

| # | Mechanism | Changes | Signal | V1 Status |
|---|-----------|---------|--------|-----------|
| 1 | Parameter adaptation | params, strength, certainty | Prediction error, goal progress, constraint satisfaction | ✓ |
| 2 | Relational learning | Create/reclassify/refute relations | Evidence, error, contradiction | ✓ |
| 3 | Concept learning | Create level-1 candidate concepts | Coverage, essentiality, MDL, 6 tests | ✓ (revision Stage 3) |
| 4 | Operator learning | Params, macro promotion | Success/failure, cost | ✓ |
| 5 | Procedure learning | Pipelines/macros | Goal progress, reuse | ✓ |
| 6 | Organizational learning | Pathway/hierarchy restructuring | Weighted error/violation/redundancy | **Stage 5** |

**Mechanisms 1–2:** Fast/online  
**Mechanisms 3–5:** Slow/gated  
**Mechanism 6:** Deferred

---

## 3. Parameter Adaptation (Mechanism 1)

### 3.1 Update Rule

```
θ ← θ + α · δ · e
e ← γ · e
```

- `α ∈ (0, α_max]` — learning rate
- `δ ∈ ℝ` — error gradient / goal progress signal
- `e ∈ [0,1]` — eligibility trace
- `γ ∈ (0,1)` — eligibility decay
- Clamping to `[θ_min, θ_max]` after update

**Bounded update:** `|Δθ| ≤ α_max |δ|`

### 3.2 Signals by Parameter

| Parameter | Signal |
|-----------|--------|
| Operator params | `-ΔE_t + goal progress - violation cost` |
| Relation strength | Goal progress on success; negative error on failure |
| Relation certainty | Confirmation/refutation evidence |
| Dynamic variable effect | Prediction-error gradient |

**This is bounded adaptation, not a convergence proof.**

---

## 4. Structural Gate: `Valid(Δ)`

### 4.1 Definition

A structural change `Δ` commits **iff**:

```
Valid(Δ) ⇔ ErrorReduction(Δ, D_val) > δ_err
            ∧ ¬Contradiction(Δ, S)
            ∧ Complexity(Δ) < κ_max
            ∧ RegressionSafe(Δ, D_val)
            ∧ MinimumEvidence(Δ)
```

### 4.2 Data Splits

| Split | Use |
|-------|-----|
| `D_train` | Propose changes, fit parameters |
| `D_val` | Select among proposals; reused ≤3× then rotate shard or nested 3-fold CV |
| `D_test` | Final untouched evaluation; **never** used for routine proposal selection or hyperparameter tuning |

**Repeatedly selecting on one validation set can overfit it.** Implementation must either rotate validation shards or use nested cross-validation. Final test set reported once per experiment.

### 4.3 Metrics

- `E_baseline(D_val)`: loss before `Δ`
- `E_with_Δ(D_val)`: loss after `Δ`
- `ErrorReduction = E_baseline - E_with_Δ`
- `Complexity(Δ)`: bits via MDL encoding (`CONCEPT_AND_KNOWLEDGE_DISCOVERY.md` §2.5)
- `RegressionSafe`: no protected metric degrades beyond pre-registered tolerance
- `MinimumEvidence`: mechanism-specific minimum positive/negative cases

Thresholds `δ_err`, `κ_max`, tolerances are V1 hyperparameters.

### 4.4 Procedure

```
Propose on D_train
  → Simulate/evaluate on D_val
  → Validate (Valid(Δ))
  → Version and commit via CAS
  → Reject and record if invalid
```

**A rejected proposal has NO effect on committed state.**

### 4.5 Versioning and Rollback

- Every relation, concept, operator, procedure, model has a version
- Structural commits increment version; prior versions retained in `L_t`
- Rollback restores prior version; marks offending version retired
- **Evidence NEVER removed by rollback**

---

## 5. Forgetting Controls

| Control | Mechanism |
|---------|-----------|
| Consolidation | Verified items require higher `δ_err` and lower `κ_max` |
| Eligibility decay | Limits credit assignment |
| Pruning | Low strength/certainty, unused, non-consolidated, no dependents; tombstoned |
| Stability monitoring | Held-out error increase triggers rollback to consolidated version |

**Pruning never applies to evidence or provenance.**

---

## 6. Online versus Controlled

| Aspect | Online | Controlled |
|--------|--------|------------|
| Speed | Per cycle | Periodic/batch |
| Scope | Parameters, strength, certainty | Structural changes |
| Validation | Bounded updates | `Valid(Δ)` |
| Persistence | Transient | Versioned |
| Rollback | Eligibility decay | Version history |

---

## 7. Change Types and Primitives

| Mechanism | V1 Changes | Primitives |
|-----------|------------|------------|
| Relational | Add, reclassify, refute, adjust strength | `create`, `reclassify`, `invalidate`, `adjust-strength` |
| Concept | Create candidate | `abstract` |
| Operator | Adapt params, promote macro | `adapt`, `promote-macro` |
| Procedure | Create pipeline, promote macro | `compose-pipeline`, `promote-macro` |
| Organizational | **Post-V1** | Deferred |

`revise-concept`, `split-concept`, `reorganize` are **not V1 primitives**.

---

## 8. V1/Post-V1 Boundary

| Capability | V1 | Post-V1 |
|------------|----|---------|
| Parameter adaptation | ✓ | ✓ |
| Relational learning | ✓ | ✓ |
| Level-1 concept creation | ✓ | ✓ |
| Concept revision/split | ✗ | Stage 3 (research) |
| Macro promotion | ✓ | ✓ |
| New primitive synthesis | ✗ | Stage 7 (research) |
| Organizational restructuring | ✗ | Stage 5 (research) |
| Consolidation/pruning/monitoring | ✓ | ✓ |

---

## 9. Self-Modification Safety

All structural self-modification is subject to:

1. **`Valid(Δ)` gate** — held-out error reduction, no contradiction, complexity bound, regression safety, minimum evidence
2. **Versioning** — prior versions retained in `L_t`
3. **Rollback** — offending version marked retired; evidence preserved
4. **Protected core** — `create`, `invalidate`, `rollback` immutable (never modifiable)
5. **Consolidation protection** — verified items require higher thresholds
6. **Validation discipline** — train/val/test separation; validation shard rotation; test set untouched

**No structural change bypasses these gates.**

---

## 10. Summary

Learning separated into six mechanisms. V1 supports five in bounded form. Every structural change gated on held-out error reduction, contradiction freedom, complexity, regression safety, and minimum evidence. Validation data protected from repeated selection; final test set remains untouched.