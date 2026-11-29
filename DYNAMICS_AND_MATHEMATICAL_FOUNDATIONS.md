# ARDH — Dynamics and Mathematical Foundations

**Status:** Design-only. **Authoritative** mathematical specification for ARDH dynamics.

---

## 1. Purpose and Scope

Defines activation dynamics, dynamic-variable dynamics, prediction-error signals, uncertainty propagation, composition confidence, and exact stability claims.

**Classification:**
1. Established mathematics
2. Established algorithms
3. Engineering proposals
4. Research hypotheses (not proved)

**No global stability theorem is claimed for the complete hybrid, adaptive, discrete/continuous system.**

---

## 2. Notation

| Symbol | Domain | Meaning |
|--------|--------|---------|
| `t` | `ℕ` | Discrete computation step |
| `τ` | `ℝ₊` | Continuous time within a step |
| `dt` | `ℝ_{>0}` | Fixed explicit integration step |
| `S_t` | State | Internal state at step `t` |
| `V_t` | finite set | Activation nodes, `V_t = E_t ∪ R_t` |
| `n_t` | `ℕ` | `\|V_t\|` |
| `a(t)` | `ℝ_{≥0}^{n_t}` | Activation vector over `V_t` |
| `act(v)` | `[0, a_max]` | Activation of node `v` |
| `r` | relation | A typed n-ary relation instance |
| `strength(r)` | `[0,1]` | Salience/weight |
| `certainty(r)` | `[0,1]` | Epistemic confidence |
| `g_r` | `[0,1]` | Status gate |
| `h_r` | `[0,1]` | Context gate |
| `γ_r` | `[0,1]` | Effective gate, `γ_r = g_r h_r` |
| `w_{r,q→p}` | `ℝ_{≥0}` | Declared influence weight from role `q` to role `p` |
| `λ` | `ℝ_{>0}` | Activation decay rate, units `1/time` |
| `M_t` | `ℝ_{≥0}^{n_t×n_t}` | Effective node-to-node influence matrix |
| `A_t` | `ℝ^{n_t×n_t}` | One-step activation matrix |
| `ρ(·)` | `ℝ_{≥0}` | Spectral radius |
| `‖·‖∞` | `ℝ_{≥0}` | Induced infinity norm |
| `x_i` | `ℝ` | Dynamic variable value |
| `x_i^rest` | `ℝ` | Rest value |
| `λ_i` | `ℝ_{>0}` | Damping rate, units `1/time` |
| `effect(r)` | `ℝ` | Signed effect on dynamic variable, units `value/time` |

All activation quantities dimensionless. All time constants use same time unit. Dynamic variable unit declared in its record.

---

## 3. Activation Propagation

### 3.1 Node Set and Relation Influence

```
V_t = E_t ∪ R_t
a(t) = (act(v))_{v∈V_t}
```

A relation does not act as an agent. It contributes linear influence from its source-role arguments to its target/intermediate-role arguments.

For each relation `r`, its type schema declares:
- Role for every argument position: `source`, `target`, `intermediate`, `context`
- Non-negative weight `w_{r,q→p}` for every ordered pair `(q,p)` with `role(q)=source` and `role(p)∈{target,intermediate}`
- Optionally, predicate-specific propagation rule. If none declared:
  - Binary `source,target`: `w=1` for source→target pair
  - Any other arity: **no propagation**

**No implicit all-to-all propagation for n-ary relations.**

Define base influence matrix `B_r ∈ ℝ_{≥0}^{n_t×n_t}`:

```
B_r[arg_p, arg_q] += w_{r,q→p}
```

For every declared source→target/intermediate pair. Multiple source positions contributing to same target are summed. Parallel/duplicate relations contribute separate matrices (additive).

**Explicit n-ary B_r Construction Algorithm:**
```
For each relation r with role_schema and weight_schema:
  Initialize B_r as zero matrix of size n_t × n_t
  For each position q where role_schema[q] = source:
    For each position p where role_schema[p] ∈ {target, intermediate}:
      If weight_schema[q→p] is defined and > 0:
        B_r[arg_p, arg_q] += weight_schema[q→p]
```

