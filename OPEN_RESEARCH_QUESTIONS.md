# ARDH — Open Research Questions

**Status:** Design-only. These questions are unresolved. None is answered by documentation alone.

---

## 1. Scientific Questions

### Q1 (H-S1) — Structural Learning Advantage
**Does gated structural learning improve held-out relational performance over parameter-only/static baselines?**
- Status: Unresolved
- Validation: E8, A1 proposed
- Dependency: V1 complete + executed experiments

### Q2 (H-S2) — Causal Distinction Advantage
**Can verified-causal selection improve interventional outcomes?**
- Status: Unresolved; Post-V1
- Validation: E6 proposed (Stage 4)
- Dependency: Stage 4 complete + real/simulated interventions

### Q3 — Concept Generalization
**Do level-1 concepts generalize better than clustering/nearest neighbor?**
- Status: Unresolved
- Validation: E4 proposed
- Dependency: V1 complete + executed experiments

### Q4 — Operator Synthesis
**Can genuinely new primitives be synthesized safely?**
- Status: Post-V1 (Stage 7)
- Validation: Stage 7 research + CEGIS + safety verification
- Not answerable in V1

### Q5 — Scalability
**Do bounded matching and propagation remain tractable at scale?**
- Status: Unresolved
- Validation: E10 proposed
- Dependency: Implementation + scaling experiments

### Q6 — Stability-Plasticity
**How should consolidation, eligibility decay, and complexity be tuned?**
- Status: Unresolved
- Validation: E9, A5 proposed
- Dependency: V1 complete + executed experiments

### Q7 — Calibration
**Are certainty/probability calibrated under distribution shift?**
- Status: Unresolved
- Validation: E5 proposed
- Dependency: V1 complete + OOD experiments

---

## 2. Technical Questions (Implementation-Dependent)

### Q8 — Cross-Layer Consistency Efficiency
Implementation and performance question. How to efficiently maintain symbolic/hypergraph/vector consistency at scale?

### Q9 — Contradiction Cascade Cost
`D_prov_max = 20` (provenance depth cap) is a heuristic. What is the optimal bound?

### Q10 — Selection Heuristic Adequacy
Beam scoring weights (`w_g, w_c, w_κ, w_h`) may require domain shaping. How to set/adapt them?

### Q11 — Beam Adequacy
Tradeoff between breadth (beam width) and budget. Is beam=5 sufficient for non-trivial problems?

### Q12 — Rollback Cycling
Repeated rollback on same goal may cycle. Needs stuck detection and forced exploration.

### Q13 — Dynamic Variable Coupling
Scalar stability (`0 < λ_i dt < 2`) does not guarantee coupled stability. Practical impact?

### Q14 — MDL Vocabulary Dependence
Code lengths depend on `|RelVocab|`, `|TypeVocab|`, `|RoleVocab|`. How to handle vocabulary growth?

### Q15 — VF2 Completeness vs. Budget
VF2 with arity≤4, beam≤10, depth≤5 is incomplete for large graphs. Missed bindings impact?

---

## 3. Relationship to Prior Work

ARDH combines established methods:
- Relational representations (knowledge graphs, semantic networks)
- Graph transformations (rule-based systems, graph rewriting)
- Spreading activation (cognitive architectures, neural networks)
- Eligibility traces (reinforcement learning)
- Beam search (planning, parsing)
- Prediction-error learning (predictive coding, active inference)
- Structural causal models (causal inference)

**The integration is an engineering proposal. Novelty and superiority are research hypotheses (H-S1, H-S2).**

---

## 4. Validation Map

| Question | Method |
|----------|--------|
| Q1 (H-S1) | E8, A1 |
| Q2 (H-S2) | E6 (Post-V1) |
| Q3 | E4 |
| Q4 | Stage 7 research |
| Q5 | E10 |
| Q6 | E9, A5 |
| Q7 | E5 |
| Q8–Q12 | Implementation tests |
| Q13 | Implementation tests |
| Q14 | Implementation tests |
| Q15 | Implementation tests |

---

## 5. Epistemic Statement

**No mechanism is claimed scientifically unprecedented. Claims of superiority require executed experiments. Documentation alone does not validate the architecture.**

All experiments in `VALIDATION_AND_BENCHMARKS.md` are **PROPOSED, NOT EXECUTED**. No result is claimed. H-S1/H-S2 remain unresolved. E6 is Post-V1 and cannot be used to claim V1 readiness.