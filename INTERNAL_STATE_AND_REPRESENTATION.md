# ARDH — Internal State and Representation

**Status:** Design-only. **Authoritative** state and representation specification. Other documents reference these definitions.

---

## 1. Purpose

Defines the complete internal state, all record schemas, status semantics, role schemas, dynamic variables, uncertainty quantities, memory stores, and cross-layer consistency rules.

---

## 2. State Tuple

```
S_t = ⟨ E_t, R_t, H_t, C_t, G_t, P_t, U_t, M_t, L_t, T_t ⟩
```

All components are finite at every step. `T_t` is the append-only event/evidence ledger.

---

## 3. Entities `E_t`

### 3.1 Record

```
e = ⟨ id, type, props, act, dyn, emb, created_t, valid_from, valid_to, status ⟩
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | EntityID | Unique in namespace `e_` |
| `type` | EntityType | Type symbol |
| `props` | `Map[PropKey, Value]` | Typed properties; missing key ≠ explicit `⊥` |
| `act` | `[0, a_max]` | Activation |
| `dyn` | `Map[VarID, DynVar]` | Dynamic variables |
| `emb` | `ℝ^{d_E} ∪ {∅}` | Optional embedding |
| `created_t` | `ℕ` | Creation step |
| `valid_from`, `valid_to` | `ℕ ∪ {∓∞}` | Validity interval |
| `status` | `{active, dormant, retired}` | Operational status |

### 3.2 Dynamic Variable

```
DynVar = ⟨ id, x, x_rest, λ_i, x_min, x_max, unit ⟩
```

- `λ_i > 0` — damping rate (units `1/time`)
- `x_min < x_max` — saturation bounds
- `x ∈ [x_min, x_max]` — current value
- `unit` — physical unit (e.g., `K`, `m/s`, dimensionless)

Dynamic equation: `DYNAMICS_AND_MATHEMATICAL_FOUNDATIONS.md` §4.

### 3.3 Property Semantics

- **Missing key** — not observed
- **Explicit `⊥`** — observed as undefined
- **Concrete value** — observed value of declared type

---

## 4. Relations `R_t`

### 4.1 Record

```
r = ⟨ id, type, args, arity, strength, certainty, provenance, status,
      tvalid, op_binding, derived_from, evidence_id, version, emb_R ⟩
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | RelID | Unique in namespace `r_` |
| `type` | RelType | Declared relation type |
| `args` | `(EntityID ∪ RelID ∪ StructureID)^k` | Typed endpoints |
| `arity` | `ℕ` | `k` |
| `strength` | `[0, 1]` | Salience/weight for dynamics |
| `certainty` | `[0, 1]` | Epistemic confidence for inference |
| `provenance` | ProvRecord | Origin/source/interpreter/time/evidence |
| `status` | RelStatus | Canonical epistemic status |
| `tvalid` | interval | Discrete-step validity |
| `op_binding` | `OperatorID ∪ {∅}` | Bound operator, if any |
| `derived_from` | `Set[RelID]` | Premises; must be acyclic |
| `evidence_id` | `EvidenceID ∪ {∅}` | Source evidence for observed records |
| `version` | `ℕ` | Structural version |
| `emb_R` | `ℝ^{d_R} ∪ {∅}` | Optional embedding |

### 4.2 Canonical Epistemic Statuses

| Status | Meaning | Normal Computation | Controlled Simulation |
|--------|---------|-------------------|----------------------|
| `observed` | Directly asserted by input evidence | ✓ | ✓ |
| `inferred` | Derived by registered rule or composition | ✓ | ✓ |
| `hypothesized` | Proposed candidate, not established | ✗ | ✓ |
| `predicted` | Model output with horizon | ✗ | ✓ |
| `verified` | Confirmed by independent evidence or discriminating experiment | ✓ | ✓ |
| `refuted` | Decisively contradicted; retained for trace | ✗ | ✗ |
| `disputed` | Contradicted by another active claim; pending resolution | ✗ | partial |
| `unknown` | Explicitly unknown; not a claim | ✗ | ✗ |

`invalidated` and `hypothetical` are **not** canonical V2 statuses. Historical occurrences read as `refuted` and `hypothesized`.