A relation with missing required argument, ill-typed argument, or no declared propagation rule has `B_r = 0`.

### 3.2 Context and Status Gates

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

### 3.3 Effective Matrix and Update

```
c_r = strength(r)
M_t = Σ_{r∈R_t} c_r γ_r B_r
A_t = (1 - λ dt) I + dt M_t
```

Unclamped explicit-Euler update:
```
a(t+dt) = A_t a(t)
```

Implemented update (with clamp):
```
a(t+dt) = clamp_{[0, a_max]}( A_t a(t) )
```

All contributions use `a(t)`; intermediate node receives activation at `t+dt` and forwards next step. Context node gates relation but neither receives nor forwards activation.

Self-relations, cycles, parallel relations represented directly by `B_r` and `M_t`; no special case needed.

### 3.4 Exact Stability Facts

For fixed matrix `A`, discrete system `a[k+1] = A a[k]`:

1. **Asymptotic stability**: `ρ(A) < 1` ⇔ `A^k → 0` for every initial vector
2. **Boundedness**: `sup_k ‖A^k‖ < ∞` ⇔ either
   - `ρ(A) < 1`, or
   - `ρ(A) = 1`, every eigenvalue with `|λ|=1` is semisimple (no Jordan block >1), all other `|λ|<1`
3. **Marginal stability**: `ρ(A)=1` with semisimple unit eigenvalues → bounded, generally non-convergent
4. **Transient amplification**: even `ρ(A)<1`, non-normal matrix can have large transient growth
5. **Jordan obstruction**: if `|λ|=1` has nontrivial Jordan block, `A^k` grows polynomially (unbounded)

**Therefore `ρ(A) ≤ 1 ⇒ bounded` is FALSE in general.** Valid only with semisimple-unit-eigenvalue condition.

For time-varying `A_t`, sufficient condition for boundedness:
```
sup_t ‖A_t‖∞ ≤ 1
```

Sufficient condition for uniform contraction:
```
sup_t ‖A_t‖∞ ≤ q < 1
```

Because `A_t = (1-λdt)I + dt M_t` and `M_t ≥ 0`, if `0 < λdt ≤ 1` and `sup_t ‖M_t‖∞ ≤ λ`, then:
```
‖A_t‖∞ ≤ (1-λdt) + dt‖M_t‖∞ ≤ 1
```

If second inequality strict, system is uniform contraction. **This is the V1 implementation condition.** Stronger than spectral-radius check; verifiable from current relation set.

Clamping to `[0, a_max]` makes box invariant and prevents overflow. Engineering safeguard, not convergence proof. Depth/budget limits bound work, not dynamical stability.

### 3.5 What Is Not Claimed

V2 does **not** claim:
- Complete coupled system converges to unique fixed point
- Operator execution changes `M_t`; learning changes graph; parameters adapt
- Exact claims are only:
  - Linear activation update bounded under norm condition
  - Implemented clamp keeps activation in invariant box
  - Frozen linear system convergence follows from `ρ(A)<1`
  - Full hybrid system convergence remains research/implementation question

---

## 4. Dynamic Variables

### 4.1 Record

```
dyn_i = ⟨ id, x, x_rest, λ_i, x_min, x_max, unit ⟩
```

Stored in entity record `e.dyn`.

### 4.2 Continuous and Discrete Equations

For each dynamic variable `i`:

```
dx_i/dτ = -λ_i (x_i - x_i^rest) + Σ_{r∈affect(i)} effect(r) · strength(r) · certainty(r) · γ_r
```

Explicit Euler:
```
x_i(t+dt) = x_i(t) + dt · [ -λ_i(x_i(t)-x_i^rest) + Σ effect(r)·strength(r)·certainty(r)·γ_r ]
```

Saturation:
```
x_i(t+dt) ← min(x_max, max(x_min, x_i(t+dt)))
```

### 4.3 Scalar Stability

