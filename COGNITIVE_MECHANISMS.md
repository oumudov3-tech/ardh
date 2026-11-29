# ARDH — Cognitive and Computational Mechanisms

**Status:** Design-only. Explains the computational mechanisms that ARDH uses for reasoning, inference, and problem-solving. Normative definitions are in the authoritative documents.

---

## 1. Overview

ARDH does not have a monolithic "reasoning engine." Instead, reasoning emerges from the interaction of:

1. **Structural matching** — typed subgraph isomorphism (VF2)
2. **Relational inference** — finite registered rules (`infer`)
3. **Typed composition** — C1–C6 rules (`compose`)
4. **Pattern detection** — `compare` with structural + embedding similarity
5. **Concept formation** — `abstract` with essentiality, MDL, 6 held-out tests
6. **Analogy** — structural mapping via `compare` + `generate-hypothesis`
7. **Hypothesis generation** — goal-gap analysis (`generate-hypothesis`)
8. **Constraint propagation** — `propagate-constraint` with violation costs
9. **Dynamic computation** — activation spread + dynamic variable integration
10. **Multi-step reasoning** — operator pipelines (procedures/macros)
11. **Goal-directed selection** — scored beam search
12. **Planning** — `simulate` rollouts on scratch state
13. **Prediction** — forward model execution (`predict`)
14. **Error evaluation** — horizon evaluation + error metric
15. **Result validation** — Phase 6 postcondition + hard constraint check
16. **Termination** — goal satisfaction, no operator, step limit, budget, stability
17. **Failure detection** — precondition, postcondition, constraint, budget, oscillation
18. **Recovery** — rollback to post-evidence state, snapshot+replay, structural rollback

---

## 2. Mechanism Specifications

### 2.1 Structural Matching

**Purpose:** Find bindings for operator parameters in current state.

**Algorithm:** VF2 typed subgraph isomorphism with constraints:
- Maximum arity: 4
- Beam width: ≤10
- Maximum depth: ≤5
- Node/edge type compatibility required

**Input:** Operator signature + current state `S_t`
**Output:** Set of valid bindings `b` where `pre(o, b, S_t) = true`
**State changes:** None (read-only)
**Prerequisites:** State populated with typed entities/relations
**Limitations:** Bounded by beam/depth caps; not complete for large graphs
**Validation:** Deterministic on fixed seed; test T1

---

### 2.2 Relational Inference (`infer`)

**Purpose:** Apply registered inference rules to derive new relations.

**Registered Rules (V1):**
- `R-modus-ponens` — `R(x,y) ∧ R(y,z) → R(x,z)` for transitive types
- `R-type-inheritance` — `type(x,T) ∧ sub(T,T') → type(x,T')`
- `R-temporal-trend` — Sequence → `transition(state, change)`

**Input:** Premise relation IDs + Rule ID
**Output:** New `inferred` relation with `derived_from = premises`
**Certainty:** `min(certainty(premises)) · reliability(infer)`
**Preconditions:** Rule registered; premises `observed/inferred/verified`; no cycles
**Failure modes:** Unknown rule, invalid premise status, binding failure, certainty < threshold, cycle
**Validation:** Recompute rule and certainty

---

### 2.3 Typed Composition (`compose`)

**Purpose:** Apply C1–C6 composition rules to relation arguments.

| Rule | Input | Output | Preconditions | Status | Confidence |
|------|-------|--------|---------------|--------|------------|
| C1 Transitive | `R(x,y), R(y,z)` | `R(x,z)` | `R.transitive`; same domain | inferred | `min(c1,c2)·rel` |
| C2 Functional | `f(x,y), g(y,z)` | `g∘f(x,z)` | Functional declarations; type chain | inferred | `c1·c2·rel` |
| C3 Inverse | `R(x,y)` | `R⁻¹(y,x)` | `R.invertible` | inferred | `c1·rel` |
| C4 Causal chain | `causes(x,y), causes(y,z)` | `causes(x,z)` | Temporal precedence; mechanism plausibility | **hypothesized** | `c1·c2·0.5` |
| C5 Spatial | `contains(a,b), contains(b,c)` | `contains(a,c)` | Transitive spatial type; same frame | inferred | `min(c1,c2)·rel` |
| C6 Analogical | `R(a,b), sim(a,a'), sim(b,b')` | `R(a',b')` | Type compatibility; analogy threshold | **hypothesized** | `c1·c2·sim·0.3` |

**Invariant:** `c(out) ≤ min_i c(input_i)`. Composition **never** creates `observed` or `verified`. C4/C6 **always** produce `hypothesized`.

---

### 2.4 Pattern Detection (`compare`)

**Purpose:** Compute structural similarity between structures.

