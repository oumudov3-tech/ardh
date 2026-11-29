# ARDH — Computational Examples

**Status:** Design-only. Specification-level traces using only V1 mechanisms. Each trace follows the nine-phase model and twelve operators.

---

## Trace Rules (Enforced in Every Example)

1. Every operator call must satisfy its contract
2. `observed` requires evidence
3. Composition never creates `observed` or `verified`
4. Candidate concepts are not universal claims
5. Prediction failure does not delete evidence
6. No V1 trace uses counterfactuals or real interventions
7. All statuses, certainties, strengths, provenances tracked per specification

---

## Example A — Relational Learning (V1)

**Goal:** Discover repeated pattern and propose candidate relation.

### Input Evidence (Phase 1)
1. `controls(switch, lamp)` — observed, certainty 0.9, evidence `e1`
2. `controls(remote, tv)` — observed, certainty 0.9, evidence `e2`
3. `controls(app, lights)` — observed, certainty 0.9, evidence `e3`

### Trace

| Step | Phase | Action |
|------|-------|--------|
| 1 | 1 | Three `observed` relations created with evidence IDs `e1,e2,e3` |
| 2 | — | Declare relation type `governs(agent:Device, target:Appliance)` with `role_schema=[source,target]`, `weight_schema[source→target]=1.0` |
| 3 | 2–3 | `compare` applied to extracted level-0 structures; creates `similar-to` relations (status `inferred`) |
| 4 | 2–3 | `abstract` receives three structures. Computes level-1 candidate signature `controls(agent:Device, target:Appliance)`. Marks `controls` essential, entity types incidental. MDL compression passes (ratio > 1.0). Creates **candidate concept** `ControlRelation` (level 1, not verified) |
| 5 | 2–3 | `generate-hypothesis` proposes `governs(Device,Appliance)` with status `hypothesized`, assumptions, discriminating experiment, promotion/rejection conditions |
| 6 | 2–3 | `predict` creates pending prediction `controls(X,Y)` for new device/appliance with model probability and confidence |
| 7 | 6 | Phase 6 commits operator deltas (concept, hypothesized relation, prediction) |
| 8 | 7 | Phase 7 leaves prediction pending (horizon not elapsed) |

**Result:** Candidate concept `ControlRelation`; hypothesized `governs`; pending prediction. **No verified claim.**

---

## Example B — Dynamic Prediction (V1)

**Goal:** Predict room temperature.

### Evidence (Phase 1, across steps)
- t=0: `temp(room,20)` observed, `heater(room,off)` observed
- t=1: `temp(room,21)` observed, `heater(room,on)` observed
- t=2: `temp(room,22)` observed, `heater(room,on)` observed

### Trace

| Step | Phase | Action |
|------|-------|--------|
| 1 | 1 | Observations recorded at each step |
| 2 | 2–3 | `infer` applies registered rule `R-temporal-trend` to temperature sequence; creates `transition(heater_state, temp_change)` with status `inferred`, certainty from premises × reliability |
| 3 | 2–3 | `predict` uses transition model to create pending prediction `temp(room,23)` at horizon 1 with model probability, calibration confidence, model variance uncertainty |
| 4 | 2–3 | `simulate` evaluates alternative "heater off" forward rollout on scratch state; returns `SimulationResult`; **no persistent fact created** |
| 5 | 6 | Phase 6 commits inferred transition and prediction |
| 6 | 7 (t=3) | Phase 7 observes `temp(room,23)`; confirms prediction; alternative refuted/inconclusive per evidence; computes error; appends `prediction_resolution` |

**Result:** Inferred transition model, confirmed prediction, error signal. Model remains `inferred`, not verified causality.

---

## Example C — Concept Formation (V1)

**Evidence:**
- `pumps(heart, blood)`, `through(blood, vessels)`
- `pushes(pump, coolant)`, `through(coolant, pipes)`

### Trace

| Step | Phase | Action |
|------|-------|--------|
| 1 | 2–3 | `compare` finds structural similarity; creates `inferred` `similar-to` relation |
| 2 | 2–3 | `abstract` creates candidate concept `Circulation` at level 1 with signature `moves(agent,fluid) ∧ through(fluid,conduit)` |
| 3 | — | Essentiality: positive coverage = 1.0; FPR analysis marks `moves` and `through` essential |
| 4 | — | MDL: `L_concept < L_individual` (ratio > 1.0) |
| 5 | — | Only 2 positive structures exist → candidate remains **not verified** (minimum 5+5 for verification) |

**Result:** Candidate concept; **no promotion.** Two examples never establish universal concept.

---

## Example D — Contradiction Handling (V1)

**Evidence (Phase 1):**
- `causes(drug, recovery)` observed, certainty 0.9, evidence `e1`
- `prevents(drug, recovery)` observed, certainty 0.8, evidence `e2`

### Trace

| Step | Phase | Action |
|------|-------|--------|
| 1 | 1 | Both evidence records committed to `T_t`; both relations `observed` |
| 2 | 6 | Phase 6 detects mutual-exclusion contradiction (via constraint `¬(causes ∧ prevents)`) |
| 3 | 6 | **Neither relation auto-invalidated.** Both remain `observed` with `disputed` annotation in `L_t` |
| 4 | 6 | Both excluded from hard inference pending resolution |
| 5 | 2–3 | `generate-hypothesis` proposes third explanation (e.g., `confounded-by(placebo, recovery)`) |
| 6 | 2–3 | `simulate` designs discriminating experiment (intervention on drug vs placebo) |
| 7 | — | **No real intervention in V1.** Experiment recorded for Post-V1 execution |