Isolated homogeneous scalar mode:
```
x[k+1] = (1 - λ_i dt) x[k]
```

Explicit-Euler stability interval:
```
0 < λ_i dt < 2
```

Monotonic decay requires:
```
0 < λ_i dt ≤ 1
```

**These are scalar conditions. They do not prove stability of the coupled nonlinear system.**

### 4.4 Coupled System

Full system includes: activation, dynamic variables, operator-selected structural changes, parameter adaptation, learning.

Boundedness of implemented system follows from:
- Bounded activation box `[0, a_max]`
- Bounded dynamic-variable box `[x_min, x_max]`
- Bounded parameter updates
- Resource caps
- Atomic rollback

**Convergence is not claimed.** A convergence proof would require additional Lyapunov or contraction argument for coupled hybrid system; none asserted in V1.

---

## 5. Prediction Error and Learning Signals

For resolved prediction `p`:

```
error(p) = w_pres · |pres_pred - pres_obs|
         + w_str  · |str_pred  - str_obs|
         + w_cert · |cert_pred - cert_obs|
```

with `pres ∈ {0,1}`, `str, cert ∈ [0,1]`, `w_pres + w_str + w_cert = 1`.

Aggregate signal:
```
E_t = (Σ_{p resolved at t} error(p)) / max(1, |P_resolved|)
```

Goal progress:
```
GP(o, b, G_t) = Σ_{g∈G_t} priority(g) · progress(g, post(o, b, ·))
```
where `progress` = fraction of goal pattern satisfied.

---

## 6. Parameter Adaptation

For each adaptable parameter `θ`:

```
θ ← θ + α · δ · e
e ← γ · e
```

with `α ∈ (0, α_max]`, `δ ∈ ℝ`, `e ∈ [0,1]`, `γ ∈ (0,1)`, followed by clamping to `[θ_min, θ_max]`.

Bounded update: `|Δθ| ≤ α_max |δ|`. Eligibility decay limits credit assignment. Engineering adaptation rule, not convergence proof.

---

## 7. Structural-Learning Gate

A structural change `Δ` is valid **iff**:

```
Valid(Δ) ⇔ ErrorReduction(Δ, D_val) > δ_err
            ∧ ¬Contradiction(Δ, S)
            ∧ Complexity(Δ) < κ_max
            ∧ RegressionSafe(Δ, D_val)
            ∧ MinimumEvidence(Δ)
```

**Definitions:**
- `D_train`: proposal/training split
- `D_val`: validation split used for selection
- `D_test`: untouched final test split, **never** used for routine proposal selection or hyperparameter tuning
- `ErrorReduction = E_baseline(D_val) - E_with_Δ(D_val)`
- `Contradiction`: hard constraint or mutual-exclusion violation
- `Complexity(Δ)`: bits via MDL encoding (`CONCEPT_AND_KNOWLEDGE_DISCOVERY.md` §2.5)
- `RegressionSafe`: no validation metric used by current task degrades beyond pre-registered tolerance
- `MinimumEvidence`: change supported by minimum distinct positive/negative cases required by mechanism

Thresholds `δ_err`, `κ_max`, tolerances are V1 hyperparameters, not mathematical constants.

---

## 8. Uncertainty Propagation

For derived relation:
```
certainty(r_out) = min_i certainty(r_i) · reliability(o) · composition_discount
```
All factors in `[0,1]`. Derivation never increases certainty.

Prediction records carry:
- `probability`: model probability of event at stated horizon
- `confidence`: calibrated reliability of model/context
- `uncertainty`: interval or variance for predicted state

Horizon increases state uncertainty through model's predictive variance. Does not justify arbitrary multiplicative reduction of binary event probability. Any horizon-dependent probability must come from model and be checked by calibration.

**Calibration** uses reliability diagram and Brier score:
```
BS = (1/N) Σ (prob_i - outcome_i)^2
```

Poor calibration triggers model revision (structural learning), not automatic relation invalidation.

---

## 9. Composition Confidence (C1–C6)

