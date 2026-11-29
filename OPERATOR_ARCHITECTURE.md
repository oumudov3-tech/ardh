# ARDH — Operator Architecture

**Status:** Design-only. **Authoritative** operator catalog and contract specification.

---

## 1. Purpose

ARDH computation is operator application on typed relational state. Relations are data. Operators are the computational verbs. This document defines the contract template, the twelve V1 built-in operators, composition, selection, adaptation, provenance, and the V1/Post-V1 boundary.

---

## 2. Contract Template

Every operator is a record:

```
o = ⟨ id, name, sig, pre, post, exec, params, cost, fail, verify, adapt,
      reads, writes, atomicity, determinism, provenance, reliability ⟩
```

### 2.1 Primitive Types

```
Direction ::= strengthen | weaken
```

### 2.2 Contract Fields

| Field | Meaning |
|-------|---------|
| `sig` | `InputTypes → OutputTypes` |
| `pre` | Decidable predicate on state and binding |
| `post` | Decidable predicate guaranteed on success |
| `exec` | Finite sequence of relational primitives |
| `params` | Bounded tunable parameters |
| `cost` | Estimated cost in cost units |
| `fail` | Declared failure modes and fallback |
| `verify` | Result verification method |
| `adapt` | Bounded parameter update rule |
| `reads` | State components read |
| `writes` | State components written |
| `atomicity` | All-or-nothing on the working copy |
| `determinism` | Fixed order and seeds; no hidden randomness |
| `provenance` | Provenance/status produced |
| `reliability` | Operator success rate: `successes/(successes+failures)`, tracked in `M_t` |

### 2.3 Execution Modes

| Mode | Target | Persistence |
|------|--------|-------------|
| Normal | Persistent working state | Commits at Phase 6 |
| Controlled simulation | Scratch copy | Discarded unless explicitly promoted |

### 2.4 Epistemic Creation Rules

| Operator | `observed` | `inferred` | `hypothesized` | `predicted` | `verified` |
|----------|------------|------------|----------------|-------------|------------|
| `relate` | ✓ | ✗ | ✗ | ✗ | ✗ |
| `infer` | ✗ | ✓ | ✗ | ✗ | ✗ |
| `predict` | ✗ | ✗ | ✗ | ✓ | ✗ |
| `compose` | ✗ | ✓ (C1,C2,C3,C5) | ✓ (C4,C6) | ✗ | ✗ |
| `abstract` | ✗ | ✗ | candidate concept | ✗ | ✗ |
| `specialize` | ✗ | ✓ (verified concept) | ✓ (candidate concept) | ✗ | ✗ |
| `propagate-constraint` | ✗ | ✗ | ✗ | ✗ | ✗ |
| `compare` | ✗ | ✓ (`similar-to`) | ✗ | ✗ | ✗ |
| `generate-hypothesis` | ✗ | ✗ | ✓ | ✗ | ✗ |
| `test` | ✗ | ✓ | ✗ | ✗ | Only real discriminating experiment (Post-V1) |
| `simulate` | ✗ | ✗ | ✗ | ✗ | ✗ |
| `adjust-strength` | ✗ | ✗ | ✗ | ✗ | ✗ |

**Observed status is tied to an `EvidenceID` and an input interpreter. Internal generation never creates observed facts.**

### 2.5 `infer` versus `compose`

- `compose` applies one declared typed composition rule C1–C6 to relation arguments
- `infer` applies one registered inference rule from the finite V1 registry (`R-modus-ponens`, `R-type-inheritance`, `R-temporal-trend`)
- Neither operator may create `observed` or `verified` records

---

## 3. Relational Primitives

