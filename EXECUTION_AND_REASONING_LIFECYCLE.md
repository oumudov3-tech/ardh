# ARDH — Execution and Reasoning Lifecycle

**Status:** Design-only. **Authoritative** execution, transaction, concurrency, and recovery specification.

---

## 1. Purpose

Defines the nine-phase transition, exact transaction boundaries, atomicity, failure handling, contradiction handling, concurrency, and recovery. Distinguishes evidence persistence from reasoning rollback and post-commit learning.

---

## 2. Lifecycle

```
S_t
  → Phase 1: Interpret           (evidence transaction)
  → Phase 2: Select & Bind
  → Phase 3: Execute
  → Phase 4: Dynamic Sub-step
  → Phase 5: Propagate
  → Phase 6: Validate            (reasoning commit/rollback)
  → Phase 7: Resolve Predictions (post-commit)
  → Phase 8: Learn               (proposal transaction)
  → Phase 9: Record              (append-only)
→ S_{t+1}
```

`F = φ9 ∘ φ8 ∘ φ7 ∘ φ6 ∘ φ5 ∘ φ4 ∘ φ3 ∘ φ2 ∘ φ1`

---

## 3. Phase Specifications

### 3.1 Phase 1 — Interpret

| Aspect | Specification |
|--------|---------------|
| Input | Raw input `I_t`, persistent `S_t` |
| Operation | Invoke modality interpreter; produce candidate observed assertions |
| Output | Evidence records appended to `T_t`; observed relations added to `R_t` |
| Precondition | Interpreter available |
| Postcondition | Every accepted assertion has `EvidenceID`, provenance, certainty |
| Failure | Parse error yields no assertion; other modalities continue |
| **Critical Rule** | **Accepted evidence is committed immediately and is NEVER rolled back by later phases** |

State after Phase 1 denoted `S_t^E`.

---

### 3.2 Phase 2 — Select & Bind

| Aspect | Specification |
|--------|---------------|
| Input | `S_t^E`, goals `G_t`, constraints `C_t`, operator state `M_t` |
| Operation | Filter by type/activation/status; find bindings (VF2); score; select beam |
| Output | Operator `o` and binding `b`, or `no_applicable_operator` |
| Precondition | At least one applicable binding |
| Postcondition | `pre(o, b, S_t^E) = true` |
| Failure | No operator: skip Phases 3–6, run contradiction check, record no-op |

**Binding:** Bounded typed subgraph matching using VF2 algorithm with constraints:
- Maximum arity: 4
- Beam width: ≤10
- Maximum depth: ≤5
- Node/edge type compatibility required

---

### 3.3 Phase 3 — Execute

| Aspect | Specification |
|--------|---------------|
| Input | `o`, `b`, working state `S^W` initialized from `S_t^E` |
| Operation | Apply `exec` primitives atomically |
| Output | `S^W` and `ok/fail` |
| Precondition | `pre` true |
| Postcondition | `post` true on success |
| Failure | Discard `S^W`; return fail; **evidence remains** |

---

### 3.4 Phase 4 — Dynamic Sub-step

Integrate activation and dynamic variables over `dt` using equations in `DYNAMICS_AND_MATHEMATICAL_FOUNDATIONS.md` §3–4.

- V1 sufficient condition: `0 < λdt ≤ 1` and `sup_t ‖M_t‖∞ ≤ λ`
- Clamping always applied
- Numerical failure: clamped and logged, not treated as proof of stability

---

### 3.5 Phase 5 — Propagate

Update derived strengths/certainties, activation reach within depth `D`, and constraint violation costs.

- Depth/budget truncation recorded; **not a stability proof**

---

### 3.6 Phase 6 — Validate (Reasoning Commit Point)

| Aspect | Specification |
|--------|---------------|
| Input | `S^W`, `o`, `b`, hard constraints |
| Operation | Check `post`, hard constraints (via `ConstraintPredicate` evaluation per `INTERNAL_STATE...` §6), contradiction predicates |
| **Commit** | `S_{t+1}^R = S^W`; reasoning delta becomes persistent |
| **Rollback** | `S_{t+1}^R = S_t^E`; **operator delta discarded** |
| **Evidence** | **Phase 1 evidence remains committed in both cases** |
| Contradiction | Recorded as `disputed`; **not** treated as ordinary postcondition failure |

**Rollback target is `S_t^E` (post-evidence), NOT pre-Interpret `S_t`.**

---

### 3.7 Phase 7 — Resolve Predictions

For each prediction whose horizon has elapsed (`t_current ≥ t_generated + h`):

1. Compare `relation_template` with `S_{t+1}^R`
2. Set status: `confirmed`, `refuted`, or `inconclusive`
3. Compute error (per `DYNAMICS...` §5)
4. Append `prediction_resolution` record to `T_t`

**This is a separate post-commit transaction.** A failed evaluation marks prediction `inconclusive`; it **does not** invalidate committed reasoning state or any relation.

---

### 3.8 Phase 8 — Learn

1. Propose `Δ` from `D_train`
2. Evaluate on `D_val` in controlled simulation
3. Check `Valid(Δ)` (per `LEARNING_ARCHITECTURE.md` §4)
4. Commit by versioned compare-and-swap, or reject

**Validation shard rotation:** If `D_val` reused for more than 3 consecutive proposal evaluations, rotate to fresh validation shard drawn from `D_train`, or use nested 3-fold cross-validation on `D_train ∪ D_val` to prevent overfitting to single validation set.

A failed or rejected proposal has **no effect** on `S_{t+1}^R`. A committed learning change is a separate versioned transaction.

