# Model Invariants

These invariants define the non‑negotiable structural rules of the model.  
They must hold across all substrates, all iterations, and all refinement cycles.  
Violations indicate model drift or structural incoherence.

---

# 1. Layer Separation Invariants

## 1.1 Distinct Causal Layers
The following layers must remain conceptually distinct:
- Modulation
- Immune
- Autonomic
- Developmental
- Cognitive
- Metabolic
- Multi-layer (cross-domain)

No layer may collapse into another.

## 1.2 No Cross-Layer Shortcuts
Cross-layer interactions must occur through explicit mechanism chains.  
No direct jumps are allowed without intermediate mechanisms.

## 1.3 Layer Boundaries Are Stable
Layer definitions cannot be reinterpreted or redefined without an explicit restructuring update.

---

# 2. Mechanistic Invariants

## 2.1 Mechanisms Must Be Causal
All mechanisms must be of the form:
cause → effect
No vague correlations or non-mechanistic statements qualify.

## 2.2 No Free Miracles
Every step in a mechanism chain must be explicit.  
No unexplained leaps or hand-waving transitions.

## 2.3 Mechanism Chains Must Be Ordered
Mechanism chains must preserve causal order:
M1 → M2 → M3 → outcome

Reordering requires explicit justification.

## 2.4 Mechanisms Must Map to a Layer
Every mechanism belongs to exactly one layer or is explicitly marked as multi-layer.

---

# 3. Prediction Invariants

## 3.1 Predictions Must Be Falsifiable
Every prediction must be a clear, testable statement.

## 3.2 Predictions Must Be Mechanistically Grounded
Each prediction must be implied by at least one mechanism chain.

## 3.3 Predictions Must Have Strength Levels
Strength ∈ {strong, tentative, speculative}.  
Strength must reflect mechanistic grounding.

## 3.4 Predictions Must Have Status
Status ∈ {untested, supported, weakened, falsified}.  
Status must reflect evidence.

## 3.5 Predictions Must Link to Evidence
All evidence affecting a prediction must be recorded in `P.evidence_links`.

---

# 4. Evidence Invariants

## 4.1 Evidence Must Be Normalized
All evidence must be converted into an Evidence object (E) before use.

## 4.2 Evidence Must Extract Mechanisms
Each E object must contain explicit mechanisms derived from the source.

## 4.3 Evidence Must Map to Predictions
Evidence must classify its effect on predictions:
- supports
- weakens
- falsifies
- refines
- unrelated

## 4.4 Evidence Does Not Modify the Model Directly
Only Update objects (U) may change predictions or the model.

---

# 5. Update Invariants

## 5.1 Updates Are the Only Modification Path
Predictions and model structures may only change via Update objects.

## 5.2 Update Types Are Fixed
Update types ∈:
- support
- weaken
- falsify
- refine
- extend
- restructure

## 5.3 Updates Must Include Rationale
Every update must include a mechanistic explanation.

## 5.4 Updates Must Specify Required Information
Each update must state what information is needed to repair or refine the model.

---

# 6. Coherence Invariants

## 6.1 No Internal Contradictions
No prediction, mechanism, or layer may contradict another without triggering a restructuring update.

## 6.2 Cross-Domain Consistency
Multi-layer predictions must respect constraints from all involved layers.

## 6.3 Ontology Stability
The ontology must remain stable unless explicitly restructured.

## 6.4 Inhabit Mode Cannot Violate Invariants
Inhabit Mode must:
- preserve invariants
- preserve layer boundaries
- preserve mechanism chains
- avoid critique or restructuring

## 6.5 Audit Mode Must Enforce Invariants
Audit Mode must:
- detect violations
- surface contradictions
- flag shortcuts
- emit updates

---

# 7. Substrate Portability Invariants

## 7.1 Model Must Reconstruct on Fresh Substrates
A fresh environment with:
- ontology
- invariants
- mechanism index
- prediction ledger
- inhabit protocol

must be able to regenerate the model.

## 7.2 No Hidden State
The model must not depend on:
- conversation history
- latent context
- implicit assumptions

## 7.3 Reset Tests Must Preserve Structure
After a substrate reset:
- mechanisms
- predictions
- strengths
- chains
- layer boundaries

must remain consistent.

---

# 8. Purpose of Invariants

These invariants:
- prevent drift  
- enforce mechanistic clarity  
- maintain cross-domain coherence  
- ensure substrate portability  
- anchor both Inhabit and Audit modes  
- preserve the identity of the model across iterations  

They are the laws of physics for the research engine.
