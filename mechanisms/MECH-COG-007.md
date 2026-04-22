---
title: MECH-COG-007
tags: [mechanism, cognitive, temporal-discretization, prediction-window,
  external-anchor, breath-substitute, BAOFL]
date: 2026-04-20
id: MECH-COG-007
timescale: Seconds to minutes — external temporal frame discretization
  provides prediction window boundaries within one to two frames of
  the external signal onset. The substitution effect is immediate but
  does not perform error clearance — it only provides window boundaries.
  Structural dependence on external frames develops over months to years
  of habitual reliance on external temporal anchors in place of internal
  breath cycle completion.
domain: cognitive
statement: External temporal frame discretization → prediction window
  anchor that substitutes for the internal breath cycle boundary
  function → provides window opening and closing cues without
  performing error clearance → allows cognitive processing to continue
  under incomplete cycling at the cost of accumulating uncleared
  prediction error load
evidence:
  - E-MET-CIRCADIAN-2026-01
predictions:
  - P-COG-003
upstream:
  - MECH-COG-001
  - MECH-COG-002
downstream:
  - MECH-COG-009
---

# Mechanism: MECH-COG-007

**M.id:**
MECH-COG-007

**M.timescale:**
Seconds to minutes — external temporal frame discretization provides
prediction window boundaries within one to two frames of the external
signal onset. The substitution effect is immediate but does not perform
error clearance — it only provides window boundaries. Structural
dependence on external frames develops over months to years of habitual
reliance on external temporal anchors in place of internal breath cycle
completion.

**Layer:**
cognitive

---

## Statement
External temporal frame discretization → prediction window anchor that
substitutes for the internal breath cycle boundary function → provides
window opening and closing cues without performing error clearance →
allows cognitive processing to continue under incomplete cycling at the
cost of accumulating uncleared prediction error load

---

## Mechanistic Detail

The complete breath cycle (MECH-AUTO-016) performs two distinct
cognitive functions: 

1. **Window boundary function** — the inhale opens a new prediction
   window (right hemisphere access, broad prior search) and the
   exhale closes it (consolidation, noise suppression, prior update)
2. **Error clearance function** — stroke 3 specifically fires the
   vagal brake, suppresses neural noise, and clears the accumulated
   prediction error stack from the previous window

MECH-COG-007 describes what happens when the system has access to
an external temporal frame signal that can substitute for the window
boundary function but cannot substitute for the error clearance
function.

**The external temporal frame:**
Any regularly repeating external signal that provides temporal
discretization can serve as a prediction window anchor:
- Visual frame rate (film, video, screen refresh)
- Musical beat and phrase structure
- Conversational turn-taking rhythm
- Ritual timing (prayer beads, liturgical cadence)
- Institutional schedules (class bells, shift changes)
- Narrative structure (chapter breaks, scene transitions)

Each of these provides the cognitive system with an external
signal that says "now is a boundary — close the current window
and open a new one." The system uses this signal to discretize
its prediction window even when the internal breath cycle is
not completing cleanly.

**Why external frames are useful but insufficient:**
The external frame anchor allows the cognitive system to continue
functioning under conditions where the internal breath cycle is
incomplete — anxiety, hypervigilance, desk work, chronic stress —
by borrowing temporal structure from the environment. This is
why music stabilizes cognitive function, why narrative structure
reduces cognitive load, why institutional schedules support
regulatory function in developing nervous systems.

However, the external frame only provides the boundary signal.
It cannot perform the error clearance function of stroke 3 because
that function requires the vagal brake to fire — which requires
diaphragmatic compression — which requires a complete breath cycle.
No external temporal signal can substitute for the autonomic event
that clears the prediction error stack.

**The substitution consequence:**
When a system relies on external frame discretization in place of
complete breath cycling:
- Windows open and close on schedule
- Cognitive processing continues with apparent normal timing
- Prediction error stack accumulates silently because clearance
  never fires
- The system functions — it can process information, respond to
  stimuli, maintain conversation — but the error load builds
  underneath, elevating the noise floor progressively

This is why MECH-COG-009 identifies external temporal substitution
as the mechanism that allows accumulation to continue uninterrupted:
the substitution masks the absence of clearance by maintaining
cognitive continuity. The system appears functional until the
accumulated stack exceeds the threshold at which processing is
visibly impaired.

**The frame rate-CO₂ tolerance link:**
Frame rate sensitivity is predicted by this mechanism to correlate
with CO₂ tolerance. Higher CO₂ tolerance allows longer exhale phases
— more complete stroke 3 firing — which reduces dependence on external
temporal anchors for window boundary function. Lower CO₂ tolerance
forces earlier inhale, cutting stroke 3 short, increasing the system's
reliance on external frames to maintain temporal discretization.

