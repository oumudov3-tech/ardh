# ARDH — System Architecture

**Status:** Design-only. High-level architecture showing subsystem relationships and data flows.

---

## 1. System Overview

ARDH is a **single integrated computational system** with the following subsystems:

```
┌─────────────────────────────────────────────────────────────────┐
│                      ARDH CORE SYSTEM                           │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   STATE      │  │  OPERATORS   │  │    DYNAMICS          │  │
│  │  (10 parts)  │◄─│  (12 built-in)│  │  Activation + DynVar │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                     │              │
│         ▼                 ▼                     ▼              │
│  ┌────────────────────────────────────────────────────────┐   │
│  │           EXECUTION ENGINE (9 phases)                   │   │
│  │  Interpret → Select&Bind → Execute → Dynamic →         │   │
│  │  Propagate → Validate → Resolve → Learn → Record       │   │
│  └────────────────────────┬───────────────────────────────┘   │
│                           │                                     │
│         ┌─────────────────┼─────────────────┐                  │
│         ▼                 ▼                 ▼                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │   MEMORY    │  │  LEARNING   │  │  PREDICTION │            │
│  │  & PROV.    │  │  (6 mech)   │  │  & CAUSALITY│            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
│         │                 │                 │                  │
│         └─────────────────┼─────────────────┘                  │
│                           ▼                                     │
│  ┌────────────────────────────────────────────────────────┐   │
│  │           CONCEPT & KNOWLEDGE DISCOVERY                 │   │
│  │  Essentiality • MDL • C1–C6 • 6 Held-out Tests         │   │
│  └────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                      I/O SUBSYSTEM                              │
│  Structured • Math • Restricted Text • (Optional LLM)          │
│  Post-V1: Vision • Audio • Video • Sensor • Code               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Subsystem Responsibilities and Interfaces

### 2.1 State Subsystem (`INTERNAL_STATE_AND_REPRESENTATION.md`)

**Responsibility:** Defines the complete internal state `S_t` and all record schemas.

**Components:**
- `E_t` — Entities (properties, activation, dynamic variables, embeddings)
- `R_t` — Typed n-ary relations (strength, certainty, provenance, status, version)
- `H_t` — Higher-order structures (concepts, procedures, processes, patterns, schemas)
- `C_t` — Constraints (decidable predicates, hard/soft, violation costs)
- `G_t` — Goals (target patterns, horizon, priority, satisfaction)
- `P_t` — Predictions (horizon, model version, probability, confidence, uncertainty)
- `U_t` — Uncertainty (intervals/distributions over certainty, predictions, operator effects)
- `M_t` — Operator state (loaded operators, parameters, inference rules, forward models, reliability)
- `L_t` — Learning state (adaptation traces, version history, consolidation, proposals)
- `T_t` — Event/evidence ledger (append-only: evidence, transitions, resolutions, commits)

**Interfaces:**
- Read by: Operators, Dynamics, Execution, Learning, Prediction, Discovery, Memory
- Written by: Execution (Phases 1, 3, 4, 5, 6, 8, 9), Learning (Phase 8 commit)

**Dependencies:** None (foundational)

---

### 2.2 Operator Subsystem (`OPERATOR_ARCHITECTURE.md`)

**Responsibility:** Defines all computational verbs — their contracts, selection, composition, adaptation.

**Components:**
- 12 built-in operators with complete contracts
- Relational primitives (11 costed atomic operations)
- Selection algorithm (filter → bind → score → beam)
- Composition (pipelines → procedures → macros)
- Parameter adaptation (eligibility traces)
- Protected core (`create`, `invalidate`, `rollback`)

**Interfaces:**
- Reads: `S_t` (via `reads` set in contract)
- Writes: `S_t` (via `writes` set in contract)
- Called by: Execution Engine (Phase 3)
- Managed by: Operator State `M_t` (loading, reliability tracking, versioning)

**Dependencies:** State (R1–R8), Execution (C1, C5, C7)

---

### 2.3 Dynamics Subsystem (`DYNAMICS_AND_MATHEMATICAL_FOUNDATIONS.md`)

**Responsibility:** Defines continuous-time processes on discrete steps.

**Components:**
- Activation propagation (source→target, role-aware, `dt`, decay, gates, clamp)
- Dynamic variable integration (damped Euler, saturation, scalar stability)
- Prediction error signals
- Parameter adaptation rules
- Structural gate `Valid(Δ)`
- Uncertainty propagation (certainty, prediction, calibration)
- Composition confidence (C1–C6)
- Exact stability facts + V1 sufficient condition

**Interfaces:**
- Reads: `R_t` (strength, certainty, status, role schemas), `E_t` (dynamic variables)
- Writes: `E_t.act`, `E_t.dyn`, derived strengths/certainties
- Called by: Execution Engine (Phase 4)
- Parameters from: `M_t` (operator reliability), `L_t` (adaptation traces)

**Dependencies:** State (R2, R3, R6), Operators (O1, O5)

---

### 2.4 Execution Engine (`EXECUTION_AND_REASONING_LIFECYCLE.md`)

**Responsibility:** Orchestrates the nine-phase transition `F = φ9 ∘ ... ∘ φ1`.

**Phases:**
| Phase | Transaction | Key Action |
|-------|-------------|------------|
| 1 Interpret | Evidence | Commit observed assertions to `T_t`, `R_t` |
| 2 Select & Bind | — | Filter, bind (VF2), score, beam select |
| 3 Execute | Reasoning (tentative) | Apply operator primitives on working copy |
| 4 Dynamic Sub-step | Reasoning | Euler integration of activation + dynamic vars |
| 5 Propagate | Reasoning | Update derived strengths/certainties, constraint costs |
| 6 Validate | **Reasoning commit** | Check postconditions, hard constraints, contradictions |
| 7 Resolve Predictions | Post-commit | Evaluate matured predictions; compute error |
| 8 Learn | Learning proposal | Propose `Δ`; evaluate on `D_val`; `Valid(Δ)` gate; CAS commit |
| 9 Record | Append-only | Log transition, update learning state |

**Interfaces:**
- Coordinates all subsystems
- Manages transaction boundaries (evidence, reasoning, prediction, learning, record)
- Enforces atomicity, rollback, CAS concurrency

**Dependencies:** All subsystems

---

### 2.5 Memory & Provenance Subsystem (`MEMORY_AND_PROVENANCE.md`)

**Responsibility:** Manages all persistent stores, evidence, versioning, contradiction, recovery.

**Stores (10):**
1. Working state (`S_t`)
2. Evidence ledger (append-only, never auto-deleted)
3. Episodic experience (transition deltas)
4. Relational knowledge (`R_t`)
5. Concepts (`H_t` kind concept)
6. Predictive models (`H_t`/`M_t`)
7. Procedural memory (procedures/macros)
8. Operator history (`M_t`/`L_t`)
9. Failed hypotheses (`refuted` records)
10. Verified discoveries (`verified` items)
11. Provenance (`provenance`, `derived_from`)
12. Learning history (`L_t`)

**Policies:**
- Contradiction: preserve both, `disputed`, propose experiment
- Deletion: candidates only, dependency-checked, tombstoned
- Recovery: rollback, snapshot+replay, structural degradation rollback

**Interfaces:**
- Called by: Execution (Phases 1, 6, 7, 8, 9), Learning (commit/rollback)
- Provides: Retrieval (type, structure, similarity, activation, provenance)

**Dependencies:** State (R1–R8), Learning (L4), Discovery (D7)

---

### 2.6 Learning Subsystem (`LEARNING_ARCHITECTURE.md`)

**Responsibility:** Six gated, versioned learning mechanisms.

| # | Mechanism | Changes | Signal | V1 |
|---|-----------|---------|--------|----|
| 1 | Parameter adaptation | params, strength, certainty | prediction error, goal progress, constraint sat. | ✓ |
| 2 | Relational learning | create/reclassify/refute relations | evidence, error, contradiction | ✓ |
| 3 | Concept learning | create level-1 candidate concepts | coverage, essentiality, MDL, tests | ✓ |
| 4 | Operator learning | params, macro promotion | success/failure, cost | ✓ |
| 5 | Procedure learning | pipelines/macros | goal progress, reuse | ✓ |
| 6 | Organizational learning | pathway/hierarchy restructuring | weighted error/violation/redundancy | Stage 5 |

**Gate:** `Valid(Δ)` = error reduction on `D_val` ∧ no contradiction ∧ complexity < `κ_max` ∧ regression safe ∧ minimum evidence

**Interfaces:**
- Proposes from: `D_train` (Phase 8)
- Evaluates on: `D_val` (controlled simulation)
- Commits via: CAS on `StateVersionID`
- Records in: `L_t`, `T_t` (learning_commit)

**Dependencies:** State, Operators, Dynamics, Prediction, Discovery, Memory

---

### 2.7 Prediction & Causality Subsystem (`PREDICTION_AND_CAUSAL_REASONING.md`)

**Responsibility:** Forward prediction, horizon evaluation, causal reasoning.

**Components:**
- Predictive models (in `H_t` kind schema/transformation, or `M_t` forward rules)
- Prediction records (horizon, model version, probability, confidence, uncertainty)
- Template extraction from scratch simulation
- Horizon evaluation (confirmed/refuted/inconclusive + error)
- Four causal categories (correlation → prediction → causal inference → verified causality)
- Counterfactual simulation (Stage 4)
- Model revision via structural learning

**Interfaces:**
- Called by: Execution (Phase 7), Learning (error signal), Discovery (residuals)
- Reads: `S_t`, `H_t`, `M_t`
- Writes: `P_t`, error signals to `L_t`

**Dependencies:** State, Dynamics, Operators, Learning

---

### 2.8 Concept & Knowledge Discovery (`CONCEPT_AND_KNOWLEDGE_DISCOVERY.md`)

**Responsibility:** Concept formation, relationship discovery, typed composition.

**Pipeline:**
Structure extraction → Repeated-pattern detection → Candidate signature → Essential/incidental analysis → MDL compression → Candidate concept → **Six held-out tests** → Verified concept or rejected

**Composition Rules C1–C6:**
| Rule | Input | Output | Status | Confidence |
|------|-------|--------|--------|------------|
| C1 Transitive | `R(x,y), R(y,z)` | `R(x,z)` | inferred | `min(c1,c2)·rel` |
| C2 Functional | `f(x,y), g(y,z)` | `g∘f(x,z)` | inferred | `c1·c2·rel` |
| C3 Inverse | `R(x,y)` | `R⁻¹(y,x)` | inferred | `c1·rel` |
| C4 Causal chain | `causes(x,y), causes(y,z)` | `causes(x,z)` | hypothesized | `c1·c2·0.5` |
| C5 Spatial | `contains(a,b), contains(b,c)` | `contains(a,c)` | inferred | `min(c1,c2)·rel` |
| C6 Analogical | `R(a,b), sim(a,a'), sim(b,b')` | `R(a',b')` | hypothesized | `c1·c2·sim·0.3` |

**Interfaces:**
- Called by: Operators `abstract`, `specialize`, `compose`, `generate-hypothesis`, `compare`
- Reads: `R_t`, `H_t`, `E_t`
- Writes: `H_t` (concepts), `R_t` (composed relations), `L_t` (candidates)

**Dependencies:** State, Operators, Memory, Learning

---

### 2.9 I/O Subsystem (`INPUT_OUTPUT_ARCHITECTURE.md`)

**Responsibility:** Modality-specific interpretation at edge; modality-agnostic core.

**Pipeline:**
`Raw input → Interpreter → Candidate observed assertions → Phase 1 → S_t`
`S_t → Core F → Relational results → Generator → Raw output`

**V1 Modalities:**
| Modality | Interpretation | Output |
|----------|----------------|--------|
| Structured tables | Rows→entities, cols→properties, FKs→relations | Tables/JSON/CSV |
| Mathematical expressions | Symbolic parser → entities/relations | Symbolic/LaTeX/value |
| Restricted formal text | Controlled deterministic grammar | Controlled text |
| Unrestricted NL | **Post-V1 (Stage 6)** | — |
| Image/Audio/Video/Sensor/Code | **Post-V1 (Stage 6)** | — |

**LLM Integration (Optional):**
- Core computes without LLM
- LLM output enters as `observed` with `certainty<1` and provenance
- LLM cannot bypass operator selection, dynamics, or learning
- Fallback: symbolic parsers only

**Dependencies:** State, Execution (Phase 1), Operators (`relate`)

---

### 2.10 Safety & Self-Modification (`SAFETY_AND_SELF_MODIFICATION.md`)

**Responsibility:** Defines boundaries for self-modification and protected core.

**Protected Core (Immutable):**
- `create` primitive
- `invalidate` primitive
- `rollback` meta-operation

**Self-Modification Gates:**
| Capability | Gate | Stage |
|------------|------|-------|
| Parameter adaptation | Bounded eligibility traces | V1 |
| Procedure composition | Typed pipeline validity | V1 |
| Macro promotion | Held-out validation + complexity penalty + versioning + rollback | V1 |
| Operator behavior revision | **Not V1** — requires safety verification | Stage 7 |
| New primitive synthesis | **Not V1** — CEGIS + safety verification | Stage 7 |
| Organizational restructuring | **Not V1** — `Valid(Δ)` at pathway level | Stage 5 |

**Validation Requirements for Structural Change:**
1. `Valid(Δ)` on held-out data
2. No contradiction with verified knowledge
3. Complexity (MDL bits) < `κ_max`
4. Regression safety on protected metrics
5. Minimum evidence for mechanism
6. CAS commit on versioned state
6. Rollback capability (offending version retired)

**Dependencies:** All subsystems (cross-cutting)

---

## 3. Data Flow Summary

```
INPUT
  │
  ▼
