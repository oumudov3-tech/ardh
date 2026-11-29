# ARDH — Concept and Knowledge Discovery

**Status:** Design-only. **Authoritative** concept-formation, relationship-discovery, and composition specification.

---

## 1. Purpose

Defines how ARDH forms candidate concepts, tests them, discovers candidate relationships, and applies typed composition rules. Separates candidate status from verified status and defines evidence required for promotion.

---

## 2. Concept Formation

### 2.1 Definition

A concept is a higher-order structure:

```
concept = ⟨ id, signature, essential, incidental, instances,
            abstraction_level, certainty, provenance, verified,
            version, consolidated ⟩
```

**A concept is an intentional abstraction, not a cluster. A candidate concept is not a universal claim.**

### 2.2 Pipeline

```
Structure extraction
  → Repeated-pattern detection
  → Candidate signature
  → Essential/incidental analysis
  → MDL compression
  → Candidate concept
  → Six held-out generalization tests
  → Verified concept or rejected candidate
```

### 2.3 Structure Extraction and Similarity

A structure is a connected typed subgraph around active entities. `compare` computes bounded typed-subgraph similarity plus optional embedding similarity. Structures with similarity ≥ `θ_sim` form a candidate instance set.

### 2.4 Essentiality Testing (Discriminative)

For candidate signature `σ`, positive set `P`, negative/contrast set `N`:

```
Coverage(σ) = |{p∈P : p satisfies σ}| / |P|
FPR(σ)      = |{n∈N : n satisfies σ}| / |N|
```

A property/relation `p` is **essential** **iff**:
1. Every positive instance satisfies `p`; **AND**
2. Removing `p` from the signature raises `FPR` above `α_fp`, or causes a known counterexample to satisfy the signature.

Otherwise `p` is **incidental**.

*Removing a conjunct cannot reduce positive coverage. Essentiality is a discriminative/minimality test, not a monotone coverage test.*

### 2.5 MDL Encoding (Versioned Profile v1)

Let `L(·)` be a prefix-free code length in bits. Use a versioned encoding profile:

**Encoding Profile v1 (frozen):**
| Symbol | Code Length |
|--------|-------------|
| Relation symbol | `⌈log2(\|RelVocab\|+1)⌉` bits |
| Type symbol | `⌈log2(\|TypeVocab\|+1)⌉` bits |
| Role symbol | `⌈log2(\|RoleVocab\|+1)⌉` bits |
| Variable ID | Self-delimiting Elias gamma coding |
| Unseen symbol | Escape code (1 bit) + raw UTF-8 length + bytes |
| Binding | Variable→entity mapping via ranked entity IDs |
| Residual | Per-observation error coding |

All codes use length-prefix or self-delimiting schemes to ensure unique decodability. Profile version recorded in `concept.metadata.encoding_profile`. Implementations may optimize encoding efficiency but must preserve the specified MDL objective and comparability.

For signature `σ`:
```
L_concept = L(σ) + L(essential) + Σ_{s∈P} L(binding_s | σ)
L_individual = Σ_{s∈P} L(s)
```

**Compression test:**
```
L_concept < L_individual
```
with ratio `L_individual / L_concept > 1.0`.

`L(σ)` encodes relation symbols, arity, role schema, variable types, essential/incidental mask. `L(binding_s|σ)` encodes variable-to-entity binding and incidental properties. `L(s)` encodes full instance structure.

This defines what is compressed and the model-complexity term. No universal prior assumed.

### 2.6 Minimum Evidence

| Stage | Minimum Evidence |
|-------|------------------|
| Candidate concept | At least 2 distinct positive structures |
| Verified concept | At least 5 distinct positive instances AND at least 5 negative/contrast cases, PLUS held-out evaluation |

**Two or three examples may create a candidate; they NEVER establish a universal concept.**

### 2.7 Six Generalization Tests (All Held-Out)

| Test | Criterion |
|------|-----------|
| Coverage | Held-out positive coverage ≥ 0.8 |
| Essentiality | Removing each essential property raises FPR above `α_fp` on held-out negative set |
| Distinctiveness | FPR on contrasting concepts < 0.2 |
| Stability | Signature unchanged under small typed perturbations |
| Predictive utility | Concept reduces held-out prediction error by more than `δ_err` |
| Negative-example tolerance | Zero known false positives in held-out negative set |

**Promotion to `verified` requires: ALL six tests + minimum evidence + no unresolved contradiction.** Otherwise concept remains a candidate.

### 2.8 Distribution Shift

Stability tested under typed perturbations. If out-of-distribution held-out set available, reported separately. Absence of OOD set prevents OOD claim; does not imply robustness.

### 2.9 Lifecycle and V1 Boundary

| Stage | V1 | Post-V1 |
|-------|----|---------|
| Created | ✓ | ✓ |
| Candidate | ✓ | ✓ |
| Verified | ✓ (with held-out evidence) | ✓ |
| Revised/split | ✗ | Stage 3 (research) |
| Refuted | ✓ (retained) | ✓ |

