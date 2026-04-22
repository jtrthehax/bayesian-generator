# BAOFL Research Engine

A mechanistic, ontology-based research engine for modeling human
regulation — built to run inside an LLM context window as a
persistent, drift-resistant knowledge structure.

---

## What This Is

This is not a collection of notes. It is a typed, auditable research
engine with four object classes, seven causal layers, formal invariants,
layer-boundary contracts, and two separable operating modes.

The engine encodes a unified theory of human regulation called the
**BAOFL model**, built around a single causal chain:

> Pressure → Breath → Oxygen → Autonomic Tone → Oscillatory Coherence
> → Prediction Windows → Attractor Regimes → Tissue and Behavioral Outputs

The central claim is that **prediction window width** is the integrating
variable — simultaneously physiological, cognitive, emotional, and
behavioral. The architecture is scale-invariant: the same structure
applies to individuals, institutions, economies, and cultures.

---

## Why the Architecture Matters

Most research knowledge systems are flat: linked documents, tagging
systems, or graph databases with no structural laws.

This engine has:

- **Typed objects** — every node is a Mechanism, Prediction, Evidence,
  or Update object with a defined schema and invariant constraints
- **Layer separation** — seven causal layers (Modulation, Immune,
  Autonomic, Developmental, Cognitive, Metabolic, Multi-layer) that
  cannot collapse into each other
- **Layer-boundary contracts** — explicit rules about what can and
  cannot cross each layer interface, enforced at audit time
- **No free miracles** — every step in a mechanism chain must be
  explicit; hand-waving transitions are invariant violations
- **Mode separation** — generative reasoning (Inhabit Mode) and
  critical reasoning (Audit Mode) are formally separated and cannot
  be mixed within a session
- **Substrate portability** — the model can reconstruct itself from
  ontology + invariants + mechanism index alone, verified by
  periodic reset tests

The governing invariant that sequences all development:

> Prediction depth increases only when structural coherence increases.
> Structural coherence increases only when cross-layer contracts are
> explicit. Therefore: adding content without tightening architecture
> reduces predictive depth.

---

## Object Types

| Object | Role |
| --- | --- |
| **Mechanism (MECH)** | Atomic causal statement: cause → effect |
| **Prediction (P)** | Falsifiable claim grounded in a mechanism chain |
| **Evidence (E)** | Normalized paper summary mapped to predictions |
| **Update (U)** | The only object that may modify predictions or the model |

Updates are typed: `support`, `weaken`, `falsify`, `refine`,
`extend`, `restructure`. Evidence does not modify the model directly —
it informs Updates, which are the sole modification path.

---

## Operating Modes

### Inhabit Mode
Generative reasoning from inside the model.
- Extends mechanism chains
- Generates new predictions
- Explores cross-domain implications
- Cannot critique, audit, or emit Update objects
- Governed by `protocol-inhabit.md`

### Audit Mode
Critical stress-testing of the model.
- Checks invariant compliance
- Maps evidence to predictions
- Detects contradictions and gaps
- Emits Update objects only — does not generate predictions
- Governed by `protocol-audit.md`

Mode separation is enforced structurally, not by convention. If
generative reasoning and critical reasoning run in the same context,
the mode has been violated.

---

## Current Scale

- 70+ Mechanism files across 7 layers
- 33+ Prediction files across 6 domains
  (Metabolic, Autonomic, Cognitive, Immune, Developmental, Multi-layer)
- ~20 Evidence objects ingested from peer-reviewed sources
- Substrate reset test passed at current complexity
- Falsification map with null-result, misinterpretation, and timing
  predictions
- Dynamic Dataview indexing across all object types

---

## Falsification Architecture

The model is not just falsifiable in principle — it maintains a
falsification map with three prediction types:

- **Null result predictions** — specific study designs that will
  produce null results, with mechanistic explanation of why
- **Misinterpretation predictions** — findings that will be claimed
  to support competing frameworks but are better explained by this model
- **Timing predictions** — which domain will produce the first strong
  replication and why that domain is more tractable

---

## Repo Structure

```
ontology.md ← 7 layers, 4 object types, core relations
/invariants.md ← 8 invariant categories — structural laws
/layer-boundary-contracts.md ← 5 layer interface contracts
/protocols/
protocol-inhabit.md
protocol-audit.md
/mechanisms/
MECH-COG-007.md ← example: external temporal frame substitution
MECH-MET-019.md ← example: metabolic trap bistability
/predictions/
P-COG-002.md ← example prediction with full spec
/evidence/
E-COG-PRECISION-BAYES-2021-01.md ← example evidence object
/docs/
session-starter.md
BAOFL-next-steps.md
```

---

## What This Demonstrates

- Typed knowledge representation with enforced structural invariants
- Mode separation as an architectural constraint, not a convention
- LLM sessions used as a stateless compute substrate with persistent
  structured state
- Drift detection via substrate reset testing
- Bayesian updating with a formal modification pathway
- Falsification architecture with predictive failure mapping

---

## Status

Active development. Currently completing cross-layer boundary contracts
and expanding the falsification map before resuming large-scale
evidence ingestion. Sequencing is governed by the coherence invariant
above — architecture before content.