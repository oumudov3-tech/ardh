# ARDH — Requirements

**Status:** Design-only. Numbered, traceable requirements for the complete ARDH architecture.

---

## 1. Purpose

Each requirement has a unique ID, authoritative specification location, dependencies, acceptance criteria, verification method, implementation stage, and maturity status. The traceability matrix (`REQUIREMENT_TRACEABILITY.md`) provides bidirectional mapping.

---

## 2. Requirement Format

| Field | Description |
|-------|-------------|
| ID | Unique identifier (e.g., R1, C3, O7) |
| Requirement | Description |
| Priority | High / Medium |
| Spec Location | Authoritative document and section |
| Dependencies | Other requirement IDs |
| Acceptance Criteria | Testable conditions |
| Verification Method | Mathematical proof / Algorithmic specification / Design decision / Proposed experiment / Executed experiment / Implementation result / Open research question |
| Stage | V1 / Stage 3 / Stage 4 / Stage 5 / Stage 6 / Stage 7 / Research / Excluded |
| Maturity | Fully Specified / V1 Implementation / Later Implementation / Research-Dependent / Unresolved / Excluded |

---

## 3. Categories

| Prefix | Category |
|--------|----------|
| R | Representation & State |
| C | Computation & Dynamics |
| O | Operators |
| D | Discovery (Concepts & Relationships) |
| P | Prediction & Causality |
| L | Structural Learning |
| M | Memory & Provenance |
| I | Input/Output |
| V | V1 Scope & Verification |
| X | Cross-cutting |

---

## 4. Requirements

### 4.1 Representation & State

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| R1 | State `S_t` contains 10 components: entities, typed n-ary relations, higher-order structures, constraints, goals, predictions, uncertainty, operator state, learning state, event/evidence ledger | High | `INTERNAL_STATE...` §2 | — | All 10 components defined with schemas | Design decision | V1 | Fully Specified |
| R2 | Relation record carries: ID, type, typed args, arity, strength, certainty, provenance, status, validity, operator binding, derivation, evidence ID, version, optional embedding | High | `INTERNAL_STATE...` §4.1 | R1, R5 | All fields defined with types and constraints | Design decision | V1 | Fully Specified |
| R3 | Entity record carries: ID, type, typed properties, activation, dynamic variables, optional embedding, creation/validity, status | High | `INTERNAL_STATE...` §3.1 | R1, R5 | All fields defined; dynamic variable record defined | Design decision | V1 | Fully Specified |
| R4 | Higher-order structures are reified first-class objects (concept, procedure, process, pattern, schema) and may be relation endpoints | High | `INTERNAL_STATE...` §5 | R1, R5 | Structure record defined; kinds enumerated | Design decision | V1 | Fully Specified |
| R5 | ID namespaces distinct: EntityID, RelID, StructureID, ConceptID, OperatorID, GoalID, ConstraintID, PredictionID, EvidenceID, StateVersionID | High | `INTERNAL_STATE...` §15 | R1 | Namespaces declared; no cross-namespace collision | Design decision | V1 | Fully Specified |
| R6 | Relation types declare role schemas (source/target/intermediate/context) and propagation weights for n-ary relations | High | `INTERNAL_STATE...` §4.4 | R2 | Role schema and weight schema defined | Design decision | V1 | Fully Specified |
| R7 | Symbolic, hypergraph, and vector layers cross-consistent; updated atomically in transactions | High | `INTERNAL_STATE...` §13 | R1–R4 | Create/modify/refute/version rules specified | Design decision | V1 | Fully Specified |
| R8 | Missing properties differ from explicit unknown (`⊥`) | Medium | `INTERNAL_STATE...` §3.3 | R3 | Semantics defined for both cases | Design decision | V1 | Fully Specified |