**Key rule:** `observed` status requires `evidence_id` and input interpreter. Internal generation **never** creates observed facts.

### 4.3 Provenance

```
provenance = ⟨ origin, source, interpreter, timestamp, evidence_id ⟩
```

- `origin` = record status at creation
- `source` = modality, operator, or experiment ID
- `evidence_id` present for observed records and derived records citing evidence

### 4.4 Role Schema and Relation Types

A relation type declares:

```
RelType = ⟨ name, arity, role_schema, weight_schema, flags ⟩
role_schema[p] ∈ {source, target, intermediate, context}
weight_schema[q → p] ∈ ℝ_{≥0}
flags ⊆ {transitive, functional, invertible, spatial, causal}
```

If a type has no declared propagation weights, the default is:
- Binary `source,target`: `w = 1` for source→target pair
- Any other arity: **no propagation** (no implicit all-to-all)

### 4.5 Activation and Gates

A relation is computationally active in normal execution **iff**:
1. `strength ≥ θ_str`
2. `status ∈ {observed, inferred, verified}`
3. All required arguments exist and are type-correct
4. **For all source positions**, the source node has `act ≥ θ_act`

**Status gate `g_r`:**

| Status | Normal | Simulation |
|--------|--------|------------|
| `observed`, `inferred`, `verified` | 1 | 1 |
| `hypothesized`, `predicted` | 0 | `q_sim ∈ (0,1)` |
| `disputed` | 0 | `q_sim / 2` |
| `refuted`, `unknown` | 0 | 0 |

**Context gate `h_r`:**
```
h_r = ∏_{p: role(p)=context} 1[act(arg_p) ≥ θ_act]
```
`h_r = 1` if no context positions. Effective gate: `γ_r = g_r · h_r`.

Details: `DYNAMICS_AND_MATHEMATICAL_FOUNDATIONS.md` §3.2.

### 4.6 Distinct Uncertainty Quantities (Never Substituted)

| Quantity | Domain | Role |
|----------|--------|------|
| Activation | `[0, a_max]` | Computational focus |
| Strength | `[0, 1]` | Salience/weight for dynamics |
| Certainty | `[0, 1]` | Epistemic confidence for inference |
| Probability | `[0, 1]` | Predictive event likelihood |
| Confidence | `[0, 1]` | Calibration/reliability of prediction/model |

---

## 5. Higher-Order Structures `H_t`

### 5.1 Record

```
h = ⟨ id, kind, members, structure, abstraction_level, instances,
      verified, version, consolidated ⟩
```

| Field | Description |
|-------|-------------|
| `kind` | `concept`, `procedure`, `process`, `pattern`, `schema` |
| `members` | Entities, relations, or structures |
| `structure` | Typed subgraph/pattern |
| `abstraction_level` | 0 = concrete; V1 concepts = level 1 |
| `instances` | Concrete bindings |
| `verified` | Passed relevant validation |
| `version` | Structural version |
| `consolidated` | Protected from low-threshold modification |

### 5.2 Inference Rules

V1 has a **finite built-in inference-rule registry** in `M_t`, not an unbounded learned rule language. Initial registry:

- `R-modus-ponens`
- `R-type-inheritance`
- `R-temporal-trend`

`infer` applies one registered rule. `compose` applies C1–C6. The two operators are **not interchangeable**.

---

## 6. Constraints `C_t`

### 6.1 Record

```
c = ⟨ id, type, scope, predicate, hard_soft, weight, active ⟩
```

### 6.2 Constraint Predicate Language (Decidable)

```
predicate ∈ ConstraintPredicate ::= 
  | Exists(pattern)                           -- pattern matches state
  | ForAll(pattern, condition)                -- all matches satisfy condition
  | Count(pattern) op threshold               -- cardinality constraint
  | Sum(attribute, pattern) op threshold      -- aggregate constraint
  | Not(ConstraintPredicate)                  -- negation
  | And(ConstraintPredicate, ...)             -- conjunction
  | Or(ConstraintPredicate, ...)              -- disjunction
```

