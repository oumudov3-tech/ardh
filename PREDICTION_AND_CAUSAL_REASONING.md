# ARDH — Prediction and Causal Reasoning

**Status:** Design-only. **Authoritative** prediction, simulation, and causality specification.

---

## 1. Purpose

Defines prediction generation, horizon evaluation, uncertainty, calibration, forward simulation, and the four-category epistemic distinction. States V1 boundary: V1 performs forward prediction; counterfactual intervention and verified real-world causality are Post-V1.

---

## 2. Four Categories (Strictly Separated)

| Category | Representation | Status | Basis | Premise Use |
|----------|----------------|--------|-------|-------------|
| Correlation | `correlated-with(A,B)` | `observed`/`inferred` | Statistical co-occurrence | With certainty weighting |
| Prediction | Relation template | `predicted` | Model output at horizon | Simulation only |
| Causal Inference | `causes(A,B)` | `inferred`/`hypothesized` | Causal model + evidence | Simulation only |
| Verified Causality | `causes(A,B)` | `verified` | **Real discriminating experiment** | Full weight |

**Invariants:**
- Correlation never becomes cause by strength
- Prediction is not fact
- Causal inference is not verified causality
- A failed prediction under one condition does not refute a different counterfactual
- Simulation is not a real-world experiment

---

## 3. Predictive State

Predictive models represented in:
- `H_t` — kind `schema` or `transformation` with `model_version`
- `M_t` — runtime parameters, registered forward-model rules
- Relation type with registered forward rule in `M_t`

Models have version and scope.

### Prediction Record

```
p = ⟨ id, relation_template, horizon_h, source_operator, model_version,
      context, assumptions, predicted_probability, confidence,
      uncertainty, status, observed_result, evaluation_result ⟩
```

- `predicted_probability` — model probability of the event
- `confidence` — calibration/reliability of model/context
- `uncertainty` — interval or variance over predicted state (not probability multiplier)
- `status ∈ {pending, confirmed, refuted, inconclusive}`

---

## 4. Prediction Generation

1. Select registered model whose scope matches context
2. Execute model forward `h` steps on scratch copy
3. **Extract template:**
   - Match `prediction.relation_template` pattern against scratch `R'`
   - For each match: record predicted strength, certainty, activation
   - If no match: prediction = `inconclusive` (missing)
   - If multiple matches: aggregate via max strength, min certainty
4. Create `pending` prediction with:
   - Probability from model
   - Confidence from calibration history
   - Uncertainty from model variance
   - Assumptions and model version

**NO arbitrary `widening_factor^h` multiplier on probability.** Horizon increases predictive state uncertainty through the model. If heuristic interval used, its width is a calibrated function of horizon, not an unexplained probability discount.

Alternative beam trajectories may generate competing predictions.

---

## 5. Evaluation (Phase 7)

When `t_current ≥ t_generated + h`:

- Template holds within certainty bounds → `confirmed`
- Decisively contradicted → `refuted`
- Evidence missing/ambiguous → `inconclusive`

**Error:**
```
error(p) = w_pres·|pres_pred - pres_obs|
         + w_str ·|str_pred  - str_obs|
         + w_cert·|cert_pred - cert_obs|
```
`pres∈{0,1}`, `str,cert∈[0,1]`, weights sum to 1.

**Post-commit:** Failed evaluation → `inconclusive`; **never** invalidates committed reasoning state or relations. Poor calibration triggers model revision (structural learning), not relation invalidation.

---

## 6. Simulation

`simulate` = forward execution of operator/pipeline on scratch state:

```
S' = rollout(S_t, operator, binding, horizon)
```

Returns predicted state/outcome. Does **not** create observed facts, verified claims, or persistent predictions. Used for: beam evaluation, candidate testing, experiment design.

**Counterfactual simulation requires:** intervention (`do`-operation), causal model, comparison rule. **Post-V1 (Stage 4).**

---

## 7. Causal Discovery

A causal candidate must satisfy:

| Requirement | V1 Status |
|-------------|-----------|
| Temporal precedence | Can be checked observationally |
| Mechanism plausibility | Can be represented as a process |
| Confounder elimination | Candidate analysis only |
| Real discriminating experiment | **Post-V1** |

### V1 Status Progression

```
hypothesized → inferred (temporal + mechanism + no known contradiction)
```

`verified` **not reachable in V1**. `refuted` follows decisive contrary evidence.

---

## 8. Model Revision

Revision is a structural-learning proposal:

1. Propose modified model
2. Evaluate on `D_val`
3. Check `Valid(Δ)`
4. Commit with version/CAS or reject

Old versions remain in `L_t`. A rejected revision does not alter predictions or relations.

---

## 9. Distinguishing Predictions from Facts

- Predictions live in `P_t`
- Status is `predicted`
- Normal hard inference excludes them by default
- They participate in dynamics only in controlled simulation
- Resolution never silently converts them to observed facts

---

## 10. V1/Post-V1 Boundary

| Capability | V1 | Post-V1 |
|------------|----|---------|
| Relational predictive model | ✓ | ✓ |
| Forward prediction | ✓ | ✓ |
| Horizon evaluation | ✓ | ✓ |
| Error-driven learning | ✓ | ✓ |
| Causal hypothesis generation | ✓ | ✓ |
| Counterfactual simulation | ✗ | Stage 4 (research) |
| Real discriminating experiment | ✗ | Stage 4 (research) |
| Verified causality | ✗ | Stage 4 (research) |

---

## 11. Calibration Monitoring

- Reliability diagram: bin predictions by probability, plot observed frequency
- Brier score: `BS = (1/N) Σ (prob_i - outcome_i)²`
- Poor calibration → model revision (via structural learning), **not** relation invalidation

---

## 12. Summary

V1 predicts forward and evaluates at horizon. Probability from model; uncertainty expands through model variance. Simulation is not intervention. Causal inference is not verified causality. Verified causality and counterfactuals are Post-V1 (Stage 4).