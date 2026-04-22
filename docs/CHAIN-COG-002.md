# CHAIN-COG-002: Lexical Resolution Walkthrough

**Thread:** Precision → Lexical Search → Tip-of-the-Tongue
**Files:** MECH-COG-007 → P-COG-002 → E-COG-TOT-2026-01
**Purpose:** End-to-end trace of one mechanism chain through
the full object pipeline

---

## What This Walkthrough Shows

This document traces a single causal claim through all four
object types in the research engine — Mechanism, Prediction,
Evidence, and Update. The goal is not to prove the claim.
The goal is to show how the engine handles a claim: how it
is generated, what makes it falsifiable, how evidence is
normalized against it, and where the gap is.

The claim: **word-finding failures are a resolution failure,
not a retrieval failure.**

---

## Step 1 — The Mechanism (MECH)

Every prediction in this engine is grounded in a mechanism
chain. A mechanism is an atomic causal statement: cause →
effect. No hand-waving. No free steps.

The relevant chain for lexical retrieval is:
MECH-MOD-021 → MECH-COG-001 → lexical search resolution
narrowing → semantic neighbor substitution

**MECH-MOD-021** describes precision gain as a resolution
setting applied to incoming signals. When precision budget
is high, the system resolves fine-grained signal dimensions.
When it is low, resolution coarsens — the system can only
distinguish broad categories, not exact targets.

**MECH-COG-001** applies this to the cognitive layer:
lexical search is a resolution-dependent process. The
generative model holds a target word and searches lexical
space for an exact match. The resolution of that search
is set by current precision gain — the same bandwidth
variable that governs perceptual resolution in MECH-MOD-021.

The mechanism predicts a specific failure mode: under low
precision gain, the search resolves to a semantic
neighborhood rather than a specific item. The system knows
the approximate region — it cannot discriminate the exact
target from its neighbors.

---

## Step 2 — The Prediction (P-COG-002)

A mechanism becomes a prediction when it generates a
falsifiable claim with a specified test design.

**Statement:**
> Under low precision gain conditions, lexical retrieval
> will show increased semantic neighbor substitutions —
> words adjacent in meaning or sound rather than exact
> target matches — with substitution rate tracking
> precision gain state rather than vocabulary size or
> general cognitive ability.

**Why this is falsifiable:**
The prediction makes a specific discriminating claim. It is
not "stress causes word-finding problems" — that is already
known. It is that substitution rate tracks *precision gain
state*, not vocabulary size or education level. The same
person, same words, different regulatory state, different
substitution rate. If substitution rate tracks vocabulary
instead, the prediction is wrong.

**Test design:**
Within-subject. Same individual across high-bandwidth and
low-bandwidth sessions. Precision gain state measured via
HRV or breath rate proxy. Lexical retrieval task designed
to elicit exact versus neighbor responses. The prediction
is that substitution rate shifts with regulatory state,
not with vocabulary.

**Current status:** partially supported

---

## Step 3 — The Evidence (E-COG-TOT-2026-01)

Evidence objects normalize external research against the
engine's predictions. They do not modify predictions
directly — that is the Update object's job. They map what
existing research confirms, what it leaves open, and where
the direct test still needs to be run.

Three papers were ingested as a cluster:

- **Schwartz & Smith (2008)** — working memory load
  increases TOT frequency and reduces retrieval precision.
  This is the anchor finding: load does not erase words,
  it reduces the resolution available for lexical search.
  TOT frequency tracks load, not vocabulary.

- **Biomedicines (2026)** — TOT frequency is sensitive to
  cognitive and metabolic state, not just memory strength
  or vocabulary size. State-dependency confirmed at the
  review level across multiple primary studies.

- **Scientific Reports (2025)** — TOT frequency varies
  with internal cognitive state independently of memory
  strength. This directly separates the resolution failure
  account from the storage failure account: if TOT were
  storage failure, it would track memory strength. It does
  not. It tracks state.

**What this cluster confirms:**
The behavioral signature P-COG-002 predicts — TOT frequency
tracking cognitive and metabolic state rather than storage
or vocabulary — is confirmed across three independent
sources.

**What this cluster leaves open:**
None of the three studies directly manipulate precision
gain via breath mechanics or HRV proxy. Working memory
load is a proxy for precision budget reduction, not a direct measure. The within-session, breath-driven
replicability claim — the most novel element of P-COG-002
— is untested. That is the gap the model contributes: a
study measuring HRV and TOT frequency within-session
across breath-induced bandwidth states would close it.

**Evidence strength:** moderate

---
## Step 4 — The Update Object (U-COG-REFINE-001)

An Update object is the only path by which evidence or audit
findings modify the model. It is typed — support, weaken,
falsify, refine, extend, or restructure — and it must specify
what changed and why.

The Update object in this demo is not an evidence-driven update.
It is a self-audit structural correction on an adjacent
prediction, P-COG-003.

During a self-audit pass, the engine detected that P-COG-003's
mechanism chain contained a direct AUTO→COG jump — skipping the
modulation layer entirely. CONTRACT 2 (AUTO↔MOD) and CONTRACT 3
(MOD↔COG) both require a modulation intermediate between autonomic
output and cognitive layer input. The engine emitted U-COG-REFINE-001
to flag the violation and insert MECH-MOD-001 as the required
crossover point.

This is a different kind of update than an evidence-driven one —
the trigger is `self-audit`, not an E object. The prediction was
not wrong. The chain was routed incorrectly. The update corrects
the routing without changing the mechanistic claim.

**Why this is included here:**
The engine is designed to catch its own structural violations.
A research system that only updates when new evidence arrives
is reactive. A system that audits its own chains against formal
contracts and corrects violations without external input is
self-maintaining.

The two update types together demonstrate the full modification
pathway:
- Evidence arrives → E object ingested → U object emitted
  (support or refine) → P status updated
- Self-audit runs → chain violation detected → U object emitted
  (refine) → chain corrected → invariant restored

In both cases, the prediction is not rewritten directly.
The Update object is the record of what changed, why, and
what the correction required. The audit trail is preserved.

**What a P-COG-002 evidence update would look like:**
The correct update for E-COG-TOT-2026-01 acting on P-COG-002
would be a `refine` typed U object — upgrading status from
`untested` to `partially supported`, confirming the resolution
failure framing across three independent study lines, and
flagging the HRV/breath operationalization as the remaining
open gap. That update has not yet been formally filed, which
is itself information: the gap between adjacent evidence and
a filed update is visible in the engine's state, not hidden.

---

## What the Pipeline Demonstrates

| Step | Object | What it enforces |
| --- | --- | --- |
| Mechanism | MECH | No free steps — every causal link explicit |
| Prediction | P | Falsifiability — specific discriminating claim |
| Evidence | E | Normalization — what existing research covers |
| Update | U | Modification pathway — evidence does not modify directly |

The engine does not just store claims. It tracks the
epistemic status of each claim, the gap between adjacent
support and direct test, and the specific study design
that would move the prediction from partially supported
to confirmed or falsified.

That gap-tracking is the point. A research engine that
cannot locate its own open questions is not a research
engine — it is a filing system.

---

## Files Referenced

- `mechanisms/MECH-COG-007.md`
- `predictions/P-COG-002.md`
- `predictions/P-COG-003.md`
- `evidence/E-COG-TOT-2026-01.md`
- `updates/U-COG-REFINE-001.md`