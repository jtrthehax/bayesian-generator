---
aliases:
title: P-COG-002
tags:
  - prediction
  - cognitive
  - precision-gain
  - lexical-retrieval
  - bandwidth
  - BAOFL
date: 2026-04-17
id: P-COG-002
domain: cognitive
statement: Under low precision gain conditions, lexical retrieval will show increased semantic neighbor substitutions — words adjacent in meaning or sound rather than exact target matches — with substitution rate tracking precision gain state rather than vocabulary size or general cognitive ability.
mechanism_chain: MECH-MOD-021 → MECH-COG-001 → lexical search resolution narrowing →  semantic neighbor substitution
strength: tentative
status: partially supported
evidence_links:
  - E-COG-TOT-2026-01
  - E-COG-HRV-CONTROL-2014-01
last_updated: 2026-04-17
type: prediction
population: Individuals with low precision gain states — depression, burnout, post-exertional malaise, long COVID; neurodivergent adults with state-dependent word-finding variability; within-subject design available across high/low bandwidth sessions
falsification_condition: Within-subject lexical retrieval task shows no difference in semantic neighbor substitution rate between high-precision-gain and low-precision-gain sessions matched for vocabulary and education — demonstrating that precision state does not modulate search resolution
secondary_prediction: Precision gain interventions (slow breathing, metabolic restoration) should restore lexical specificity before other cognitive measures recover — confirming word retrieval as a direct readout of search resolution width rather than a downstream cognitive integration product
evidence_priority: high
has_challenge: false
challenge_status: none
---

# Prediction: P-COG-002

id: 
P-COG-002

domain: 
cognitive

statement: 
Under low precision gain conditions, lexical retrieval will show
increased semantic neighbor substitutions — words adjacent in meaning
or sound rather than exact target matches — with substitution rate
tracking precision gain state rather than vocabulary size or general
cognitive ability.

mechanism_chain: 
MECH-MOD-021 → MECH-COG-001 → lexical search resolution narrowing
→ semantic neighbor substitution

strength: 
tentative

status: 
partially supported

evidence_links: 
- [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/Evidence/E-COG-TOT-2026-01]]
- E-COG-HRV-CONTROL-2014-01



**P.notes:**
This prediction treats lexical retrieval as a precision-dependent
search process. The generative model holds a target word representation
and searches lexical space for an exact match. The resolution of that
search is determined by current precision gain — the same bandwidth
variable that governs perceptual resolution width in MECH-MOD-021.

The core claim: this is not a memory failure. The word is accessible.
The system cannot sharpen the search signal enough to discriminate
the exact target from its semantic neighbors. The search returns the
neighborhood — words that are close in meaning, sound, or association
— because the resolution of the target representation is only fine
enough to land in the approximate region, not on the specific item.

High precision gain state: target representation is fine-grained →
search discriminates exact match from neighbors → correct word retrieved
with low latency.

Low precision gain state: target representation is coarse → search
resolves to a semantic neighborhood rather than a specific item →
neighbor substitution or tip-of-the-tongue state → experienced as
"I know what I mean but I can't find the word."

The tip-of-the-tongue state under this prediction is the low-resolution
search returning a neighborhood rather than a target. It is a resolution
failure, not a retrieval failure. The distinction is clinically and
mechanistically significant — it implies that interventions targeting
precision gain (metabolic, autonomic, breath-based) should produce
measurable improvement in lexical specificity independently of any
memory-specific intervention.

The test design requires measuring precision gain state via a validated
proxy (HRV, breath rate, post-exertional metabolic markers, or
subjective bandwidth rating) and running a lexical retrieval task
designed to elicit exact versus neighbor responses. The prediction
is that substitution rate tracks precision state, not vocabulary size
or education level. Within-subject design is available: the same
individual across high-bandwidth and low-bandwidth sessions should
show measurably different substitution rates on matched retrieval tasks.

Clinical relevance is significant: depression, burnout, post-exertional
malaise, and long COVID all produce word-finding difficulty described
clinically as cognitive fog. Under this prediction, the fog is
mechanistically a low-bandwidth perceptual and lexical resolution
state — not a distinct cognitive impairment. This predicts that
restoring metabolic and autonomic substrate for precision gain should
restore lexical specificity before other cognitive measures recover,
because word retrieval is a direct readout of search resolution width.

Also relevant to neurodivergent populations where state-dependent
variability in word-finding is commonly reported — the variability
tracks regulatory state rather than underlying language capacity. 
High-bandwidth states produce articulate, precise expression; low-
bandwidth states produce neighbor substitutions, circumlocutions,
and tip-of-the-tongue failures on words that are readily accessible
under better regulatory conditions.

Rated tentative because while the precision-dependent search framing
is consistent with predictive processing accounts of language, the
specific prediction that substitution rate tracks bandwidth state
independently of vocabulary and education has not been directly tested.
Adjacent support exists in tip-of-the-tongue literature and
state-dependent memory research but the precision gain framing as
the primary variable is novel.

Origin: first-person observation — under collapsed prediction windows
and low bandwidth, word retrieval returns adjacent words rather than
exact targets. The observation is replicable and tracks regulatory
state reliably within sessions.