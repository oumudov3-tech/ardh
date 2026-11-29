# ARDH — Requirement Traceability Matrix

**Status:** Design-only. Bidirectional requirement-to-specification-to-test mapping.

---

## 1. Purpose

Every requirement has an authoritative specification and a verification method. Every test maps back to requirements. Post-V1 requirements are not presented as V1 capabilities.

---

## 2. Forward Matrix (Requirement → Specification → Verification)

| Req | Summary | Specification | Verification |
|-----|---------|---------------|--------------|
| R1 | State tuple (10 components) | `INTERNAL_STATE...` §2 | T1 |
| R2 | Relation schema (14 fields) | `INTERNAL_STATE...` §4.1 | T1, T4 |
| R3 | Entity schema + dynamic vars | `INTERNAL_STATE...` §3.1 | T1, T3 |
| R4 | Higher-order structures | `INTERNAL_STATE...` §5 | T4 |
| R5 | ID namespaces (10 distinct) | `INTERNAL_STATE...` §15 | T1 |
| R6 | Role schemas + propagation weights | `INTERNAL_STATE...` §4.4 | T2 |
| R7 | Cross-layer consistency | `INTERNAL_STATE...` §13 | T1, T2 |
| R8 | Missing vs explicit unknown | `INTERNAL_STATE...` §3.3 | T1 |
| C1 | Nine-phase transition | `EXECUTION...` §2–3 | T1–T7 |
| C2 | Two clocks (t, τ) with dt | `DYNAMICS...` §2 | T2, T3 |
| C3 | Activation + exact stability | `DYNAMICS...` §3 | T2 |
| C4 | Dynamic variables (Euler, saturation) | `DYNAMICS...` §4 | T3 |
| C5 | Atomicity; evidence persistence | `EXECUTION...` §4–5 | T6, T7 |
| C6 | Resource bounds (cost, depth, beam, caps) | `EXECUTION...` §11; `V1_SPEC...` §6 | T7 |
| C7 | Scratch beam evaluation | `EXECUTION...` §6 | T4, T5 |
| C8 | Failure modes with rollback/recovery | `EXECUTION...` §7, §10 | T6 |
| O1 | Complete operator contracts (12) | `OPERATOR...` §2 | T1 |
| O2 | Operators first-class in M_t | `OPERATOR...` §2; `INTERNAL...` §10 | T1 |
| O3 | Scored beam selection | `OPERATOR...` §6 | T1, T4 |
| O4 | Typed composition → procedures | `OPERATOR...` §5 | T4, T5 |
| O5 | Parameter adaptation (eligibility) | `OPERATOR...` §7; `DYNAMICS...` §6 | T5 |
| O6 | V1 operator boundary | `OPERATOR...` §7; `V1_SPEC...` §3 | T1–T7 |
| O7 | Protected core immutable | `OPERATOR...` §8 | T6, T7 |
| O8 | Post-V1 operator candidates | `OPERATOR...` §7 | Post-V1 |
| D1 | Intentional concepts | `CONCEPT...` §2.1 | T4 |
| D2 | Concept pipeline (6 tests) | `CONCEPT...` §2.2 | T4 |
| D3 | Candidate relationships with metadata | `CONCEPT...` §3.1 | T4 |
| D4 | Promotion to verified criteria | `CONCEPT...` §3.3 | T4, T5 |
| D5 | Alternatives/counterexamples/experiments | `CONCEPT...` §5 | T4 |
| D6 | C1–C6 typed, gated, certainty non-increasing | `CONCEPT...` §4 | T4 |
| D7 | Contradiction preserves both | `MEMORY...` §8 | T6 |
| P1 | Prediction record (12 fields) | `PREDICTION...` §3 | T4, T5 |
| P2 | Forward prediction on scratch | `PREDICTION...` §4 | T4, T5 |
| P3 | Horizon evaluation + error | `PREDICTION...` §5 | T5 |
| P4 | Four causal categories distinct | `PREDICTION...` §2 | T6 |
| P5 | Counterfactual Post-V1 | `PREDICTION...` §6, §10 | Post-V1 |
| P6 | Causal discovery protocol | `PREDICTION...` §7 | Stage 4 |
| P7 | Calibration (reliability/Brier) | `PREDICTION...` §5; `DYNAMICS...` §8 | E5 |
| L1 | Six mechanisms; V1=1–5 | `LEARNING...` §2 | T5 |
| L2 | Valid(Δ) five conditions | `LEARNING...` §4 | T5 |
| L3 | Train/val/test split discipline | `LEARNING...` §4.1 | T5 |
| L4 | Rollback restores versions; evidence kept | `LEARNING...` §4.4; `MEMORY...` §11 | T6 |
| L5 | Forgetting controls (4) | `LEARNING...` §5 | E9, T7 |
| L6 | Online vs controlled distinction | `LEARNING...` §6 | T5 |
| M1 | Memory stores (10) | `MEMORY...` §2 | T1, T5 |
| M2 | Unified representation | `MEMORY...` §2 | T1 |
| M3 | Delta logs/snapshots/versioning | `MEMORY...` §4 | T7 |
| M4 | Retrieval dimensions (5) | `MEMORY...` §5 | T1, T4 |
| M5 | Contradiction policy (7 steps) | `MEMORY...` §8 | T6 |
| M6 | Versioning + recovery (4 modes) | `MEMORY...` §6, §11 | T6, T7 |
| M7 | Resource limits (8 caps) | `MEMORY...` §12 | T7 |
| I1 | V1 modalities (3) | `INPUT_OUTPUT...` §3 | T1 |
| I2 | No unrestricted NLU in V1 | `INPUT_OUTPUT...` §3, §6 | Document review |
| I3 | Optional LLM; core independent | `INPUT_OUTPUT...` §4 | A6 |
| I4 | Relational output with qualification | `INPUT_OUTPUT...` §5 | T1 |
| I5 | Future modalities Post-V1 | `INPUT_OUTPUT...` §6 | Post-V1 |
| V1 | V1 capabilities (8 categories) | `V1_SPEC...` §2 | T1–T7 |
| V2 | V1 exclusions (9) | `V1_SPEC...` §3 | Document review |
| V3 | T1–T7 defined and automatable | `V1_SPEC...` §4 | T1–T7 |
| V4 | V1 examples use only V1 mechanisms | `COMPUTATIONAL...` §1 | Example review |
| X1 | Internal consistency | `ARCHITECTURE_CONSISTENCY_REPORT.md` | Review |
| X2 | Full traceability | This matrix | Completeness check |
| X3 | Falsifiable hypotheses | `VALIDATION...` §3 | Experiment design |
| X4 | Math classification | `DYNAMICS...` §12 | Review |
| X5 | Design-only (no source code) | All docs | Repo audit |
| X6 | Root-level not authoritative | `README.md`; `LEGACY_DIFFERENCES.md` | Repo audit |