| Primitive | Effect | Cost |
|-----------|--------|------|
| `create(r_spec)` | Add relation | 10 |
| `activate(r, Δ)` | Change activation, clamped | 2 |
| `strengthen(r, Δ)` | Increase strength, clamped | 3 |
| `weaken(r, Δ)` | Decrease strength, clamped | 3 |
| `reclassify(r, type')` | Change type if compatible | 5 |
| `compose(r1, r2, rule)` | Add composed relation | 8 |
| `split(r)` | Replace by two relations | 6 |
| `merge(r1, r2)` | Replace by one relation | 6 |
| `reverse(r)` | Reverse if invertible | 4 |
| `invalidate(r)` | Set `refuted`, zero strength/certainty | 3 |
| `generalize(r)` | Lift to structure | 10 |
| `replace(r_old, r_new)` | Substitute relation | 5 |

**Derived certainty:**
```
certainty(out) = min(certainty(inputs)) · reliability(o) · composition_discount
```
All factors in `[0,1]`; therefore certainty **never increases**.

---

## 4. V1 Built-In Operators (12)

### 4.1 `relate`

| Field | Contract |
|-------|----------|
| `id` | `o_relate` |
| `sig` | `[EvidenceID, EntityID^n, RelType] → [RelID]` where `n = arity` |
| `pre` | Evidence exists and is observed; entities exist; type declared; arity/types match; no duplicate |
| `post` | New `observed` relation; `evidence_id` set; provenance origin `observed`; certainty from evidence; `emb_R` created from interpreter if provided |
| `exec` | `create` |
| `reads` | `E, R, T` |
| `writes` | `R` |
| `params` | `default_strength = 1.0` |
| `cost` | 10 |
| `fail` | evidence missing, entity missing, type undefined, duplicate |
| `verify` | Re-read relation and evidence |
| `adapt` | none |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic |
| `provenance` | observed |
| `reliability` | tracked in `M_t` |

---

### 4.2 `infer`

| Field | Contract |
|-------|----------|
| `id` | `o_infer` |
| `sig` | `[Set[RelID], InferenceRuleID] → [RelID]` |
| `pre` | Rule registered; premises exist and are `observed/inferred/verified`; binding satisfies rule; no cycle |
| `post` | New `inferred` relation; `derived_from = premises`; certainty formula |
| `exec` | Apply rule; `create` |
| `reads` | `R, H, M` |
| `writes` | `R, L` |
| `params` | `inference_threshold = 0.3`, `max_chain_depth = 3` |
| `cost` | `8 × chain_depth` |
| `fail` | unknown rule, premise status invalid, binding failure, certainty below threshold, cycle |
| `verify` | Recompute rule and certainty |
| `adapt` | threshold update from success rate |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic |
| `provenance` | inferred |
| `reliability` | tracked in `M_t` |

---

### 4.3 `predict`

| Field | Contract |
|-------|----------|
| `id` | `o_predict` |
| `sig` | `[ModelID, StateContext, Horizon] → [PredictionID]` |
| `pre` | Model exists as structure in `H_t` (kind `schema`/`transformation`) with `model_version`; or relation type with registered forward rule in `M_t`; context matches; `1 ≤ h ≤ h_max` |
| `post` | Pending prediction with model probability, confidence, uncertainty, model version |
| `exec` | Scratch forward model; extract template; create prediction |
| `reads` | `S, H, M` |
| `writes` | `P` |
| `params` | `max_horizon = 10` |
| `cost` | `20 + 5h` |
| `fail` | model missing, horizon exceeded, simulation failed |
| `verify` | Horizon evaluation in Phase 7 |
| `adapt` | reliability update from confirmed/refuted |
| `atomicity` | prediction creation all-or-nothing |
| `determinism` | fixed model and seed |
| `provenance` | predicted |
| `reliability` | tracked in `M_t` |

---

### 4.4 `compose`

| Field | Contract |
|-------|----------|
| `id` | `o_compose` |
| `sig` | `[RelID, RelID, CompositionRuleID] → [RelID]` |
| `pre` | Relations exist; rule C1–C6 matches; rule preconditions hold |
| `post` | New relation with rule-specific status (`inferred` or `hypothesized`), certainty, `derived_from` |
| `exec` | `compose` primitive |
| `reads` | `R, H` |
| `writes` | `R, L` |
| `params` | `min_confidence = 0.2` |
| `cost` | 8 |
| `fail` | no rule, precondition failed, confidence below minimum, cycle |
| `verify` | Recheck rule and certainty |
| `adapt` | rule reliability update |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic |
| `provenance` | inferred/hypothesized |
| `reliability` | tracked in `M_t` |

