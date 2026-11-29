# ARDH — Vision and Foundations

**Status:** Design-only. This is the foundational entry point for the complete ARDH architecture.

---

## 1. What ARDH Fundamentally Is

ARDH (Adaptive Relational Dynamics Intelligence) is an independent computational architecture whose central principle is:

> **CP-ARDH:** Intelligence is implemented as discrete operator-driven transformation of a typed relational state, coupled with bounded continuous-time activation and dynamic-variable processes. Learning is justified, versioned modification of state, concepts, operators, and procedures, gated by held-out validation.

This principle is realized through three foundational commitments:

1. **Data ≠ Computation** — Relations, entities, concepts, structures are passive state. Operators and dynamical equations perform computation.
2. **Computation = Operator Application** — Every state change is mediated by an executable operator with declared signature, preconditions, postconditions, failure modes, and verification.
3. **Dynamics = Separate Formal Layer** — Activation spread and dynamic-variable integration run on fixed `dt` with explicit stability conditions, independent of operator execution.

ARDH is **not**:
- An LLM-centered architecture
- A knowledge graph with a rule engine
- A conventional neural network (feedforward, recurrent, transformer)
- A graph neural network
- A symbolic logic prover
- A production system

It is a **new computational primitive**: a typed relational state machine with continuous-time activation dynamics, explicit operator semantics, and gated structural self-modification.

---

## 2. What Constitutes Computation in ARDH

### 2.1 Computational Unit

The atomic computational unit is **operator application** on a binding:

```
o(binding, S_t) → (ΔS, outcome)
```

Where:
- `o ∈ 𝒪` is an operator from the operator set
- `binding` matches the operator's input signature to state elements
- `S_t` is the current state
- `ΔS` is the state delta (relational primitives)
- `outcome ∈ {ok, fail}`

### 2.2 Internal Computational Operation

An internal computational operation consists of:

1. **Selection** — filtering applicable operators by type match, activation thresholds, epistemic status, and precondition satisfaction
2. **Binding** — typed subgraph isomorphism (VF2) finding concrete state elements for operator parameters
3. **Scoring** — `score = w_g·GP − w_c·VC − w_κ·cost + w_h·HB` (goal progress, violation cost, complexity cost, historical benefit)
4. **Beam Evaluation** — top-k candidates executed on scratch copies
5. **Execution** — atomic application of relational primitives (`create`, `strengthen`, `weaken`, `reclassify`, `compose`, `split`, `merge`, `reverse`, `invalidate`, `generalize`, `replace`)
6. **Dynamic Sub-step** — Euler integration of activation and dynamic variables over `dt`
7. **Validation** — postcondition and hard constraint checking; commit or rollback
8. **Learning Proposal** — gated structural change validated on held-out data

### 2.3 Thinking Process

A thinking process in ARDH is a **multi-step operator sequence** (pipeline) that:
- Transforms the relational state toward a goal pattern
- Uses dynamics to propagate relevance and activate relevant structures
- Generates and evaluates predictions
- Learns from prediction errors via `Valid(Δ)`
- Maintains full provenance and version history

There is no separate "inference engine" — thinking **is** the operator-driven transformation of state.

---

## 3. Complete Target Architecture vs. V1 Implementation

This architecture specifies the **complete intended ARDH system**. Not all capabilities are implementable in V1.

### 3.1 Fully Specified Architectural Capabilities

These mechanisms are completely specified in this architecture (all 22 documents):

| Capability | Specification Location |
|------------|------------------------|
| Typed relational state (10 components) | `INTERNAL_STATE_AND_REPRESENTATION.md` |
| 12 built-in operators with complete contracts | `OPERATOR_ARCHITECTURE.md` |
| Nine-phase execution lifecycle | `EXECUTION_AND_REASONING_LIFECYCLE.md` |
| Activation dynamics (source→target, role-aware) | `DYNAMICS_AND_MATHEMATICAL_FOUNDATIONS.md` §3 |
| Dynamic variable dynamics (damped Euler) | `DYNAMICS_AND_MATHEMATICAL_FOUNDATIONS.md` §4 |
| Six learning mechanisms | `LEARNING_ARCHITECTURE.md` §2 |
| Structural gate `Valid(Δ)` | `LEARNING_ARCHITECTURE.md` §4 |
| Versioning, rollback, consolidation | `LEARNING_ARCHITECTURE.md` §5; `MEMORY_AND_PROVENANCE.md` |
| Concept formation (essentiality, MDL, 6 tests) | `CONCEPT_AND_KNOWLEDGE_DISCOVERY.md` §2 |
| C1–C6 typed composition rules | `CONCEPT_AND_KNOWLEDGE_DISCOVERY.md` §4 |
| Prediction generation and horizon evaluation | `PREDICTION_AND_CAUSAL_REASONING.md` §4–5 |
| Four causal categories (correlation→verified) | `PREDICTION_AND_CAUSAL_REASONING.md` §2 |
| Evidence ledger, provenance, contradiction policy | `MEMORY_AND_PROVENANCE.md` |
| Modality pipeline (structured, math, restricted text) | `INPUT_OUTPUT_ARCHITECTURE.md` |
| Protected core (create, invalidate, rollback) | `SAFETY_AND_SELF_MODIFICATION.md` |