**Result:** Contradiction preserved; experiment proposed; **no verified resolution in V1.**

---

## Example E — Mathematical Problem (Post-V1)

Solving `2x + 4 = 10` requires arithmetic/inverse primitives not in V1. This is a **Post-V1 research target (Stage 3/7)**. A V1-compatible encoding may represent the equation relationally, but the full solution procedure is **not claimed** in V1.

---

## Example F — Physical System (V1)

**Evidence:** Position/velocity observations at t=0,1,2.

### Trace

| Step | Phase | Action |
|------|-------|--------|
| 1 | 1 | Observations recorded |
| 2 | 2–3 | `infer` with `R-temporal-trend` creates inferred constant-velocity transition |
| 3 | 2–3 | `predict` creates pending prediction `position(ball,6)` from constant-velocity model |
| 4 | 2–3 | `generate-hypothesis` proposes friction alternative as `hypothesized`; `simulate` evaluates on scratch |
| 5 | 7 (t=3) | Phase 7 confirms constant-velocity prediction; refutes friction alternative if observation decisive |

**Result:** Inferred model with error-driven adaptation; **no causal verification.**

---

## Example G — Unfamiliar Problem (Post-V1)

Subset-sum with recursive backtracking requires search primitives not in V1. Beam search over operator sequences is V1, but genuine recursive backtracking is **Post-V1 (Stage 7)**.

---

## Example H — Structural Learning (V1)

### Task 1 Evidence
- `controls(switch, lamp)`, `controls(switch, TV)` observed
- `same-circuit(switch, lamp)`, `same-circuit(switch, TV)` observed
- `not-same-circuit(switch, fan)` observed

### Trace

| Step | Phase | Action |
|------|-------|--------|
| 1 | 2–3 | `abstract` creates candidate control concept from first two observations |
| 2 | 2–3 | `generate-hypothesis` proposes `controls(switch, X)` as `hypothesized` |
| 3 | 2–3 | `predict` predicts `controls(switch, fan)` |
| 4 | 7 | Later evidence refutes prediction (fan not controlled) |
| 5 | 8 | Refuted prediction triggers structural proposal: add context condition `same-circuit(switch, X)`; retain observed `controls` facts |
| 6 | 8 | `Valid(Δ)` evaluated on `D_val`: error reduction, no contradiction, complexity < `κ_max`, regression safe, minimum evidence |
| 7 | 8 | If valid: change committed with new version via CAS |

**Result:** Validated structural revision of inferred rule; improved later-task prediction; **evidence preserved.**

---

## Example I — Multi-Step Reasoning with Procedure (V1)

**Goal:** `achieve(room, temp_target)`

### Trace

| Step | Phase | Action |
|------|-------|--------|
| 1 | 2 | Selection finds applicable `relate` (current temp), `infer` (trend), `predict` (target temp) |
| 2 | 3 | Pipeline executes: observe → infer trend → predict → compare with goal |
| 3 | 4–5 | Dynamics propagate activation to heater control relations |
| 4 | 6 | Validation commits reasoning |
| 5 | 2–3 (next cycle) | `generate-hypothesis` proposes `set(heater, on)` if prediction < target |
| 6 | 3 | `relate` ingests action as observed (if executed externally) or `simulate` evaluates |
| 7 | — | Procedure `heat_room` = ⟨observe, infer_trend, predict, compare, propose_action⟩ reified; promoted to macro after held-out validation |

**Result:** Goal-directed multi-step reasoning with procedure formation.

---

## Example J — Analogy-Driven Hypothesis (V1)

**Evidence:** `pumps(heart, blood)`, `through(blood, vessels)` (biological); `pushes(pump, coolant)`, `through(coolant, pipes)` (mechanical)

### Trace

| Step | Phase | Action |
|------|-------|--------|
| 1 | 2–3 | `compare` computes similarity between biological and mechanical structures; creates `similar-to` (inferred) |
| 2 | 2–3 | `generate-hypothesis` maps `regulates(valve, flow)` from mechanical to biological via analogy |
| 3 | 2–3 | Creates `hypothesized regulates(valve, blood_flow)` with assumptions, predictions, discriminating experiment |
| 4 | — | C6 composition: `R(mech), sim(mech,bio) → R(bio)` with confidence `c1·c2·sim·0.3` |
| 5 | — | **Remains `hypothesized`** — C6 never produces `inferred` or `verified` |

**Result:** Analogical hypothesis generated with explicit experiment design; not verified.

---

## Summary of V1 Examples

| Example | Domain | Demonstrates |
|---------|--------|--------------|
| A | Relational learning | `compare` → `abstract` → `generate-hypothesis` → `predict` |
| B | Dynamic prediction | `infer` (temporal trend) → `predict` → `simulate` alt → Phase 7 confirm |
| C | Concept formation | `compare` → `abstract` (2 structures → candidate, not verified) |
| D | Contradiction | Two `observed` conflict → `disputed` → experiment proposed |
| F | Physical system | `infer` constant-velocity → `predict` → `generate-hypothesis` friction |
| H | Structural learning | Failed prediction → `Valid(Δ)` proposal → context condition added |
| I | Multi-step reasoning | Pipeline → procedure → macro promotion |
| J | Analogy | `compare` → `generate-hypothesis` → C6 composition → `hypothesized` |

**Examples E (math) and G (subset-sum) are explicitly Post-V1.**