# Ontology — Canonical Model Structure

This ontology defines the conceptual architecture, layers, objects, and relations used throughout the research engine.  
It is the root of the system and must remain stable across substrates.

---

# 1. Core Layers

The model is organized into distinct mechanistic layers.  
Each layer represents a coherent causal domain with its own primitives and constraints.

## 1.1 Modulation Layer
Mechanisms that regulate precision, gain, thresholds, and global control signals.

## 1.2 Immune Layer
Mechanisms governing immune activation, tolerance, surveillance, and inflammatory dynamics.

## 1.3 Autonomic Layer
Mechanisms involving sympathetic/parasympathetic balance, HRV, vagal tone, and autonomic regulation.

## 1.4 Developmental Layer
Mechanisms involving lineage commitment, morphogenesis, patterning, and developmental constraints.

## 1.5 Cognitive Layer
Mechanisms involving inference, prediction, attention, error signals, and cognitive modulation.

## 1.6 Metabolic Layer
Mechanisms involving energy allocation, mitochondrial function, metabolic signaling, and resource constraints.

## 1.7 Multi-Layer / Cross-Domain
Mechanisms that span or couple multiple layers, forming integrated causal chains.

---

# 2. Core Object Types

The system uses four primary object types.

## 2.1 Mechanism (M)
Atomic causal statements of the form:
cause → effect

Mechanisms are the building blocks of all predictions and explanations.

## 2.2 Prediction (P)
Falsifiable statements implied by mechanism chains.  
Each prediction includes:
- domain
- mechanism chain
- strength
- status
- evidence links

## 2.3 Evidence (E)
Normalized summaries of external findings.  
Each evidence object includes:
- mechanisms extracted from the source
- domain assignment
- effects on predictions

## 2.4 Update (U)
Structured outputs from Audit Mode indicating:
- support
- weakening
- falsification
- refinement
- extension
- restructuring

Updates modify predictions or the model itself.

---

# 3. Core Relations

These relations define how objects interact.

## 3.1 Mechanistic Relations
- `supports`
- `weakens`
- `falsifies`
- `refines`
- `extends`
- `constrains`
- `depends_on`

## 3.2 Structural Relations
- `layer_of` (mechanism → layer)
- `implies` (mechanism chain → prediction)
- `touches` (evidence → prediction)
- `updates` (update → prediction or model)

---

# 4. Mechanism Chains

A mechanism chain is an ordered sequence of mechanisms forming a causal pathway:
M1 → M2 → M3 → outcome


Rules:
- chains must be explicit
- no skipped steps
- no “free miracles”
- uncertainty must be marked

---

# 5. Prediction Structure

Predictions must:
- be mechanistically grounded
- be falsifiable
- belong to a domain
- have a strength level
- have a status
- link to evidence

Strength levels:
- strong
- tentative
- speculative

Status levels:
- untested
- supported
- weakened
- falsified

---

# 6. Evidence Structure

Evidence must:
- be normalized into an E object
- extract mechanisms
- map to predictions
- classify effects
- include rationale

Evidence does not modify the model directly; it informs updates.

---

# 7. Update Structure

Updates must:
- specify type
- specify target
- include mechanistic rationale
- list affected predictions
- list triggering evidence
- specify required information for repair or refinement

Updates are the only objects that modify predictions or the model.

---

# 8. Invariants (Pointers)

The ontology is governed by invariants defined in:
- `[[Model/invariants]]`

These invariants:
- prevent drift
- preserve layer boundaries
- enforce mechanistic clarity
- maintain cross-domain coherence

---

# 9. Purpose of the Ontology

This ontology:
- defines the conceptual space of the model
- ensures substrate portability
- enables deterministic reasoning
- supports Bayesian refinement
- anchors both Inhabit and Audit modes
- prevents conversational drift
- maintains long-term coherence

It is the root of the research engine and must remain stable across all iterations.