---

### 4.5 `abstract`

| Field | Contract |
|-------|----------|
| `id` | `o_abstract` |
| `sig` | `[Set[StructureID]] → [StructureID]` |
| `pre` | At least two distinct level-0 structures; similarity threshold; MDL compression passes |
| `post` | Candidate concept level 1; essential/incidental sets; instances; not verified |
| `exec` | Compare, essentiality, MDL, create concept |
| `reads` | `R, H` |
| `writes` | `H, L` |
| `params` | `similarity_threshold = 0.7`, `mdl_ratio > 1.0`, `essentiality_threshold = 0.9` |
| `cost` | 25 |
| `fail` | insufficient structures, similarity below threshold, MDL fail, essentiality fail |
| `verify` | Held-out generalization tests before promotion |
| `adapt` | threshold update from verification rate |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic |
| `provenance` | candidate concept |
| `reliability` | tracked in `M_t` |

---

### 4.6 `specialize`

| Field | Contract |
|-------|----------|
| `id` | `o_specialize` |
| `sig` | `[ConceptID, DataContext] → [Set[RelID]]` |
| `pre` | Concept exists; data provides typed bindings; `max_instances` not exceeded |
| `post` | Instantiated relations; status `inferred` if concept verified, `hypothesized` if candidate |
| `exec` | Substitute variables; create relations |
| `reads` | `H, R, E` |
| `writes` | `R` |
| `params` | `instantiation_certainty = 0.6`, `max_instances = 20` |
| `cost` | `15 + 3 × instances` |
| `fail` | concept missing, binding conflict, type mismatch |
| `verify` | Check instances against data |
| `adapt` | certainty update from confirmation |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic |
| `provenance` | inferred/hypothesized |
| `reliability` | tracked in `M_t` |

---

### 4.7 `propagate-constraint`

| Field | Contract |
|-------|----------|
| `id` | `o_propagate_constraint` |
| `sig` | `[ConstraintID, StateContext] → [Set[RelID]]` |
| `pre` | Constraint active; scope intersects context |
| `post` | Affected strengths/certainties updated; violation costs current |
| `exec` | Identify scope; evaluate; strengthen/weaken; update cost |
| `reads` | `C, R` |
| `writes` | `R, C, L` |
| `params` | `propagation_strength = 0.1`, `max_iterations = 3` |
| `cost` | `12 + 2 × affected` |
| `fail` | constraint missing, empty scope, oscillation |
| `verify` | Re-evaluate predicate |
| `adapt` | strength update from satisfaction improvement |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic |
| `provenance` | no new relation status |
| `reliability` | tracked in `M_t` |

---

### 4.8 `compare`

| Field | Contract |
|-------|----------|
| `id` | `o_compare` |
| `sig` | `[StructureID, StructureID] → [SimilarityScore, RelID?]` |
| `pre` | Structures exist or are derivable |
| `post` | Score in `[0,1]`; optional `similar-to` relation with status `inferred` |
| `exec` | Bounded typed matching; embedding similarity; combine |
| `reads` | `H, R` |
| `writes` | `R` |
| `params` | `graph_weight = 0.6`, `embedding_weight = 0.4`, `similarity_threshold = 0.5` |
| `cost` | 15 |
| `fail` | structure missing, timeout |
| `verify` | Symmetry check |
| `adapt` | weight update from predictive utility |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic |
| `provenance` | inferred |
| `reliability` | tracked in `M_t` |

---

### 4.9 `generate-hypothesis`