**Algorithm:** Bounded typed subgraph matching + optional embedding similarity.

**Input:** Two StructureIDs
**Output:** SimilarityScore ∈ [0,1]; optional `similar-to` relation (status `inferred`)
**Parameters:** `graph_weight=0.6`, `embedding_weight=0.4`, `similarity_threshold=0.5`
**Validation:** Symmetry check

---

### 2.5 Concept Formation (`abstract`)

**Pipeline:**
1. Structure extraction (connected typed subgraphs around active entities)
2. Repeated-pattern detection (`compare` → `similar-to` relations)
3. Candidate signature formation
4. **Essentiality testing** (discriminative):
   - `Coverage(σ) = |{p∈P: p satisfies σ}| / |P|`
   - `FPR(σ) = |{n∈N: n satisfies σ}| / |N|`
   - Property `p` is **essential** iff: (1) all positives satisfy `p`, AND (2) removing `p` raises FPR above `α_fp` or admits known counterexample
5. **MDL compression** (versioned profile v1):
   - `L_concept = L(σ) + L(essential) + Σ L(binding_s | σ)`
   - `L_individual = Σ L(s)`
   - Pass if `L_concept < L_individual` (ratio > 1.0)
6. Candidate concept created (level 1, not verified)
7. **Six held-out tests** for promotion to `verified`

**Minimum evidence:** Candidate ≥2 positive structures; Verified ≥5 positive + ≥5 negative + held-out

---

### 2.6 Analogy

**Mechanism:** `compare` finds structural similarity → `generate-hypothesis` maps relation via similarity → creates `hypothesized` relation with assumptions, predictions, discriminating experiment.

**C6 Composition Rule:** Formalizes analogical transfer with confidence discount (×0.3 × similarity).

---

### 2.7 Hypothesis Generation (`generate-hypothesis`)

**Purpose:** Propose candidates from goal gaps.

**Input:** State context + GoalID
**Preconditions:** Active goal; goal-relevant gap exists (pattern in goal not matched by `observed/inferred/verified`); candidate can be formed via composition/analogy/residual
**Output:** New `hypothesized` relation with:
- Assumptions
- Predictions
- Discriminating experiment design
- Promotion/rejection conditions
**Parameters:** `initial_certainty=0.4`, `max_hypotheses_per_goal=5`

---

### 2.8 Constraint Propagation (`propagate-constraint`)

**Purpose:** Enforce hard/soft constraints by adjusting strengths/certainties.

**Input:** ConstraintID + StateContext
**Algorithm:** Identify scope → evaluate predicate → strengthen/weaken affected relations → update violation cost
**Parameters:** `propagation_strength=0.1`, `max_iterations=3`
**Output:** Updated strengths/certainties; current violation costs
**Failure modes:** Constraint missing, empty scope, oscillation

---

### 2.9 Dynamic Computation

**Activation Propagation** (Phase 4):
```
M_t = Σ_r strength(r) · γ_r · B_r
a(t+dt) = clamp_{[0,a_max]}( (1-λdt)I + dt·M_t ) a(t)
```
- `B_r` from role_schema + weight_schema (source→target/intermediate)
- `γ_r = g_r · h_r` (status × context gates)
- V1 sufficient condition: `0<λdt≤1` and `sup_t‖M_t‖∞≤λ`

**Dynamic Variables** (Phase 4, per entity):
```
dx_i/dτ = -λ_i(x_i - x_i^rest) + Σ effect(r)·strength(r)·certainty(r)·γ_r
x_i(t+dt) = clamp_{[x_min,x_max]}( x_i + dt·[...] )
```
Scalar stability: `0<λ_i dt<2`; monotonic: `≤1`. Coupled convergence not claimed.

---

### 2.10 Multi-Step Reasoning (Procedures)

**Pipeline Validity:** Signatures chain, preconditions hold on intermediate states, cost/depth bounds satisfied.

**Procedure Record:**
```
procedure = ⟨ id, kind=transformation, ops, bindings, pre, post, cost, verified, version ⟩
```

**Macro Promotion (V1):** Held-out validation + complexity penalty + versioning + rollback. Creates reusable composition, **not** new primitive.

---

### 2.11 Goal-Directed Selection

**Score:** `w_g·GP − w_c·VC − w_κ·cost + w_h·HB`
- `GP` = goal progress (fraction of goal pattern satisfied)
- `VC` = violation cost (from soft constraints)
- `HB` = `success_rate · log(1+usage_count)`

Beam evaluation on scratch copies; only committed trajectory persists.

---

### 2.12 Planning (`simulate`)

**Purpose:** Forward rollout on scratch state for evaluation, not commitment.