- `pattern` — Typed relational pattern with variables (e.g., `R(x, y) ∧ type(x, T)`)
- `condition` — Boolean expression over matched variables
- `attribute` — Numeric field of matched entities/relations (strength, certainty, activation)
- `op ∈ {=, ≠, <, ≤, >, ≥}`
- `threshold` — Numeric constant
- **Evaluation** — Decidable boolean function on `S_t`; returns `true` iff constraint satisfied
- **Complexity** — Bounded by pattern arity and state size; no quantification over infinite domains

**Hard constraints** must hold for a committed state. **Soft constraints** contribute violation cost. A contradiction between active claims is not an ordinary postcondition failure; it creates `disputed` annotations and a resolution record.

Details: `EXECUTION_AND_REASONING_LIFECYCLE.md` §3.6.

---

## 7. Goals `G_t`

```
g = ⟨ id, target_pattern, horizon, priority, satisfied ⟩
```

A goal is satisfied when a consistent binding matches the target pattern with required statuses and certainty at least `θ_goal`.

---

## 8. Prediction State `P_t`

```
p = ⟨ id, relation_template, horizon_h, source_operator, model_version,
      context, assumptions, predicted_probability, confidence,
      uncertainty, status, observed_result, evaluation_result ⟩
```

- `status ∈ {pending, confirmed, refuted, inconclusive}`
- `uncertainty` — interval or variance over predicted state (not probability multiplier)
- `confidence` — model calibration, distinct from `predicted_probability`

---

## 9. Uncertainty `U_t`

Uncertainty represented as intervals or distributions over:
- Relation certainty
- Prediction outcomes
- Operator effects

Propagation rules: `DYNAMICS_AND_MATHEMATICAL_FOUNDATIONS.md` §8.

---

## 10. Operator State `M_t`

Contains:
- Loaded operators with parameters
- Inference-rule registry
- Registered forward-model rules
- Current bindings
- Success/failure counts
- Operator versions
- Reliability tracking: `reliability(o) = successes / (successes + failures)`

---

## 11. Learning State `L_t`

Contains:
- Adaptation traces
- Eligibility traces
- Version history
- Consolidation flags
- Contradiction records
- Pending proposals
- Tombstones (for controlled deletion)

---

## 12. Event and Evidence Ledger `T_t`

`T_t` is **append-only** and contains typed entries:

| Entry | Content |
|-------|---------|
| `evidence` | Observed input assertion with provenance and evidence ID |
| `transition` | State delta, operator, outcome, error |
| `prediction_resolution` | Prediction outcome and error |
| `learning_commit` | Structural change, validation record, version |
| `recovery` | Rollback/restore event |

**Rules:**
- Evidence entries **never automatically deleted**
- Transition entries may be bounded and evicted per retention policy
- A transition entry stores `⟨S_t, O_t, I_t, G_t, C_t, ΔS, outcome, error⟩`, not full state copy

---

## 13. Cross-Layer Consistency

Symbolic, hypergraph, and vector layers updated **atomically within a transaction**:

1. **Create** — symbolic record, hyperedge, vector entries
2. **Modify** — all three fields together
3. **Refute/Invalidate** — symbolic status, zeroed vector entries, inactive hyperedge
4. **Version** — new symbolic record, vector pointer update, old version retained

No intermediate inconsistent state observable outside the transaction.

---

## 14. Resource Caps (V1 Values)

| Resource | V1 Cap |
|----------|--------|
| Entities | 10,000 |
| Relations | 50,000 |
| Structures | 5,000 |
| Operators | 100 |
| Embedding dimension | 256 |
| Event log | 1,000 |
| Beam width | 10 |
| Propagation depth | 5 |
| Cost budget | 1,000 |

---

## 15. Summary of Critical Distinctions

- Missing key ≠ explicit unknown (`⊥`)
- EntityID, RelID, StructureID, ConceptID, OperatorID, GoalID, ConstraintID, PredictionID, EvidenceID, StateVersionID are **separate namespaces**
- Activation, Strength, Certainty, Probability, Confidence are **distinct**
- Observed, Inferred, Hypothesized, Predicted, Verified, Refuted, Disputed, Unknown are **distinct**
- Evidence is append-only; derived state is transactional
- V1 concepts are level 1; candidate concepts are **not** universal claims