| Field | Contract |
|-------|----------|
| `id` | `o_generate_hypothesis` |
| `sig` | `[StateContext, GoalID] → [RelID]` |
| `pre` | Active goal; goal-relevant gap exists (pattern in goal not matched by `observed/inferred/verified`); candidate can be formed |
| `post` | New `hypothesized` relation with assumptions, predictions, discriminating experiment, promotion/rejection conditions |
| `exec` | Analyze gap; propose via composition/analogy/residual; create |
| `reads` | `S, G, R, H` |
| `writes` | `R, L` |
| `params` | `initial_certainty = 0.4`, `max_hypotheses_per_goal = 5` |
| `cost` | 18 |
| `fail` | no gap, no candidate, contradiction with verified |
| `verify` | Experiment defined; later `test` |
| `adapt` | initial certainty from verification rate |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic candidate order |
| `provenance` | hypothesized |
| `reliability` | tracked in `M_t` |

---

### 4.10 `test`

| Field | Contract |
|-------|----------|
| `id` | `o_test` |
| `sig` | `[RelID, EvidenceSet] → [VerificationResult]` |
| `pre` | Relation is `hypothesized` or `inferred`; evidence is observed or a real experiment |
| `post` | Status becomes `inferred`, `refuted`, or `disputed`; `verified` only for real discriminating experiment (Post-V1) |
| `exec` | Check support/contradiction; counterexample search; update |
| `reads` | `R, T` |
| `writes` | `R, L` |
| `params` | `evidence_threshold = 0.7`, `counterexample_search_depth = 3` |
| `cost` | 20 |
| `fail` | insufficient evidence, experiment failed, contradiction found |
| `verify` | Replication of test conditions |
| `adapt` | reliability update |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic evidence order |
| `provenance` | inferred/refuted/disputed |
| `reliability` | tracked in `M_t` |

---

### 4.11 `simulate`

| Field | Contract |
|-------|----------|
| `id` | `o_simulate` |
| `sig` | `[OperatorID, Binding, StateContext, Horizon] → [SimulationResult]` |
| `pre` | Operator exists; binding valid; horizon positive |
| `post` | Scratch rollout completed; no persistent relation/prediction created; result returned |
| `exec` | Copy state; apply operator sequence; run dynamics/propagation; extract outcome |
| `reads` | `S, M` |
| `writes` | None persistent |
| `params` | `max_simulation_steps = 20`, `branching_factor = 3` |
| `cost` | `30 + 10h` |
| `fail` | operator missing, invalid binding, divergence, budget |
| `verify` | Compare later with actual if prediction registered |
| `adapt` | simulation accuracy tracking |
| `atomicity` | scratch only |
| `determinism` | fixed seed/order |
| `provenance` | none |
| `reliability` | tracked in `M_t` |

**`simulate` is forward execution. Counterfactual intervention is Post-V1 (Stage 4).**

**`SimulationResult` type:**
```
SimulationResult = ⟨ scratch_state, outcome_trace, cost, success ⟩
```
- `scratch_state`: final scratch state after rollout
- `outcome_trace`: sequence of intermediate states/activations
- `cost`: accumulated cost units
- `success`: boolean, false if divergence/budget exceeded

---

### 4.12 `adjust-strength`

| Field | Contract |
|-------|----------|
| `id` | `o_adjust_strength` |
| `sig` | `[RelID, Direction, Δ] → [RelID]` |
| `pre` | Relation exists; `Direction ∈ {strengthen, weaken}`; `Δ > 0`; result remains in `[0,1]` |
| `post` | Strength clamped; certainty unchanged; `emb_R` unchanged |
| `exec` | `strengthen` or `weaken` primitive |
| `reads` | `R` |
| `writes` | `R, L` |
| `params` | `max_delta = 0.2` |
| `cost` | 2 |
| `fail` | relation missing, delta out of bounds |
| `verify` | Strength in range |
| `adapt` | none |
| `atomicity` | all-or-nothing |
| `determinism` | deterministic |
| `provenance` | no status change |
| `reliability` | tracked in `M_t` |

**`strengthen/weaken` is one operator with a direction parameter. The total V1 operator count is twelve.**