| Rule | Output Status | Confidence |
|------|---------------|------------|
| C1 Transitive | `inferred` | `min(c1,c2) · rel(compose)` |
| C2 Functional | `inferred` | `c1 · c2 · rel(compose)` |
| C3 Inverse | `inferred` | `c1 · rel(compose)` |
| C4 Causal chain | `hypothesized` | `c1 · c2 · 0.5` |
| C5 Spatial containment | `inferred` | `min(c1,c2) · rel(compose)` |
| C6 Analogical | `hypothesized` | `c1 · c2 · similarity · 0.3` |

All factors in `[0,1]`; therefore `c(out) ≤ min_i c(input_i)`. Composition **never** creates `observed` or `verified`. C4 and C6 **always** produce `hypothesized`.

---

## 10. Stability of Complete Coupled System

Implemented system bounded by construction:
1. Activation clamped to `[0, a_max]`
2. Dynamic variables clamped to `[x_min, x_max]`
3. Parameter updates bounded and clamped
4. Structural changes gated and versioned
5. Resource caps bound state size
6. Transactions roll back invalid operator effects

Sufficient for invariant bounded region. **Not a proof of asymptotic convergence, optimality, or absence of oscillation.** Convergence claims require separate theorem; not made here.

---

## 11. Numerical Requirements

| Requirement | Specification |
|-------------|---------------|
| Time step | Fixed `dt > 0`, same for activation and dynamic variables |
| Integration | Explicit Euler |
| Activation update | `a ← clamp((1-λdt)a + dt M_t a)` |
| Dynamic update | Per-variable Euler followed by saturation |
| V1 sufficient condition | `0 < λdt ≤ 1` and `sup_t ‖M_t‖∞ ≤ λ` |
| Precision | 64-bit float for dynamics |
| Determinism | Fixed `dt`, fixed summation order, fixed seeds |
| Runtime monitor | Warn if norm condition violated; clamp remains active |

---

## 12. Classification

| Class | Content |
|-------|---------|
| Established mathematics | Linear systems, spectral radius, Jordan forms, explicit Euler, Brier score |
| Established algorithms | Beam search, eligibility traces, typed matching, nested CV |
| Engineering proposal | State tuple, role-aware influence matrices, nine-phase transition, `Valid(Δ)` |
| Research hypothesis | H-S1, H-S2; convergence and scaling claims |

---

## 13. Corrections from Initial Drafts

| Initial Claim | Defect | Correction |
|---------------|--------|------------|
| `ρ(A) ≤ 1` guarantees boundedness | False for general matrices with unit Jordan blocks | Exact boundedness theorem + norm-based V1 sufficient condition |
| `W` node-to-node but `G=diag(g_r)` | Dimension mismatch when relation gates ≠ node gates | Define `M_t = Σ c_r γ_r B_r` on full node set |
| n-ary all-to-all propagation | Not justified, dimensionally ambiguous | Explicit role-pair weights; no undeclared propagation |
| `0 < λ_i dt ≤ 1` proves coupled stability | Scalar condition only | Restricted to scalar mode; coupled system only bounded by safeguards |
| Horizon multiplies probability by `0.95^h` | Arbitrary, not calibration-based | Probability from model; horizon expands state uncertainty |
| Causal chain verified by composition | Unsupported certainty | C4 outputs `hypothesized` only |

---

## 14. Testability

| Mechanism | Test |
|-----------|------|
| Activation propagation | Two-node chain with analytic solution |
| Role-aware n-ary propagation | Fixed arity-3 relation with known weights; compare one-step output |
| Stability | Random graphs; verify norm condition and bounded activation over 1000 steps |
| Jordan counterexample | Construct unit-Jordan matrix; verify unbounded powers |
| Dynamic variables | Scalar step response; verify Euler interval and saturation |
| Prediction error | Synthetic confirmed/refuted predictions |
| Calibration | Reliability diagram and Brier score on held-out predictions |
| `Valid(Δ)` | Synthetic proposal with known error reduction and complexity |