**V1 abstraction level is at most 1. Higher-order concepts are Post-V1 (Stage 3).**

---

## 3. Relationship Discovery

### 3.1 Candidate Sources

| Source | Mechanism | Output |
|--------|-----------|--------|
| Structural comparison | Recurring subgraphs suggest a relation | Candidate pattern |
| Typed composition | C1–C6 | Relation with rule status |
| Hypothesis generation | Goal gap + analogy/residual | `hypothesized` |
| Prediction residuals | Relations that would reduce error | Candidate |
| Analogy | Map relation via structural similarity | `hypothesized` |

**Every candidate carries:** source mechanism, supporting evidence, contradicting evidence, assumptions, predictions, discriminating experiment, promotion/rejection conditions.

### 3.2 Status Progression

```
hypothesized → inferred → verified
               ↘ refuted
```

`disputed` used when active claims conflict. **Self-derived evidence is never independent confirmation.**

### 3.3 Promotion to `verified`

A candidate is promoted to `verified` **only when**:
1. Independent evidence exists
2. No contradiction with verified knowledge
3. Held-out error reduction exceeds `δ_err`
4. Counterexample search survives
5. **For causal claims: a real discriminating experiment confirms it and rejects alternatives** (Post-V1, Stage 4)

The last condition is **Post-V1**. V1 may retain a causal claim as `inferred` or `hypothesized`, never `verified`.

---

## 4. Composition Rules C1–C6

| Rule | Inputs | Output | Preconditions | Output Status | Confidence | Failure/Counterexample |
|------|--------|--------|---------------|---------------|------------|------------------------|
| C1 Transitive | `R(x,y)`, `R(y,z)` | `R(x,z)` | `R.transitive`; same domain | `inferred` | `min(c1,c2)·rel` | Non-transitive `R`; type mismatch |
| C2 Functional | `f(x,y)`, `g(y,z)` | `g∘f(x,z)` | Functional declarations; type chain | `inferred` | `c1·c2·rel` | Non-functional relation; ambiguous inverse |
| C3 Inverse | `R(x,y)` | `R⁻¹(y,x)` | `R.invertible` | `inferred` | `c1·rel` | Non-invertible or asymmetric relation |
| C4 Causal chain | `causes(x,y)`, `causes(y,z)` | `causes(x,z)` | Temporal precedence; mechanism plausibility | `hypothesized` | `c1·c2·0.5` | Confounding, reverse causation, missing temporal order |
| C5 Spatial containment | `contains(a,b)`, `contains(b,c)` | `contains(a,c)` | Transitive spatial type; same frame | `inferred` | `min(c1,c2)·rel` | Different spatial frames; non-transitive containment |
| C6 Analogical | `R(a,b)`, `sim(a,a')`, `sim(b,b')` | `R(a',b')` | Type compatibility; analogy threshold | `hypothesized` | `c1·c2·sim·0.3` | Superficial similarity; domain mismatch |

**General Invariant:**
```
c(out) = min_i c(input_i) · reliability(compose) · discount ≤ min_i c(input_i)
```

**Composition NEVER creates `observed` or `verified`. C4 and C6 ALWAYS produce `hypothesized`.**

### 4.1 Contradiction in Composition

If a composed relation contradicts a verified relation:
- Composed relation is `hypothesized` or `disputed`
- Neither source is auto-invalidated
- Discriminating experiment recorded

---

## 5. Alternatives and Counterexamples

For each candidate, the system records:
- Alternative explanations
- Counterexamples from `T_t` / `R_t`
- Discriminating experiment designed by `simulate`

**Simulation can design an experiment; it cannot constitute real-world verification.**

Selection prefers: independent support, consistency, held-out predictive power, simplicity.

---

## 6. V1/Post-V1 Boundary

| Capability | V1 | Post-V1 |
|------------|----|---------|
| Level-1 candidate concepts | ✓ | ✓ |
| Essential/incidental analysis | ✓ | ✓ |
| MDL encoding | ✓ | ✓ |
| Six held-out tests | ✓ | ✓ |
| Candidate relationships | ✓ | ✓ |
| C1–C6 composition | ✓ | ✓ |
| Concept revision/split | ✗ | Stage 3 (research) |
| Higher-order concepts (level >1) | ✗ | Stage 3 (research) |
| Counterfactual discovery | ✗ | Stage 4 (research) |
| Real causal verification | ✗ | Stage 4 (research) |

---

## 7. Summary

Concepts are intentional, evidence-gated abstractions. Essentiality is discriminative (FPR-based). MDL has a defined versioned encoding. Two examples create a candidate, never a universal concept. Composition is typed and never upgrades certainty. C4/C6 remain hypotheses. Real causal verification is Post-V1 (Stage 4).