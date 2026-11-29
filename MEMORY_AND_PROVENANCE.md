# ARDH — Memory and Provenance

**Status:** Design-only. **Authoritative** memory, evidence, provenance, versioning, and recovery specification.

---

## 1. Purpose

Memory stores the state, evidence, derived knowledge, procedures, models, and history needed by computation. Memory supports operators; it does not replace them.

---

## 2. Stores

| Store | Content | Role |
|-------|---------|------|
| Working state | `S_t` | Active substrate |
| Evidence ledger | Append-only `T_t^obs` | Source assertions, **never auto-deleted** |
| Episodic experience | Transition entries in `T_t` | Replay/audit |
| Relational knowledge | `R_t` | Facts and candidates |
| Concepts | `H_t` kind `concept` | Abstractions |
| Predictive models | `H_t`/`M_t` | Prediction |
| Procedural memory | Procedures/macros | Reusable pipelines |
| Operator history | `M_t`/`L_t` | Selection/adaptation |
| Failed hypotheses | `refuted` records | Dead-end avoidance |
| Verified discoveries | `verified` items | Consolidated knowledge |
| Provenance | `provenance`, `derived_from` | Traceability |
| Learning history | `L_t` | Versions/rollback |

All stores use the same typed symbolic + hypergraph + vector representation.

---

## 3. Evidence Ledger

`T_t^obs` is **append-only**. Each entry:

```
EvidenceRecord = ⟨ EvidenceID, source, interpreter, timestamp,
                    assertion, certainty, provenance ⟩
```

**Rules:**
- Accepted evidence is **never automatically deleted**
- Later operator failure does **not** remove it
- Contradiction marks claims `disputed`, not deleted
- Refutation is a status change, not evidence deletion

---

## 4. Transition Log and Snapshots

Transition entries store **deltas, not full states**:

```
⟨ S_t, O_t, I_t, G_t, C_t, ΔS, outcome, error ⟩
```

Periodic snapshots and immutable versions allow reconstruction. `|T_t| ≤ T_max`; oldest transition entries may be evicted, evidence entries retained under evidence-retention policy.

---

## 5. Retrieval

Retrieval by: type, structural match, similarity, activation, provenance/certainty. Ranking uses: relevance, certainty, recency, activation.

---

## 6. Updating and Versioning

| Item | Versioned On |
|------|--------------|
| Relation | Structural change |
| Concept | Structural revision |
| Operator/procedure | Promotion/retirement |
| Predictive model | Revision |

Parameter adaptation updates bounded fields **without** incrementing structural version. Prior versions remain in `L_t`.

---

## 7. Consolidation

Verified items receive `consolidated = true`. Modification requires higher error reduction and lower complexity cap. Consolidation protects knowledge; it does **not** make it unrevisable.

---

## 8. Contradiction Policy

When active claims conflict:

1. **Neither is auto-invalidated**
2. Both remain with original status + `disputed` annotation in `L_t`
3. Contradiction recorded in `L_t`
4. Discriminating experiment proposed
5. Pending resolution: claims excluded from hard inference
6. If one later refuted: status → `refuted`; descendants re-evaluated
7. **Original evidence and provenance preserved**

**This policy does not decide truth by recency or confidence.**

---

## 9. Deletion

Deletion is rare and controlled:

- **Candidates only:** low strength/certainty, unused, non-consolidated
- Dependency check over `derived_from` transitive closure
- Tombstone for `T_tombstone` steps
- **Evidence, provenance, and refuted source records are NEVER deleted**

**Deleted ≠ refuted.** Refuted records remain as epistemic trace.

---

## 10. Provenance

Every relation carries `provenance` and `derived_from`. Derivation graph must be acyclic. Provenance enables:
- Traceability
- Cascading revision
- Circularity detection
- Independence checks

**Certainty propagation:**
```
certainty(out) = min(certainty(inputs)) · reliability · discount
```

---

## 11. Recovery

| Failure | Recovery |
|---------|----------|
| Operator rollback | Restore `S_t^E`; retain evidence |
| Corruption | Last valid snapshot + replay delta log |
| Structural degradation | Rollback to consolidated version |
| Deletion error | Restore from tombstone |

**Rollback must not corrupt unrelated state or delete evidence.**

---

## 12. Resource Limits (V1)

| Resource | V1 Limit |
|----------|----------|
| Relations | 50,000 |
| Concepts | 5,000 |
| Operators | 100 |
| Embedding dimension | 256 |
| Transition log | 1,000 |
| Snapshots | 50 |
| Provenance depth | 20 |
| Tombstone retention | 10,000 steps |

---

## 13. V1/Post-V1 Boundary

V1 includes: evidence ledger, delta logs, snapshots, versioning, consolidation, contradiction policy, controlled deletion, provenance, recovery, caps.

**Post-V1 (Stage 5):** Long-term episodic replay and cross-episode generalization.

---

## 14. Summary

Evidence is append-only and authoritative. Derived state is versioned and transactional. Contradiction preserves both claims. Deletion is dependency-checked and tombstoned. Refuted knowledge is retained, not confused with deleted data.