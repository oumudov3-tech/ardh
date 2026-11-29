# ARDH — Design Principles

**Status:** Design-only. Every ARDH mechanism must satisfy these principles. A mechanism that cannot be specified, bounded, and tested does not belong in the architecture.

---

## 1. Principles

### DP-1 Computational Honesty
No vague capability claims. Every operator, mechanism, and dynamic equation has explicit inputs, outputs, preconditions, postconditions, failure modes, and verification methods. Claims of capability require either mathematical proof or executed experimental validation.

### DP-2 Data–Computation Separation
Relations, entities, concepts, structures, predictions, and goals are **state** (passive data). Operators and dynamical equations are **computation** (active transformation). The two layers are architecturally distinct. A relation does not "compute"; an operator does not "store."

### DP-3 Mathematical Accountability
Every equation defines:
- All variables with domains and units
- Assumptions and derivation
- Numerical requirements (integration method, step size, precision)
- Stability conditions (exact and sufficient)
- Limitations and failure modes
- Test specifications

No equation appears without `dt` and units. No stability claim exceeds what is proved.

### DP-4 Explicit Capability Boundaries
Four categories are **always** distinguished:
1. **Fully Specified** — complete mathematical/algorithmic specification in this architecture
2. **V1 Implementation** — included in V1 acceptance tests (T1–T7)
3. **Later Implementation** — specified but deferred to Post-V1 stages
4. **Research-Dependent** — requires scientific validation before implementation
5. **Unresolved Scientific Question** — open problem; no mechanism specified
6. **Explicitly Excluded** — will not be part of ARDH

No Post-V1 mechanism is presented as V1. No research hypothesis is presented as established result.

### DP-5 Falsifiable Claims
Central claims have:
- Pre-registered experiments with baselines
- Defined metrics and statistical protocols
- Explicit falsification conditions
- Leakage control (train/validation/test separation)
- Status tracking (proposed/executed/passed/failed/inconclusive)

Unexecuted claims are labeled **PROPOSED, NOT EXECUTED**.

### DP-6 Controlled Adaptation
Structural change requires:
- Justification (error reduction on held-out validation)
- Complexity penalty (MDL bits)
- Versioning (prior versions retained)
- Rollback capability (offending version marked retired)
- Evidence preservation (source evidence never deleted)
- Protected core (create, invalidate, rollback are immutable)

### DP-7 Representation Pluralism with Consistency
Three representation layers are used where appropriate:
- **Symbolic** — primary records, statuses, provenance
- **Hypergraph** — entities/relations as nodes/hyperedges with role/weight annotations
- **Vector** — optional embeddings for similarity and retrieval

Cross-layer consistency is **enforced transactionally** (create/modify/refute/version update all three together). No intermediate inconsistent state is observable outside the transaction.

### DP-8 Uncertainty Discipline
Five distinct uncertainty quantities are **never substituted** for one another:

| Quantity | Domain | Role |
|----------|--------|------|
| Activation | `[0, a_max]` | Computational focus |
| Strength | `[0, 1]` | Salience/weight for dynamics |
| Certainty | `[0, 1]` | Epistemic confidence for inference |
| Probability | `[0, 1]` | Predictive event likelihood |
| Confidence | `[0, 1]` | Calibration/reliability of a prediction/model |

### DP-9 Compositional Operators
Operators compose via **typed signatures**. Procedures are reified as first-class structures. New primitive operator synthesis is separate and Post-V1 (Stage 7), requiring CEGIS and safety verification. Macro promotion (V1) creates reusable compositions, not new primitives.

### DP-10 Causal Discipline
Four categories are **strictly separated**:

| Category | Representation | Max V1 Status |
|----------|----------------|---------------|
| Correlation | `correlated-with(A,B)` | `observed`/`inferred` |
| Prediction | relation template | `predicted` |
| Causal Inference | `causes(A,B)` | `inferred`/`hypothesized` |
| Verified Causality | `causes(A,B)` | **Post-V1 only** (`verified`) |

Invariants: correlation ≠ cause; prediction ≠ fact; inference ≠ verified; simulation ≠ experiment.

---

## 2. Derived Constraints (Enforcement Mapping)

| Constraint | Enforcement Location |
|------------|---------------------|
| Complete operator contract | `OPERATOR_ARCHITECTURE.md` §2 |
| No equation without `dt`/units/stability | `DYNAMICS_AND_MATHEMATICAL_FOUNDATIONS.md` §2, §3.4, §11 |
| No concept without essentiality/MDL/6 tests | `CONCEPT_AND_KNOWLEDGE_DISCOVERY.md` §2.4–2.7 |
| No structural change without `Valid(Δ)` | `LEARNING_ARCHITECTURE.md` §4 |
| No V1 example with Post-V1 mechanisms | `COMPUTATIONAL_EXAMPLES.md` §1 (trace rules) |
| No experiment without falsification | `VALIDATION_AND_BENCHMARKS.md` §3 |
| No cross-layer inconsistency | `INTERNAL_STATE_AND_REPRESENTATION.md` §13 |
| No uncertainty conflation | `INTERNAL_STATE_AND_REPRESENTATION.md` §4.6; `DYNAMICS...` §8 |

---

## 3. Architectural Commitments

| Commitment | ARDH Position |
|------------|---------------|
| Computation unit | Operator application + explicit dynamics |
| Relations | Passive state |
| Operators | First-class verbs with complete contracts |
| Dynamics | Separate formal layer with `dt` |
| Learning | Gated, versioned, validated, rollback-capable |
| Concepts | Intentional, evidence-gated abstractions |
| Causality | Four categories; verified only Post-V1 |
| LLM | Optional I/O modality; core independent |
| Knowledge graph | Not the definition of computation |

---

## 4. Scope

This is a **design-only** architecture. Permitted artifacts:
- Pseudocode, schemas, equations, traces, test specifications

Excluded artifacts:
- Source code, build systems, GUIs, executable prototypes, benchmarks, datasets

---

## 5. Verification Checklist

- [ ] All V2 documents are self-contained (no root-level normative dependencies)
- [ ] All equations satisfy DP-3 (variables, domains, units, assumptions, derivation, stability, limitations, tests)
- [ ] All operators satisfy DP-1 and DP-9 (complete contracts; typed composition)
- [ ] V1/Post-V1 boundaries explicit in every specialized document
- [ ] Five uncertainty quantities distinct everywhere (DP-8)
- [ ] Learning gated by `Valid(Δ)` with train/val/test separation (DP-6)
- [ ] No capability claimed without specification or executed validation
- [ ] Contradiction policy preserves evidence (DP-6)
- [ ] Protected core immutable (DP-6)
- [ ] Mathematical classification table present in `DYNAMICS_AND_MATHEMATICAL_FOUNDATIONS.md` §12