**Input:** OperatorID, Binding, StateContext, Horizon
**Output:** `SimulationResult = ⟨scratch_state, outcome_trace, cost, success⟩`
- No persistent relations/predictions created
- Used for beam evaluation, candidate testing, experiment design
- Counterfactual intervention (`do`-operations) is **Post-V1 (Stage 4)**

---

### 2.13 Prediction (`predict`)

**Purpose:** Forward model execution → prediction record.

**Algorithm:**
1. Select registered model (scope matches context)
2. Execute forward `h` steps on scratch copy
3. Extract relation template (match against scratch `R'`)
4. Create `pending` prediction with: model probability, calibration confidence, model variance uncertainty, assumptions, model version

**No arbitrary horizon probability discount.** Uncertainty expands through model variance.

---

### 2.14 Error Evaluation

**Prediction Error (resolved):**
```
error(p) = w_pres·|pres_pred-pres_obs| + w_str·|str_pred-str_obs| + w_cert·|cert_pred-cert_obs|
```
`pres∈{0,1}`, `str,cert∈[0,1]`, weights sum to 1.

**Aggregate Signal:** `E_t = Σ error(p) / max(1, |P_resolved|)`

**Goal Progress:** `GP = Σ priority(g) · progress(g, post_state)`

---

### 2.15 Result Validation (Phase 6)

**Checks:**
1. Operator postcondition `post(o, b, S^W) = true`
2. All hard constraints satisfied (via `ConstraintPredicate` evaluation)
3. No contradiction between active claims

**Commit:** `S_{t+1}^R = S^W`
**Rollback:** `S_{t+1}^R = S_t^E` (operator delta discarded; **Phase 1 evidence survives**)
**Contradiction:** Recorded as `disputed`; not ordinary postcondition failure

---

### 2.16 Termination

Episode halts on:
- Goal satisfaction
- No applicable operator
- Step limit exceeded
- Stability window (activation change < threshold for N steps)
- Budget exhaustion
- Explicit halt

**Stability is a stopping heuristic, not a convergence proof.**

---

### 2.17 Failure Detection

| Failure | Detection | Handling |
|---------|-----------|----------|
| Precondition failed | Phase 3 `pre` check | Discard `S^W`; next beam candidate |
| Postcondition violated | Phase 6 `post` check | Rollback to `S_t^E` |
| Hard constraint violation | Phase 6 predicate eval | Rollback to `S_t^E`; evidence retained |
| Budget exceeded | Cost accumulator | Abort; no partial commit |
| Contradiction | Phase 6 / evidence ingest | `disputed` annotation; experiment proposed |
| Numerical instability | Phase 4 clamp monitor | Clamp, log, continue |
| Oscillation | Depth/budget truncation | Halt; stuck record |
| Simulation divergence | Phase 3/8 scratch | Abort scratch |

---

### 2.18 Recovery

1. **Rollback Recovery** — Restore `S_t^E`; discard operator delta; record failure; try next beam candidate
2. **Corruption Recovery** — Detect invariant violation; restore last valid snapshot; replay delta log; mark corrupted components retired
3. **Structural Degradation** — Held-out error increase over monitoring window → rollback to last consolidated version. Evidence not deleted.

---

## 3. Mechanism Dependency Graph

```
Structural Matching
      │
      ▼
Relational Inference ◄── Typed Composition (C1–C6)
      │                       │
      ▼                       ▼
Pattern Detection ◄────── Concept Formation (abstract)
      │                       │
      ▼                       ▼
Hypothesis Generation ◄──── Analogy
      │                       │
      ▼                       ▼
Constraint Propagation ◄──── Dynamic Computation
      │                       │
      ▼                       ▼
Multi-Step Reasoning ◄───── Goal-Directed Selection
      │
      ▼
Planning (simulate) ◄───── Prediction
      │
      ▼
Error Evaluation ◄──────── Result Validation
      │
      ▼
Termination / Failure Detection / Recovery
```

---

## 4. V1 / Post-V1 Boundary

| Mechanism | V1 | Post-V1 |
|-----------|----|---------|
| Structural matching (VF2) | ✓ | — |
| Registered inference rules | ✓ (3 rules) | +learned rules |
| C1–C6 composition | ✓ | — |
| Concept formation (level 1) | ✓ | Stage 3: higher-order, revision |
| Analogy (C6 + hypothesis) | ✓ | Stage 3: analogical discovery |
| Hypothesis generation | ✓ | — |
| Constraint propagation | ✓ | — |
| Dynamic computation | ✓ | — |
| Procedures/macros | ✓ | — |
| Goal-directed selection | ✓ | — |
| Forward simulation | ✓ | Stage 4: counterfactual |
| Forward prediction | ✓ | — |
| Error evaluation | ✓ | — |
| Result validation | ✓ | — |
| Termination/failure/recovery | ✓ | — |