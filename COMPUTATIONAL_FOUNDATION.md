# ARDH — Computational Foundation

**Status:** Design-only. Formal foundation for the complete ARDH architecture.

---

## 1. Principle

Computation in ARDH is a discrete-time dynamical system on typed relational state:

1. **State** `S_t ∈ 𝒮` — well-formed finite state (defined in `INTERNAL_STATE_AND_REPRESENTATION.md`)
2. **Operator** `o ∈ 𝒪` — executable transformation with complete contract
3. **Selection** `Select` — filter, bind, score, beam
4. **Execution** `Exec` — atomic application of relational primitives
5. **Dynamics** `Dyn` — continuous-time integration on fixed `dt`
6. **Transition** `F` — nine-phase composition

```
S_{t+1} = F(S_t, I_t, G_t, C_t) = φ9 ∘ φ8 ∘ φ7 ∘ φ6 ∘ φ5 ∘ φ4 ∘ φ3 ∘ φ2 ∘ φ1(S_t, I_t, G_t, C_t)
```

Where `O_t^sel` is computed in Phase 2.

---

## 2. Foundational Answers

| Question | Answer |
|----------|--------|
| Computational unit | Operator application on a binding |
| Origin of activity | Operators (discrete) + Dynamics (continuous) |
| State change | Operator deltas, dynamics integration, committed learning |
| Influence | Operator-mediated transformation + role-aware dynamics |
| Unprogrammed behavior | V1: composition/macros; Post-V1: primitive synthesis (Stage 7) |
| Actual transformer | `exec` primitives + dynamical equations |
| New behavior | V1: validated compositions; Post-V1: validated primitives |

---

## 3. State Space

`𝒮` is the set of well-formed finite states. Well-formedness conditions:

1. **Finiteness** — All components finite at every step
2. **Type consistency** — All IDs, types, arities match declarations
3. **ID uniqueness** — No duplicate IDs within each namespace
4. **Cross-layer consistency** — Symbolic, hypergraph, vector layers agree
5. **Acyclic provenance** — `derived_from` graph has no cycles
6. **Temporal coherence** — `valid_from ≤ valid_to`; `created_t ≤ t`
6. **Canonical status/gate consistency** — Status determines activation gate (per `INTERNAL_STATE...` §4.5)

---

## 4. Clocks

- **Discrete** `t ∈ ℕ` — computation step index
- **Continuous** `τ ∈ ℝ₊` — continuous time within a step
- **Fixed integration step** `dt ∈ ℝ_{>0}` — same for activation and dynamic variables

Every dynamical equation includes `dt` and explicit units.

---

## 5. Transition Function Decomposition

`F = φ9 ∘ φ8 ∘ φ7 ∘ φ6 ∘ φ5 ∘ φ4 ∘ φ3 ∘ φ2 ∘ φ1`

| Phase | Function | Transaction |
|-------|----------|-------------|
| φ1 | Interpret | Evidence |
| φ2 | Select & Bind | — |
| φ3 | Execute | Reasoning (tentative) |
| φ4 | Dynamic Sub-step | Reasoning |
| φ5 | Propagate | Reasoning |
| φ6 | Validate | **Reasoning commit/rollback** |
| φ7 | Resolve Predictions | Post-commit |
| φ8 | Learn | Learning proposal |
| φ9 | Record | Append-only |

Details: `EXECUTION_AND_REASONING_LIFECYCLE.md` §3.

---

## 6. Operator Semantics

```
o : Binding × 𝒮 ⇀ 𝒮 × {ok, fail}
```

- **Success** — satisfies `post` and all hard constraints
- **Failure** — discards operator delta; evidence remains

**Primitive operations** (costed, atomic):
`create`, `activate`, `strengthen`, `weaken`, `reclassify`, `compose`, `split`, `merge`, `reverse`, `invalidate`, `generalize`, `replace`

**Derived certainty:**
```
certainty(out) = min(certainty(inputs)) · reliability(o) · composition_discount
```
Never increases.

Details: `OPERATOR_ARCHITECTURE.md` §2–3.

---

## 7. Selection

**Applicability** requires:
1. Type match between operator signature and binding
2. Activation filter: `act ≥ θ_act` for source positions
3. Strength filter: `strength ≥ θ_str`
4. Status filter: `status ∈ {observed, inferred, verified}`
5. Precondition: `pre(o, binding, S_t) = true`

**Score:**
```
score(o, b) = w_g · GP(o, b, G_t) − w_c · VC(o, b, C_t) − w_κ · cost(o) + w_h · HB(o)
```

Where:
- `GP` = goal progress fraction
- `VC` = violation cost
- `HB` = historical benefit = `success_rate · log(1 + usage_count)`

Top-`k` candidates tried on scratch copies; only committed trajectory persists.

Details: `OPERATOR_ARCHITECTURE.md` §6; `EXECUTION...` §3.2.

---

## 8. Invariants

Maintained at every committed state `S_{t+1}^R`:

1. **Type safety** — all records satisfy their schemas
2. **Cross-layer consistency** — symbolic/hypergraph/vector agree
3. **Bounds** — activation ∈ `[0, a_max]`; strength, certainty, probability, confidence ∈ `[0, 1]`; dynamic variables ∈ `[x_min, x_max]`
4. **Acyclic provenance** — `derived_from` graph acyclic
5. **Version monotonicity** — versions only increment
6. **Consolidation protection** — consolidated items require higher thresholds
7. **Cost budget** — per-cycle cost ≤ `B`
8. **Bounded log** — `|T_t| ≤ T_max`
9. **Evidence preservation** — source evidence never auto-deleted

---

## 9. Classification

| Class | Content |
|-------|---------|
| **Established Mathematics** | Linear systems, spectral radius, Jordan forms, explicit Euler, Brier score, VF2 isomorphism, MDL prefix-free coding |
| **Established Algorithms** | Beam search, eligibility traces, typed subgraph matching, nested cross-validation |
| **Engineering Proposals** | State tuple, role-aware influence matrices, nine-phase transition, `Valid(Δ)`, six learning mechanisms, operator contracts, versioned CAS, contradiction policy |
| **Research Hypotheses** | H-S1, H-S2; Q1–Q7; convergence and scaling claims |

No decorative mathematics. No unexecuted experiment is a result.

---

## 10. Summary

ARDH is a typed relational state machine transformed by operators with explicit contracts, coupled with bounded continuous-time dynamics, and gated structural learning. The architecture is fully specified in 22 documents. It does not claim global convergence, experimental validation, or broad intelligence — only a coherent computational principle with explicit capability boundaries.