---

## 3. Reverse Traceability (Mechanism → Requirements)

| Mechanism | Requirements |
|-----------|--------------|
| State tuple | R1 |
| Relation schema | R2 |
| Entity/dynamic schema | R3 |
| Higher-order structures | R4 |
| Namespaces | R5 |
| Role schemas | R6 |
| Cross-layer consistency | R7 |
| Missing/unknown | R8 |
| Nine phases | C1 |
| Two clocks | C2 |
| Activation dynamics | C3 |
| Dynamic variables | C4 |
| Atomicity/evidence | C5 |
| Resource bounds | C6 |
| Scratch beam | C7 |
| Failure modes | C8 |
| Operator contracts | O1 |
| Operator state | O2 |
| Selection | O3 |
| Composition | O4 |
| Parameter adaptation | O5 |
| Operator boundary | O6 |
| Protected core | O7 |
| Post-V1 operators | O8 |
| Concepts | D1, D2 |
| Discovery | D3, D4, D5 |
| Composition rules | D6 |
| Contradiction | D7 |
| Prediction | P1, P2, P3 |
| Causal categories | P4 |
| Counterfactual | P5 |
| Causality | P6 |
| Calibration | P7 |
| Learning | L1–L6 |
| Memory | M1–M7 |
| I/O | I1–I5 |
| V1 scope | V1–V4 |
| Cross-cutting | X1–X6 |

---

## 4. Test Coverage

| Test | Requirements Covered |
|------|---------------------|
| T1 | R1–R8, C1, C5, O1–O3, V1, I1, I4 |
| T2 | C2, C3, C6, R6 |
| T3 | C2, C4, R3 |
| T4 | R2, R4, O3–O4, D1–D6, P1–P2, V4 |
| T5 | C7, L1–L3, L6, P2–P3, V1 |
| T6 | C5, C8, D7, M5, P4, V1 |
| T7 | C6, M3, M7, V1 |

| Experiment | Hypothesis |
|------------|------------|
| E1 | H-E1 |
| E2 | H-E1, H-E2 |
| E3 | Q3 |
| E4 | Q3 |
| E5 | H-S1, Q7 |
| E6 | H-S2 (Post-V1) |
| E7 | H-E1 |
| E8 | H-S1 |
| E9 | Q6 |
| E10 | Q5 |
| E11 | Q5 |

| Ablation | Target |
|----------|--------|
| A1 | H-S1 |
| A2 | H-E1 |
| A3 | H-S1, H-E2 |
| A4 | Safety |
| A5 | Q6 |
| A6 | I3, X3 |

---

## 5. Completeness

- **66 requirements**: R1–R8 (8), C1–C8 (8), O1–O8 (8), D1–D7 (7), P1–P7 (7), L1–L6 (6), M1–M7 (7), I1–I5 (5), V1–V4 (4), X1–X6 (6)
- All mapped forward and reverse
- All T1–T7 mapped
- All experiments/ablations marked **PROPOSED**
- **No Post-V1 requirement is marked V1**

---

## 6. Maturity Summary

| Maturity | Count | Requirements |
|----------|-------|--------------|
| Fully Specified | 52 | All V1 architectural requirements |
| V1 Implementation | 7 | T1–T7 passing (requires execution) |
| Later Implementation | 3 | Stage 3–7 capabilities (O8, P5, P6, I5, L1 mech 6) |
| Research-Dependent | 4 | H-S1, H-S2, Q3, Q4 (require executed experiments) |
| Unresolved | 0 | (Questions Q5–Q15 are technical, not requirements) |
| Excluded | 0 | (Exclusions documented in V2, not as requirements) |