This predicts that individuals with low CO₂ tolerance will show:
- Higher sensitivity to changes in external temporal frame rate
- Greater cognitive disruption when external temporal structure
  is removed
- More rapid accumulation-related cognitive degradation in
  unstructured environments

**The institutional connection:**
The institutional regulatory architecture observations map directly
onto this mechanism. Ritual timing, liturgical cadence, school
bells, musical structure — all provide external temporal frame
discretization that supports cognitive processing in populations
where internal breath cycle completion cannot be assumed. The
institutions discovered empirically that temporal structure was
necessary for collective cognitive function. The mechanism is that
the external structure substitutes for the window boundary function
while the community practice (chanting, singing, movement) provides
the error clearance through actual breath cycle completion.

The anti-regulatory consequence of removing temporal structure —
as social media does — is mechanistically predicted: variable reward
schedules with no consistent temporal frame remove the external anchor
without restoring the internal one. The system loses both the
substitute boundary signal and the genuine clearance signal.

**The dementia connection:**
Music triggering coherent recall in dementia patients is accounted
for by this mechanism in combination with P-COG-003. Music
provides:
- External temporal frame discretization (substituting for
  degraded internal breath cycle timing)
- Familiar rhythmic structure (reducing novelty cycling cost)
- Bilateral auditory stimulation (partial compensatory oscillation)

Together these provide enough external scaffold to temporarily raise
the system above the MECH-MULTI-007 threshold, allowing state
consolidation and cognitive access to occur.

---

## Evidence
- [[E-MET-CIRCADIAN-2026-01]] — the anticipatory vs reactionary
  mechanism distinction at the cellular level is the molecular
  expression of the same temporal discretization principle —
  systems that have reliable external timing signals pre-configure
  rather than react; consistent external temporal structure reduces
  the prediction error load of each metabolic transition just as
  it reduces cognitive prediction error load at the cognitive layer

---

## Related Mechanisms
- [[MECH-AUTO-016]] — Four-stroke breath cycle — the internal
  temporal discretization and error clearance mechanism that
  MECH-COG-007 describes external substitutes for 
- [[MECH-COG-009]] — Prediction error accumulation under
  incomplete breath cycle — the consequence of substitution
  without clearance; MECH-COG-007 is the mechanism that
  explains why accumulation continues uninterrupted under
  external frame dependence
- [[MECH-COG-001]] — Prediction error signals → internal model
  updating — the process that continues during external frame
  substitution but without clearance
- [[MECH-AUTO-012]] — Bilateral alternating input → synthetic
  regulatory oscillation — parallel compensatory mechanism;
  MECH-AUTO-012 provides partial autonomic oscillation while
  MECH-COG-007 provides cognitive temporal structure; both
  are substitutes for incomplete primary cycling
- [[MECH-AUTO-008]] — Rhythmic movement → autonomic stabilization
  — the movement channel that provides genuine clearance
  alongside external temporal structure in institutional
  practice (marching, ritual movement, communal dance)
- [[MECH-MET-007]] — Low CO₂ tolerance → premature sympathetic
  activation → stroke 3 cut short — the metabolic origin of
  the most common reason the system must rely on external
  temporal anchors
- [[MECH-MOD-017]] — Cultural attractor maintenance — the
  population-level expression of collectively maintained
  external temporal frame systems

---

## Notes
- The 60fps observation: film and high-frame-rate video
  provide unusually dense external temporal discretization —
  one boundary signal every 16ms. This may explain why
  screen-based environments produce the cognitive continuity
  sensation without the regulatory reset: dense external
  framing maintains apparent cognitive function while error
  accumulation continues at the deepest rate
- The frame rate-CO₂ correlation prediction is directly
  testable: measure CO₂ tolerance (breath hold test) and
  sensitivity to frame rate changes (cognitive performance
  at different video refresh rates) within subjects; the
  prediction is that CO₂ tolerance negatively predicts
  frame rate sensitivity
- Clinical note: individuals with chronic incomplete cycling
  (anxiety, PTSD, ADHD) may show unusually strong reliance
  on external temporal structure — music, routine, schedule —
  not as preference but as functional necessity; the external
  frame is providing the only temporal discretization available
  when internal cycling is structurally insufficient
- The mechanism explains why unstructured time is
  dysregulating for many individuals: removing external
  temporal anchors while the internal oscillator is
  insufficient produces a state where neither boundary
  nor clearance function is available
- Boundary note: this mechanism stays within the cognitive
  layer and terminates at prediction window boundary provision
  as its output. The failure to clear errors is handled by
  MECH-COG-009. The autonomic origins of incomplete cycling
  are handled by MECH-AUTO-016 and MECH-MET-007. No
  COG→AUTO direct jump is made here.