---

### 3.9 Phase 9 — Record

Append transition record and update learning state. If storage fails, log and continue; **committed state is not rolled back**.

---

## 4. Transaction Boundaries

| Transaction | Contents | Commit | Rollback/Discard |
|-------------|----------|--------|------------------|
| Evidence | Phase 1 assertions | Immediate append to `T_t` | **Never automatic** |
| Reasoning | Phases 2–6 | `S_{t+1}^R` | Operator delta discarded; evidence retained |
| Prediction evaluation | Phase 7 | Prediction status/error | Evaluation marked inconclusive |
| Learning proposal | Phase 8 | Versioned `Δ` | Proposal discarded |
| Record | Phase 9 | Append-only log | Best effort |

### 4.1 What Persists

- All accepted observed evidence
- Committed reasoning state
- Prediction records and resolutions
- Committed learning versions
- Failure/contradiction records

### 4.2 What Is Discarded

- Uncommitted operator deltas
- Scratch simulations
- Rejected learning proposals
- Speculative beam branches

### 4.3 What Is Versioned

- Relations, concepts, procedures, operators, predictive models
- Structural learning commits

### 4.4 What Must NEVER Be Deleted Automatically

- Source evidence
- Provenance chains
- Refuted records needed for trace
- Committed version history

### 4.5 Contradiction versus Failure

| Event | Meaning | State Effect |
|-------|---------|--------------|
| Conflicting input evidence | Two observed claims conflict | Both retained; `disputed` annotation; experiment proposed |
| Contradictory hypotheses | Derived claims conflict | Derived delta rolled back or marked `disputed` |
| Operator execution failure | Primitive/postcondition failure | Operator delta rolled back |
| Postcondition failure | Declared postcondition false | Operator delta rolled back |
| Hard constraint violation | State invariant false | Operator delta rolled back |
| Experimentally refuted claim | Decisive evidence against | Status `refuted`; evidence retained |
| Source unreliability | Provenance quality low | Certainty reduced; source flagged; **no automatic deletion** |

---

## 5. Atomicity Rules

1. Phase 1 evidence commit is append-only
2. Phases 2–6 are one reasoning transaction
3. Phase 6 is the **only** reasoning commit point
4. Phase 7 cannot roll back Phase 6
5. Phase 8 cannot alter accepted result unless its own commit passes
6. A failed operator **cannot erase valid source evidence**
7. A contradiction is **not** an ordinary postcondition failure

---

## 6. Concurrency

- Within a step: single-threaded and atomic
- Across steps: sequential by default
- Beam evaluation: speculative scratch copies
- Persistent state mutation: compare-and-swap on `StateVersionID`
- If two workspaces derive from same committed version:
  1. First commit wins
  2. Second commit fails CAS
  3. Second workspace rebased on new version and recomputed, or aborted
  4. **No silent overwrite**

---

## 7. Failure Semantics

| Phase | Failure | Behavior |
|-------|---------|----------|
| 1 | Parse/interpreter | No assertion; continue |
| 2 | No operator | No-op transition; contradiction check; record |
| 3 | Primitive/post | Discard working delta |
| 4 | Numerical | Clamp, log, continue |
| 5 | Depth/budget | Truncate, record |
| 6 | Hard/contradiction | Rollback reasoning delta; **evidence retained** |
| 7 | Evaluation | Inconclusive; continue |
| 8 | Validation/CAS | Reject; continue |
| 9 | Storage | Log; continue |

---

## 8. Termination

Episode halts on:
- Goal satisfaction
- No applicable operator
- Step limit
- Stability window (activation change < threshold for N steps)
- Budget exhaustion
- Explicit halt

**Stability is a stopping heuristic, not a convergence proof.**

---

## 9. Answer Generation

Answers report only committed relations with status, certainty, strength, provenance, and relevant prediction uncertainty. `predicted`/`hypothesized`/`disputed` content is **never** presented as fact.

---

## 10. Recovery

### 10.1 Rollback Recovery

Restore `S_t^E`; discard operator delta; record failure; try next beam candidate.

### 10.2 Corruption Recovery

Detect invariant violation; restore last valid snapshot; replay delta log; mark corrupted components retired.

### 10.3 Structural Degradation

If held-out error increases over monitoring window, roll back to last consolidated version. **Evidence is not deleted.**

---

## 11. Cost Model

Per-cycle cost = sum of:
- Interpretation
- Matching
- Operator execution
- Dynamics integration
- Propagation
- Validation
- Prediction resolution
- Amortized learning
- Record costs

Exceeding budget `B` halts with partial result; **never commits partial operator effects**.

### V1 Cost Values (cost units)

| Component | Cost |
|-----------|------|
| Interpretation | 5 |
| Subgraph matching | 3 |
| Operator execution | Per-operator cost (see `OPERATOR_ARCHITECTURE.md`) |
| Dynamics integration | 2 per active node |
| Propagation | 1 per affected relation per depth step |
| Validation | 2 per hard constraint checked |
| Prediction resolution | 3 per resolved prediction |
| Amortized learning | 10 (periodic batch) |
| Record/append | 1 per log entry |

---

## 12. Summary

The execution model has:
- One **evidence transaction** (Phase 1)
- One **reasoning transaction** (Phases 2–6)
- One **prediction-evaluation transaction** (Phase 7)
- One **learning-proposal transaction** (Phase 8)
- One **append-only record** (Phase 9)

**Phase 6 commits reasoning; Phase 1 evidence survives; Phase 7 cannot invalidate committed reasoning; Phase 8 cannot affect accepted result unless separately committed.**