### 4.2 Computation & Dynamics

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| C1 | Transition `F` decomposes into 9 ordered phases; selection explicit | High | `EXECUTION...` §2–3 | R1, O1 | All 9 phases specified with I/O | Algorithmic spec | V1 | Fully Specified |
| C2 | Discrete step `t∈ℕ` and continuous time `τ∈ℝ₊` distinct; dynamics use explicit `dt>0` | High | `DYNAMICS...` §2 | R1 | Two clocks defined; `dt` in every equation | Design decision | V1 | Fully Specified |
| C3 | Activation uses source→target role influence, `dt`, decay `λ`, gains, status/context gates, clamp; V1 sufficient condition `0<λdt≤1 ∧ sup‖M_t‖∞≤λ` | High | `DYNAMICS...` §3 | R2, R6 | Equations derived; dimensions verified; stability facts exact | Math proof + engineering | V1 | Fully Specified |
| C4 | Dynamic variables use damped Euler: `0<λ_i dt<2` (stability), `≤1` (monotonic), saturation `[x_min,x_max]` | High | `DYNAMICS...` §4 | R3 | Scalar intervals derived; coupled convergence not claimed | Math proof | V1 | Fully Specified |
| C5 | Operator execution atomic; evidence never rolled back | High | `EXECUTION...` §4–5 | O1, C1 | Evidence transaction separate; rollback target `S_t^E` | Design decision | V1 | Fully Specified |
| C6 | Computation bounded by cost, depth, beam, state caps | High | `EXECUTION...` §11; `V1_SPEC...` §6 | C1 | All caps enumerated with values | Design decision | V1 | Fully Specified |
| C7 | Alternative trajectories use scratch copies; only committed persists | High | `EXECUTION...` §6 | C1, C5 | Beam evaluation on scratch specified | Algorithmic spec | V1 | Fully Specified |
| C8 | Failure modes have defined rollback/recovery behavior | High | `EXECUTION...` §7, §10 | C1, C5 | Table of failure→behavior complete | Design decision | V1 | Fully Specified |

### 4.3 Operators

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| O1 | Every operator has complete contract: sig, pre, post, exec, params, cost, fail, verify, adapt, reads, writes, atomicity, determinism, provenance, reliability | High | `OPERATOR...` §2 | R2, R3, R5 | 12 contracts complete; all fields populated | Design decision | V1 | Fully Specified |
| O2 | Operators are first-class state elements in `M_t` | High | `OPERATOR...` §2; `INTERNAL...` §10 | O1, R1 | Operator records in `M_t` defined | Design decision | V1 | Fully Specified |
| O3 | Selection uses scored beam on applicable bindings | High | `OPERATOR...` §6 | O1, C1 | Score formula; beam algorithm specified | Algorithmic spec | V1 | Fully Specified |
| O4 | Composition is typed and reified as procedures | High | `OPERATOR...` §5 | O1 | Pipeline validity; procedure record defined | Design decision | V1 | Fully Specified |
| O5 | Parameter adaptation uses bounded eligibility traces | High | `OPERATOR...` §7; `DYNAMICS...` §6 | O1 | Update rule; bounds; clamping | Engineering proposal | V1 | Fully Specified |
| O6 | V1 supports selection, composition, parameter adaptation, macro promotion; excludes new primitive synthesis | High | `OPERATOR...` §7; `V1_SPEC...` §3 | O1–O5 | Boundary table explicit | Design decision | V1 | Fully Specified |
| O7 | Protected core (`create`, `invalidate`, `rollback`) immutable | High | `OPERATOR...` §8 | O1 | Primitives listed; cannot be modified | Design decision | V1 | Fully Specified |
| O8 | New operator candidates are Post-V1 (Stage 7) and controlled | High | `OPERATOR...` §7; `SAFETY...` §3 | O6, O7 | Stage 7 dependency; CEGIS + safety | Research | Stage 7 | Research-Dependent |

### 4.4 Discovery (Concepts & Relationships)

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| D1 | Concepts are intentional abstractions with essential/incidental properties | High | `CONCEPT...` §2.1 | R4 | Definition; not clusters | Design decision | V1 | Fully Specified |
| D2 | Concept formation requires: repeated structure, discriminative essentiality, MDL compression, six held-out tests | High | `CONCEPT...` §2.2 | D1, O1 | Pipeline stages defined; tests enumerated | Algorithmic spec | V1 | Fully Specified |
| D3 | Candidate relationships start `hypothesized` with mandatory metadata (source, evidence, assumptions, predictions, experiment) | High | `CONCEPT...` §3.1 | R2, O1 | Metadata fields defined | Design decision | V1 | Fully Specified |
| D4 | Promotion to `verified` requires: independent evidence, consistency, held-out error reduction, counterexample survival; causal verification Post-V1 | High | `CONCEPT...` §3.3 | D3, P6 | All criteria specified | Design decision | V1 / Stage 4 | Fully Specified / Later |
| D5 | Alternatives, counterexamples, discriminating experiments explicit | High | `CONCEPT...` §5 | D3, D4 | Recording mechanism specified | Design decision | V1 | Fully Specified |
| D6 | C1–C6 are typed, preconditioned, evidence-gated; composition never increases certainty | High | `CONCEPT...` §4 | R2, R6, O1 | 6 rules with preconditions, output status, confidence formulas | Algorithmic spec | V1 | Fully Specified |
| D7 | Contradictions preserve both claims; `disputed` annotation; experiment proposed | High | `MEMORY...` §8 | R2, D3 | Policy steps enumerated | Design decision | V1 | Fully Specified |

