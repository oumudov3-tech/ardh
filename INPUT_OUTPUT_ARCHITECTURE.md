# ARDH — Input/Output Architecture

**Status:** Design-only. **Authoritative** I/O specification.

---

## 1. Purpose

ARDH separates modality-specific interpretation at the edge from modality-agnostic relational computation in the core. Language is an I/O modality, not the reasoning engine.

---

## 2. Pipeline

```
Raw input → Interpreter → Candidate observed assertions → Phase 1 → S_t
S_t → Core F → Relational results → Generator → Raw output
```

Interpreters produce `observed` records with `EvidenceID` and provenance. Generators render committed relational results.

---

## 3. V1 Modalities

| Modality | V1 | Interpretation | Output |
|----------|----|----------------|--------|
| Structured tables | ✓ | Rows→entities, columns→properties, FKs→relations | Tables/JSON/CSV |
| Mathematical expressions | ✓ | Symbolic parser → entities/relations | Symbolic/LaTeX/value |
| Restricted formal text | ✓ | Controlled grammar (deterministic) | Controlled text |
| Unrestricted NL | ✗ | **Post-V1 (Stage 6)** | — |
| Image/Audio/Video/Sensor/Code | ✗ | **Post-V1 (Stage 6)** | — |

**The controlled text grammar is explicit and deterministic. It is NOT unrestricted NLU.**

---

## 4. LLM Integration (Optional)

LLMs are optional interpreters/generators. Constraints:

1. **Core computes without an LLM**
2. LLM output enters as `observed` with `certainty < 1` and provenance
3. LLM **cannot** bypass operator selection, dynamics, or learning
4. Fallback: symbolic parsers only

---

## 5. Output

Output content determined by relational computation.

| Status | Output Treatment |
|--------|------------------|
| `observed`/`inferred`/`verified` | May be presented as definitive |
| `predicted`/`hypothesized`/`disputed` | **Must** be qualified as uncertain/candidate |

Every output relation carries: status, certainty, strength, provenance.

---

## 6. Edge Cases

| Input Condition | Behavior |
|-----------------|----------|
| Incomplete information | Partial assertions with `certainty < 1`; missing properties ≠ explicit `⊥` |
| Ambiguous input | Multiple candidate assertions; interpreter attaches certainty |
| Conflicting sources | Both committed as `observed` with `disputed` annotation; experiment proposed |
| Unrepresentable input | No assertion; logged; other modalities continue |
| Low interpreter confidence | Assertion created with low certainty; downstream operators filter by threshold |

**Evidence is committed immediately in Phase 1 and never rolled back by later phases.** (`EXECUTION_AND_REASONING_LIFECYCLE.md` §3.1)

---

## 7. V1/Post-V1 Boundary

| Modality | V1 | Post-V1 |
|----------|----|---------|
| Structured tables | ✓ | — |
| Mathematical expressions | ✓ | — |
| Restricted formal text | ✓ | — |
| Unrestricted NLU | ✗ | Stage 6 (research) |
| Image | ✗ | Stage 6 (research) |
| Audio | ✗ | Stage 6 (research) |
| Video | ✗ | Stage 6 (research) |
| Sensor | ✗ | Stage 6 (research) |
| Code | ✗ | Stage 6 (research) |
| Optional LLM I/O | ✓ | ✓ |
| Template generation | ✓ | ✓ |

---

## 8. Summary

Modality-specific at the edge, relational at the core. Evidence provenance preserved. No unrestricted NLU or mandatory LLM dependency claimed.