---

## 5. Composition and Procedures

### 5.1 Pipeline Validity

A pipeline `π = ⟨o1, ..., ok⟩` is valid **iff**:
1. Signatures chain: `output(oi) = input(oi+1)`
2. Preconditions hold on intermediate states
3. Cost/depth bounds hold

### 5.2 Procedure Reification

A valid pipeline is reified as a procedure:

```
procedure = ⟨ id, kind=transformation, ops, bindings, pre, post, cost,
              verified, version ⟩
```

### 5.3 Macro-Operator Promotion (V1)

Creates a reusable composition, **not** a new primitive. Promotion requires:
1. Held-out validation on `D_val`
2. Complexity penalty (MDL bits)
3. Versioning
4. Rollback capability
5. `Valid(Δ)` gate

### 5.4 New Primitive Synthesis (Post-V1, Stage 7)

Requires:
- Typed operator language
- CEGIS (counterexample-guided inductive synthesis)
- Safety verification (protected core remains immutable)
- `Valid(Δ)` at primitive level

---

## 6. Selection

### 6.1 Applicability

Requires:
1. Type match between operator signature and binding
2. Activation filter: `act ≥ θ_act` for source positions
3. Strength filter: `strength ≥ θ_str`
4. Status filter: `status ∈ {observed, inferred, verified}`
5. Precondition: `pre(o, b, S_t) = true`

### 6.2 Scoring

```
score(o, b) = w_g · GP(o, b, G_t) − w_c · VC(o, b, C_t) − w_κ · cost(o) + w_h · HB(o)
```

Where:
- `GP` = goal progress fraction
- `VC` = violation cost
- `HB` = historical benefit = `success_rate · log(1 + usage_count)`

Weights: `w_g, w_c, w_κ, w_h ≥ 0` (V1 values in `V1_SPECIFICATION.md` §6)

### 6.3 Beam Evaluation

Top-`k` candidates tried in score order on scratch copies; only committed trajectory updates persistent state.

---

## 7. Adaptation and Learning Boundary

| Capability | V1 | Post-V1 |
|------------|----|---------|
| Parameter adaptation | ✓ | ✓ |
| Procedure composition | ✓ | ✓ |
| Macro promotion | ✓ | ✓ |
| Operator behavior revision | ✗ | Stage 7 (research) |
| New primitive synthesis | ✗ | Stage 7 (research) |
| Protected-core modification | Never | Never |

**Parameter update:**
```
θ ← θ + α · δ · e
e ← γ · e
```
with bounded `α ∈ (0, α_max]`, `γ ∈ (0,1)`, clamping to `[θ_min, θ_max]`.

---

## 8. Protected Core

`create`, `invalidate`, and `rollback` are protected primitives/meta-operations. They **cannot be modified, removed, or overridden** at any stage.

---

## 9. Failure Handling

| Failure | Handling |
|---------|----------|
| Precondition failed | Not selected; next beam candidate |
| Binding not found | Operator inapplicable |
| Postcondition violated | Rollback operator delta |
| Hard constraint violated | Rollback operator delta; evidence retained |
| Budget exceeded | Abort; no partial commit |
| Oscillation | Halt; stuck record |
| Simulation divergence | Abort scratch |

**A failed operator never deletes source evidence. A contradiction is recorded as `disputed`, not as an ordinary postcondition failure.**

---

## 10. Verification and Provenance

Every operator declares its read/write set, verification method, and provenance effect. Built-ins verified by postcondition and hard-constraint checks. Pipelines verified step-wise and atomically. Macros require held-out validation. No operator silently changes epistemic status except as declared in §2.4.

---

## 11. Summary

V2 has twelve V1 operators: `relate`, `infer`, `predict`, `compose`, `abstract`, `specialize`, `propagate-constraint`, `compare`, `generate-hypothesis`, `test`, `simulate`, `adjust-strength`. Composition is typed. Observed status requires evidence. Causal verification is not a V1 operator outcome.