### 4.5 Prediction & Causality

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| P1 | Predictions are records with: horizon, model version, context, assumptions, probability, confidence, uncertainty, status | High | `PREDICTION...` §3 | R1, R8 | Prediction record defined | Design decision | V1 | Fully Specified |
| P2 | Prediction generation = forward model execution on scratch state | High | `PREDICTION...` §4 | P1, O1 | Algorithm specified; template extraction defined | Algorithmic spec | V1 | Fully Specified |
| P3 | Horizon evaluation confirms/refutes/inconclusive with error metric | High | `PREDICTION...` §5 | P1, P2 | Evaluation algorithm; error formula | Algorithmic spec | V1 | Fully Specified |
| P4 | Four categories distinct: correlation, prediction, causal inference, verified causality | High | `PREDICTION...` §2 | P1, P3 | Table with representation, status, basis | Design decision | V1 | Fully Specified |
| P5 | Counterfactual simulation (do-operations) is Post-V1 (Stage 4) | High | `PREDICTION...` §6, §10 | P4, P6 | Stage 4 dependency | Research | Stage 4 | Research-Dependent |
| P6 | Causal discovery requires: temporal precedence, mechanism, confounder elimination, real discriminating experiment; V1 stops at inference | High | `PREDICTION...` §7 | P4 | Protocol specified; V1 boundary explicit | Design decision | Stage 4 | Later Implementation |
| P7 | Calibration monitored by reliability diagram + Brier score; poor calibration → model revision | Medium | `PREDICTION...` §5; `DYNAMICS...` §8 | P1, P3 | Metrics defined; revision trigger | Engineering proposal | V1 | Fully Specified |

### 4.6 Structural Learning

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| L1 | Six learning mechanisms separated; V1 implements 1–5, organizational Post-V1 (Stage 5) | High | `LEARNING...` §2 | O5, D2, P3 | Table with mechanisms, signals, V1 status | Design decision | V1 / Stage 5 | Fully Specified / Later |
| L2 | `Valid(Δ)` requires: held-out error reduction > `δ_err`, no contradiction, complexity < `κ_max`, regression safe, minimum evidence | High | `LEARNING...` §4 | L1, D2, P3 | All 5 conditions defined | Algorithmic spec | V1 | Fully Specified |
| L3 | Train/validation/test splits separated; test untouched; validation shard rotation or nested CV | High | `LEARNING...` §4.1 | L2 | Split discipline; rotation rule | Design decision | V1 | Fully Specified |
| L4 | Rollback restores versions; evidence preserved | High | `LEARNING...` §4.4; `MEMORY...` §11 | L1, M6 | Versioning; rollback algorithm | Design decision | V1 | Fully Specified |
| L5 | Forgetting controls: consolidation, eligibility decay, pruning (dependency-checked, tombstoned), stability monitoring | High | `LEARNING...` §5 | L1, L4 | All 4 controls specified | Design decision | V1 | Fully Specified |
| L6 | Online adaptation distinguished from controlled training | High | `LEARNING...` §6 | L1 | Table: speed, scope, validation, persistence, rollback | Design decision | V1 | Fully Specified |

### 4.7 Memory & Provenance

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| M1 | Memory stores: evidence ledger, working state, episodic log, relational knowledge, concepts, models, procedures, history, provenance, learning history | High | `MEMORY...` §2 | R1 | 10 stores enumerated with content/role | Design decision | V1 | Fully Specified |
| M2 | Unified representation across all stores | High | `MEMORY...` §2 | M1, R7 | Single representation specified | Design decision | V1 | Fully Specified |
| M3 | Delta logs/snapshots/versioning avoid full copies | High | `MEMORY...` §4 | M1 | Transition entry = delta; snapshot period | Design decision | V1 | Fully Specified |
| M4 | Retrieval by type, structure, similarity, activation, provenance | High | `MEMORY...` §5 | M1 | Retrieval dimensions specified | Algorithmic spec | V1 | Fully Specified |
| M5 | Contradiction policy preserves evidence and claims | High | `MEMORY...` §8 | M1, D7 | 7-step policy enumerated | Design decision | V1 | Fully Specified |
| M6 | Versioning and recovery defined | High | `MEMORY...` §6, §11 | M1, L4 | Versioned on structural change; 4 recovery modes | Design decision | V1 | Fully Specified |
| M7 | Resource limits enforced | High | `MEMORY...` §12; `V1_SPEC...` §6 | M1 | 8 caps with V1 values | Design decision | V1 | Fully Specified |

