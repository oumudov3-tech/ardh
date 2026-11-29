# ARDH — Implementation Roadmap

**Status:** Design-only. Dependency-aware roadmap. Does not claim implementation has occurred.

---

## 1. Principle

Implement the smallest coherent V1 that demonstrates the computational principle, then add Post-V1 capabilities. **V1 acceptance occurs after Stage 2, not after Stage 1.**

---

## 2. Stage 0 — Foundation

**Scope:** State types, serialization, cross-layer container, provenance/certainty/status/temporal fields, invariant checks, deterministic tests.

**Exit Criterion:** State can be created, populated, serialized, checked.

**Dependencies:** None

---

## 3. Stage 1 — V1 Core

**Scope:** Typed state; twelve operator contracts; evidence ledger; nine-phase execution; activation and dynamic-variable equations; C1–C6 composition; forward prediction; basic discovery; transaction/rollback.

**Exit Criterion:** Deterministic state transformation and bounded dynamics.

**Dependencies:** Stage 0

---

## 4. Stage 2 — V1 Completion

**Scope:** Full operator binding/selection (VF2, beam); macro promotion; concept candidate pipeline and six held-out tests; `Valid(Δ)` with train/val/test split discipline; memory/versioning/recovery; T1–T7 acceptance tests.

**Exit Criterion:** **All T1–T7 pass deterministically.**

**V1 Boundary (explicitly NOT in V1):**
- Counterfactuals
- Verified causality
- Organizational learning
- Concept revision/split
- New primitives
- Unrestricted NLU
- Non-text modalities
- Mandatory LLM

**Dependencies:** Stage 1

---

## 5. Stage 3 — Post-V1 Concepts

**Scope:** Higher-order concepts (abstraction level >1), concept revision/split, analogical discovery, out-of-distribution robustness.

**Dependencies:** V1 complete (Stage 2 exit)

---

## 6. Stage 4 — Post-V1 Prediction and Causality

**Scope:** Counterfactual intervention (`do`-operations), real/simulated discriminating experiments, verified causality (`verified` status), causal model revision.

**Dependencies:** Stage 3

---

## 7. Stage 5 — Post-V1 Organizational Learning and Memory

**Scope:** Pathway/hierarchy restructuring, consolidation/rehearsal, long-term episodic replay, cross-episode generalization.

**Dependencies:** Stage 4

---

## 8. Stage 6 — Multimodal I/O

**Scope:** Vision/audio/video/sensor/code encoders and generators; optional LLM integration.

**Dependencies:** Stage 3

---

## 9. Stage 7 — Operator Synthesis

**Scope:** Typed operator language, CEGIS (counterexample-guided inductive synthesis), safety verification. **Protected core remains immutable.**

**Dependencies:** Stage 5

---

## 10. Dependency Graph

```
Stage 0
   ↓
Stage 1 → Stage 2 (V1 COMPLETE: T1–T7 pass)
           ↓
Stage 3 → Stage 4 → Stage 5 → Stage 6
                           ↘ Stage 7
```

---

## 11. Stage Details

### Stage 0 — Foundation
- Entity/Relation/Structure/Concept/Operator/Goal/Constraint/Prediction/Evidence/StateVersion ID types
- Record schemas with all fields (per `INTERNAL_STATE_AND_REPRESENTATION.md`)
- Serialization (JSON/binary)
- Cross-layer container (symbolic + hypergraph + vector)
- Invariant checks (type consistency, ID uniqueness, acyclic provenance, temporal coherence, status/gate consistency)
- Deterministic unit tests for state creation/serialization/invariants

### Stage 1 — V1 Core
- Twelve operator contracts with all fields
- Relational primitives (11 costed operations)
- Evidence ledger (append-only)
- Nine-phase execution engine
- Activation dynamics: `M_t = Σ strength(r) γ_r B_r`, Euler update, clamp
- Dynamic variables: damped Euler, saturation
- C1–C6 composition rules
- Forward prediction: model registration, scratch execution, template extraction
- Basic discovery: `compare`, `abstract` (candidate only), `generate-hypothesis`
- Transaction boundaries: evidence commit, reasoning commit/rollback, prediction post-commit, learning proposal
- Rollback to `S_t^E` (post-evidence)

### Stage 2 — V1 Completion
- VF2 typed subgraph matching (arity≤4, beam≤10, depth≤5)
- Operator selection: filter → bind → score → beam
- Macro promotion: pipeline reification, held-out validation, complexity penalty, versioning, rollback
- Concept pipeline: essentiality (FPR-based), MDL (profile v1), six held-out tests, promotion to `verified`
- `Valid(Δ)` gate: error reduction, contradiction check, complexity, regression safety, minimum evidence
- Train/val/test split discipline: `D_train` proposal, `D_val` selection (rotate after 3 uses or nested CV), `D_test` untouched
- Memory: delta logs, snapshots, versioning, contradiction policy, controlled deletion (tombstones), recovery
- T1–T7 automated with fixed seeds

### Stage 3 — Post-V1 Concepts
- Higher-order concepts (level >1)
- Concept revision: `revise-concept` primitive
- Concept split: `split-concept` primitive
- Analogical discovery: systematic cross-domain mapping
- OOD robustness: distribution shift detection, stability monitoring

### Stage 4 — Post-V1 Prediction and Causality
- Counterfactual simulation: `do`-operator, intervention on scratch state
- Discriminating experiment design: `simulate` generates intervention protocol
- Real experiment integration: `test` operator with real evidence → `verified` status
- Causal model revision: structural learning on causal models

### Stage 5 — Post-V1 Organizational Learning and Memory
- Pathway restructuring: `reorganize` primitive
- Consolidation/rehearsal: scheduled replay of consolidated items
- Long-term episodic replay: cross-episode pattern extraction
- Cross-episode generalization: transfer across task sequences

### Stage 6 — Multimodal I/O
- Vision encoder/generator
- Audio encoder/generator
- Video encoder/generator
- Sensor encoder/generator
- Code encoder/generator
- Optional LLM integration (with V1 constraints)

### Stage 7 — Operator Synthesis
- Typed operator language (signatures, pre/post, effects)
- CEGIS loop: synthesize → counterexample → verify → iterate
- Safety verification: type safety, protected core exclusion, termination, cost bounds
- `Valid(Δ)` at primitive level

---

## 12. Acceptance Criteria

An independent team must be able to:
1. Implement V1 from Stages 0–2 using only this architecture
2. Pass T1–T7 deterministically
3. Add one Post-V1 capability per stage without rewriting V1

---

## 13. Limitations

- No effort estimates
- No production scale claims
- No LLM encoder/generator maturity guarantees
- Tests must be deterministic
- No claim of scientific validation or global convergence