Phase 1: INTERPRET ──► Evidence Ledger (append-only)
  │
  ▼
Phase 2: SELECT & BIND ──► Operator + Binding (beam on scratch)
  │
  ▼
Phase 3: EXECUTE ──► Working State Delta (operator primitives)
  │
  ▼
Phase 4: DYNAMIC SUB-STEP ──► Activation + Dynamic Variables (Euler)
  │
  ▼
Phase 5: PROPAGATE ──► Derived Strengths/Certainties + Constraint Costs
  │
  ▼
Phase 6: VALIDATE ──► COMMIT or ROLLBACK (to post-evidence state)
  │              │
  │              └─► Evidence PRESERVED in both cases
  │
  ▼
Phase 7: RESOLVE PREDICTIONS ──► Prediction Status + Error Signals
  │
  ▼
Phase 8: LEARN ──► Propose Δ → Evaluate on D_val → Valid(Δ)? → CAS Commit
  │
  ▼
Phase 9: RECORD ──► Transition Log + Learning State Update
  │
  ▼
OUTPUT (from committed relational results)
```

---

## 4. Cross-Subsystem Invariants

| Invariant | Enforced By |
|-----------|-------------|
| Evidence never deleted | Memory (Phase 1 commit; Phase 6 rollback target) |
| Cross-layer consistency | State (§13): symbolic/hypergraph/vector updated atomically |
| Uncertainty quantities distinct | State (§4.6) + Dynamics (§8) + all operators |
| Operator contracts complete | Operators (§2): all 12 contracts with all fields |
| `Valid(Δ)` gate on all structural change | Learning (§4) + Execution (Phase 8) |
| V1/Post-V1 boundary explicit | Every specialized document §V1 Boundary |
| Contradiction ≠ failure | Execution (§4.5) + Memory (§8) |
| Provenance acyclic | State (§4.3, §12) + Memory (§10) |
| Version monotonicity | State (§10, §11) + Memory (§6) + Learning (§4.4) |

---

## 5. Implementation Stages and Subsystem Maturity

| Subsystem | V1 (Stages 0–2) | Stage 3 | Stage 4 | Stage 5 | Stage 6 | Stage 7 |
|-----------|-----------------|---------|---------|---------|---------|---------|
| State | ✓ Complete | — | — | — | — | — |
| Operators (12) | ✓ Complete | — | — | — | — | +synthesis |
| Dynamics | ✓ Complete | — | — | — | — | — |
| Execution | ✓ Complete | — | — | — | — | — |
| Memory/Provenance | ✓ Complete | — | — | +episodic replay | — | — |
| Learning (1–5) | ✓ Complete | — | — | +mech 6 | — | — |
| Prediction | ✓ Forward only | — | +counterfactual | +verified causality | — | — |
| Discovery | ✓ Level-1 concepts | +higher-order | — | — | — | — |
| I/O | ✓ 3 modalities | — | — | — | +5 modalities | — |
| Safety | ✓ Protected core | — | — | — | — | +CEGIS verify |

---

## 6. External Dependencies

**None.** ARDH is an independent architecture. Optional LLM integration is at the I/O edge only and does not affect core computation.