### 4.8 Input/Output

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| I1 | V1 supports structured tables, mathematical expressions, restricted formal text | High | `INPUT_OUTPUT...` §3 | R1, C1 | 3 modalities with interpretation/generation | Design decision | V1 | Fully Specified |
| I2 | Unrestricted NLU is not claimed in V1 | High | `INPUT_OUTPUT...` §3, §6 | I1 | Explicit exclusion in modality table | Design decision | V1 | Excluded |
| I3 | LLM is optional interpreter/generator; core independent | High | `INPUT_OUTPUT...` §4 | I1 | 4 constraints listed | Design decision | V1 | Fully Specified |
| I4 | Output content from relational computation; qualification by status | High | `INPUT_OUTPUT...` §5 | C1, P1 | Qualification table; provenance on output | Design decision | V1 | Fully Specified |
| I5 | Future modalities (image, audio, video, sensor, code) are Post-V1 (Stage 6) research modules | Medium | `INPUT_OUTPUT...` §6 | I1 | Stage 6 dependency | Research | Stage 6 | Research-Dependent |

### 4.9 V1 Scope & Verification

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| V1 | V1 demonstrates: state, 12 operators, bounded dynamics, discovery, forward prediction, gated learning, contradiction handling, reproducibility | High | `V1_SPEC...` §2 | All V1 reqs | All §2 capabilities implemented | Executed experiment | V1 | V1 Implementation |
| V2 | V1 explicitly excludes: new primitives, higher concepts, concept revision, counterfactuals, verified causality, organizational learning, unrestricted NLU, non-text modalities, mandatory LLM | High | `V1_SPEC...` §3 | V1 | Exclusion table complete | Design decision | V1 | Fully Specified |
| V3 | T1–T7 defined and automatable with fixed seeds | High | `V1_SPEC...` §4 | V1 | 7 tests with deterministic criteria | Executed experiment | V1 | V1 Implementation |
| V4 | V1 examples use only V1 mechanisms | High | `COMPUTATIONAL...` §1 | All V1 reqs | 8 examples; trace rules enforced | Design decision | V1 | Fully Specified |

### 4.10 Cross-cutting

| ID | Requirement | Priority | Spec Location | Dependencies | Acceptance Criteria | Verification | Stage | Maturity |
|----|-------------|----------|---------------|--------------|---------------------|--------------|-------|----------|
| X1 | All architecture documents internally consistent and self-contained | High | `ARCHITECTURE_CONSISTENCY_REPORT.md` | All | Audit passes all checks | Review | V1 | Fully Specified |
| X2 | Every requirement maps to mechanism, specification, and test | High | `REQUIREMENT_TRACEABILITY.md` | All | Bidirectional matrix complete | Review | V1 | Fully Specified |
| X3 | Central hypotheses falsifiable with leakage control | High | `VALIDATION...` §3 | V3, L3 | Pre-registration; splits; status tracking | Design decision | V1 | Fully Specified |
| X4 | Mathematical content classified (established/engineering/hypothesis) | High | `DYNAMICS...` §12 | C3, C4 | Classification table present | Review | V1 | Fully Specified |
| X5 | No implementation source code in design documents | High | All docs | — | Repo audit confirms | Repo audit | V1 | Fully Specified |
| X6 | Root-level documents not authoritative | High | `README.md` | — | Authority statement in README | Repo audit | V1 | Fully Specified |

---

## 5. Summary

**Total: 66 requirements** (R1–R8: 8, C1–C8: 8, O1–O8: 8, D1–D7: 7, P1–P7: 7, L1–L6: 6, M1–M7: 7, I1–I5: 5, V1–V4: 4, X1–X6: 6)

All requirements have forward and reverse traceability in `REQUIREMENT_TRACEABILITY.md`.