### 3.2 V1 Implementation Capabilities

These are the **minimum coherent subset** that demonstrates the computational principle and passes acceptance tests T1–T7:

| V1 Capability | Test |
|---------------|------|
| State creation and deterministic operator transformation | T1 |
| Bounded activation propagation (source→target, `dt`, decay, clamp) | T2 |
| Bounded dynamic variables (Euler, damping, saturation) | T3 |
| C1–C6 relation discovered, predicted, evaluated, promoted/refuted | T4 |
| Prediction error drives at least one `Valid(Δ)` structural change | T5 |
| Observed contradiction → neither auto-invalidated; experiment proposed | T6 |
| Resource caps and cost budget enforced; rollback preserves evidence | T7 |

**V1 Exclusions (explicitly not in V1):**
- New primitive operator synthesis
- Higher-order concepts (abstraction level >1)
- Concept revision/splitting
- Counterfactual simulation (`do`-operations)
- Verified real-world causality (requires discriminating experiment)
- Organizational learning (pathway/hierarchy restructuring)
- Unrestricted natural language understanding
- Image/audio/video/sensor/code modalities
- Mandatory LLM dependency
- Long-term episodic replay and cross-episode generalization

### 3.3 Later Implementation Capabilities (Post-V1 Stages)

| Stage | Capability | Dependency |
|-------|------------|------------|
| 3 | Higher-order concepts, revision/split, analogical discovery, OOD robustness | V1 complete |
| 4 | Counterfactual intervention, real/simulated discriminating experiments, verified causality, causal model revision | Stage 3 |
| 5 | Pathway restructuring, consolidation/rehearsal, long-term episodic replay, cross-episode generalization | Stage 4 |
| 6 | Vision/audio/video/sensor/code encoders/generators; optional LLM | Stage 3 |
| 7 | Typed operator language, CEGIS synthesis, safety verification | Stage 5 |

### 3.4 Research-Dependent Capabilities

| Capability | Required Validation |
|------------|---------------------|
| Gated structural learning advantage (H-S1) | E8, A1 executed |
| Verified-causal selection advantage (H-S2) | E6 executed (Post-V1) |
| Level-1 concept generalization (Q3) | E4 executed |
| Operator synthesis safety (Q4) | Stage 7 research |
| Scalability of bounded matching/propagation (Q5) | E10 executed |
| Stability-plasticity tuning (Q6) | E9, A5 executed |
| Calibration under distribution shift (Q7) | E5 executed |

### 3.5 Unresolved Scientific Questions

See `OPEN_RESEARCH_QUESTIONS.md` for the complete list (Q1–Q15). These are **open problems** — no mechanism is specified in this architecture.

### 3.6 Explicitly Excluded Capabilities

| Capability | Reason |
|------------|--------|
| Global convergence proof for coupled hybrid system | Mathematically unjustified; boundedness by construction only |
| Unrestricted primitive synthesis without safety verification | Violates DP-6 (Controlled Adaptation) |
| Knowledge graph as definition of computation | Violates CP-ARDH commitment 1 |
| LLM as reasoning engine | Violates CP-ARDH commitment 2 |
| Conflation of activation/strength/certainty/probability/confidence | Violates DP-8 (Uncertainty Discipline) |
| Auto-invalidation of contradictions | Violates contradiction policy (evidence preservation) |

---

## 4. How Intelligence Emerges

In ARDH, intelligence is not a property of any single mechanism. It emerges from the **interaction** of:

1. **Relational representation** — structured, typed, n-ary, with explicit roles and epistemic statuses
2. **Operator composition** — typed, verified pipelines reified as procedures; macro promotion with held-out validation
3. **Activation dynamics** — role-aware propagation focuses computation on goal-relevant structures
4. **Prediction and error** — forward models generate expectations; error drives structural learning
5. **Gated self-modification** — `Valid(Δ)` ensures only validated, non-contradictory, minimally complex changes commit
6. **Provenance and versioning** — every conclusion traces to evidence; rollback enables safe exploration

This is a **constructive architecture**: intelligence is built from these mechanisms, not assumed.

---

## 5. Classification of Claims

Every claim in this architecture is classified:

| Class | Content | Status |
|-------|---------|--------|
| **Established Mathematics** | Linear systems, spectral radius, Jordan forms, explicit Euler, Brier score, VF2, MDL prefix-free coding | Verified by mathematics |
| **Established Algorithms** | Beam search, eligibility traces, typed subgraph matching, nested cross-validation | Verified by computer science |
| **Engineering Proposals** | State tuple, role-aware influence matrices, nine-phase transition, `Valid(Δ)`, six learning mechanisms, operator contracts, versioned CAS, contradiction policy | Specified; implementation validates |
| **Research Hypotheses** | H-S1, H-S2; Q1–Q7; convergence/scaling claims | Unexecuted; require experiments |

**No decorative mathematics. No unexecuted experiment is a result.**