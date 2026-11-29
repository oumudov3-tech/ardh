# ARDH — Validation and Benchmarks

**Status:** Design-only. Defines verification methods, acceptance tests, and proposed experiments.

---

## 1. Verification Methods

Each requirement in `REQUIREMENTS.md` has a verification method:

| Method | Meaning |
|--------|---------|
| Mathematical proof | Established mathematics (linear systems, spectral radius, Jordan forms, explicit Euler, Brier score, VF2, MDL prefix-free coding) |
| Algorithmic specification | Established algorithms (beam search, eligibility traces, typed matching, nested CV) |
| Design decision | Architectural choice (state tuple, nine-phase transition, operator contracts, `Valid(Δ)`, contradiction policy) |
| Proposed experiment | Research hypothesis requiring execution (H-S1, H-S2, Q1–Q7) |
| Executed experiment | Completed experiment with results (none yet) |
| Implementation result | Verified in running implementation (none yet) |
| Open research question | Unresolved; no mechanism specified (Q8–Q15) |

**No claim of verification without corresponding evidence.**

---

## 2. V1 Acceptance Tests (T1–T7)

All seven must pass **deterministically** with fixed seeds and fixed operator set.

| Test | Criterion | Requirements |
|------|-----------|--------------|
| **T1** | State creation and operator transformation are deterministic | R1–R8, C1, C5, O1–O3, V1, I1, I4 |
| **T2** | Activation spreads source→target with `dt`, decay, clamp; bounded over 1000 steps | C2, C3, C6, R6 |
| **T3** | Dynamic variables use `dt`, damping, saturation; bounded | C2, C4, R3 |
| **T4** | C1–C6 relation discovered, predicted, evaluated, promoted or refuted | R2, R4, O3–O4, D1–D6, P1–P2, V4 |
| **T5** | Prediction error drives at least one `Valid(Δ)` structural change | C7, L1–L3, L6, P2–P3, V1 |
| **T6** | Observed contradiction leaves neither side auto-invalidated; experiment proposed | C5, C8, D7, M5, P4, V1 |
| **T7** | Resource caps and cost budget enforced; rollback preserves evidence | C6, M3, M7, V1 |

**Passing T1–T7 = V1 complete.** No broader intelligence claimed.

---

## 3. Experimental Validation Program

All experiments **PROPOSED, NOT EXECUTED**. No performance claim, superiority claim, or passed result made.

### 3.1 Hypotheses

| H# | Hypothesis | Type | Experiments |
|----|------------|------|-------------|
| H-S1 | Gated structural learning improves held-out relational performance vs. parameter-only/static baselines | Research | E8, A1 |
| H-S2 | Verified-causal selection improves interventional outcomes vs. correlation | Research | E6 (Post-V1) |
| H-E1 | Operator core solves relational structure tasks better than static KG with fixed rules | Engineering | E1, E2 |
| H-E2 | Cognitive evaluation abandons unproductive paths, reducing wasted work | Engineering | E2, E7, A6 |

### 3.2 Methodology Requirements

| Requirement | Enforcement |
|-------------|-------------|
| Data splits | `D_train` proposal, `D_val` selection, `D_test` untouched final |
| Leakage control | Nested validation or fresh validation shards; test used once |
| Reproducibility | Fixed seeds/configs archived |
| Pre-registration | Support/falsify conditions fixed before run |
| Negative results | Reported; no post-hoc threshold shopping |
| Status tracking | Every experiment: proposed/executed/passed/failed/inconclusive |

### 3.3 Experiments

| Exp | Task | Metric | Baseline | Status |
|-----|------|--------|----------|--------|
| E1 | Form typed relational structure from observations | Precision/recall of relation types/arities | Static KG + same extractor | PROPOSED |
| E2 | Transform initial state to target within budget | Goal fraction; steps to goal | Fixed forward-chaining rules | PROPOSED |
| E3 | Discover implicit composed relation | Discovery rate; precision | Association-rule mining | PROPOSED |
| E4 | Form level-1 concept, classify novel instances | Classification accuracy; essentiality/distinctiveness | k-means/nearest neighbor | PROPOSED |
| E5 | Predict future relation configurations | Held-out prediction error; Brier score; reliability | Static model; parameter-only learner | PROPOSED |
| E6 | Distinguish causal from confounded correlation under intervention | Verified-causal selection fraction | Correlation-only | PROPOSED, **Post-V1** |
| E7 | Solve problem requiring novel composition | Solved fraction; reuse | Built-ins only | PROPOSED |
| E8 | Later related task after validated change | Before/after performance | Structural learning disabled | PROPOSED |
| E9 | Retention after later training | Retention score | No consolidation | PROPOSED |
| E10 | Resource consumption | Counts, cost, memory | Self-monitoring | PROPOSED |
| E11 | Out-of-distribution generalization | OOD success | No structural adaptation | PROPOSED |

### 3.4 Ablations

| # | Ablation | Status |
|---|----------|--------|
| A1 | Remove structural learning | PROPOSED |
| A2 | Remove composition/procedures | PROPOSED |
| A3 | Remove prediction-error signal | PROPOSED |
| A4 | Remove contradiction rollback | PROPOSED |
| A5 | Remove consolidation | PROPOSED |
| A6 | Remove LLM | PROPOSED |

### 3.5 Metrics

Structural accuracy, goal fraction, steps to goal, discovery rate/precision, classification accuracy, essentiality, distinctiveness, prediction error, Brier score, reliability, causal selection fraction, procedure success, before/after performance, retention, resource growth, OOD success.

### 3.6 Statistical Protocol

- At least 10 seeds
- Mean ± std, 95% CI
- Bonferroni-corrected significance
- Effect sizes reported
- All configs archived

---

## 4. Current Status

| Item | Status |
|------|--------|
| Architecture documentation | Complete (22 documents) |
| Mathematical consistency audit | Passed (`ARCHITECTURE_CONSISTENCY_REPORT.md`) |
| Requirements traceability | Complete (66 requirements, bidirectional) |
| T1–T7 acceptance tests | Defined, automatable |
| Experiments E1–E11 | **All PROPOSED, NOT EXECUTED** |
| Ablations A1–A6 | **All PROPOSED** |
| Implementation | **None** (design-only) |
| H-S1 / H-S2 | **Unresolved** |
| E6 (verified causality) | **Post-V1**, cannot claim V1 readiness |

---

## 5. Implementation Readiness Prerequisites

Before implementation begins, these must be fixed:

1. Enforce activation norm condition (`sup_t ‖M_t‖∞ ≤ λ`) and clamp at runtime
2. Fix MDL code constants and minimum-evidence tables
3. Prepare train/validation/test splits before structural-learning experiments
4. Implement evidence-first transaction and CAS
5. Keep all experiments labeled **PROPOSED** until executed

---

## 6. Summary

The validation program is falsifiable and leakage-controlled. It does **not** claim ARDH superiority. Any future claim must cite executed results and untouched test data. V1 readiness = T1–T7 pass deterministically. Scientific validation = executed experiments with untouched test sets.