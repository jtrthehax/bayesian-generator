---
title: MECH-MET-019
tags: [mechanism, metabolic, trap-state, burnout, recovery, BAOFL]
date: 2026-04-20
id: MECH-MET-019
timescale: Days to weeks — trap state engagement begins within days
  of sustained depletion below the recovery threshold. Exit from the
  trap state requires targeted pathway-level intervention over days
  to weeks. Simple rest without targeted intervention does not exit
  the trap on clinically relevant timescales.
domain: metabolic
statement: Metabolic depletion below recovery threshold → pathway
  dynamics shift → self-sustaining low-energy trap state → resistance
  to simple repletion → targeted pathway intervention required for exit
evidence:
  - E-MET-DEPLETION-BURNOUT-2019-01
predictions:
  - P-MET-007
upstream:
  - MECH-MET-008
  - MECH-MET-009
  - MECH-MET-001
downstream:
  - MECH-MET-002
---

# Mechanism: MECH-MET-019

**M.id:**
MECH-MET-019

**M.timescale:**
Days to weeks — trap state engagement begins within days of sustained
depletion below the recovery threshold. Exit from the trap state
requires targeted pathway-level intervention over days to weeks.
Simple rest without targeted intervention does not exit the trap
on clinically relevant timescales.

**Layer:**
metabolic

---

## Statement
Metabolic depletion below recovery threshold → pathway dynamics
shift → self-sustaining low-energy trap state → resistance to
simple repletion → targeted pathway intervention required for exit

---

## Mechanistic Detail

The standard depletion model described in MECH-MET-008 and MECH-MET-009
treats metabolic reserve as a continuous variable — deplete it and
restore it through rest and repletion. MECH-MET-019 formalizes the
anomaly: once depletion crosses a threshold, the system does not
return to its prior configuration through simple restoration of
inputs. The pathway dynamics have shifted.

**The trap entry condition:**
When metabolic reserve (MECH-MET-001) drops below the floor
required for mitochondrial efficiency maintenance (MECH-MET-012),
the ATP-generating pathways themselves begin to degrade. This is
not simply low fuel — it is damage to the engine that generates
fuel. The feedback loop that normally maintains mitochondrial
function requires ATP to operate; below the floor, the maintenance
loop cannot run, and mitochondrial efficiency continues declining
even if external energy input is restored.

**Why rest alone fails:**
Passive rest restores substrate availability but does not exit
the trap because:
- Mitochondrial repair and biogenesis require active signaling
  (AMPK, BDNF, PGC-1α) that is itself metabolically costly
- The trapped pathway runs at minimum viable output — enough
  to sustain basic function but not enough to fund the
  restoration process
- The system is metabolically solvent but not metabolically
  functional — it can maintain existence but cannot rebuild
  capacity on the inputs available

**The trap maintenance loop:**
Low mitochondrial efficiency → insufficient ATP for
maintenance signaling → mitochondrial repair suppressed →
efficiency remains low → ATP output remains at minimum →
maintenance signaling remains suppressed → loop sustains itself

**Exit conditions:**
The trap state can only be exited by interventions that act
at the pathway level rather than the substrate level:
- Movement-driven AMPK activation (MECH-MET-002) provides
  the signaling cascade that initiates mitochondrial
  biogenesis even when substrate availability is limited —
  the signal comes from mechanical demand, not caloric surplus
- Substrate switching (ketogenic or fasting-state metabolism)
  can bypass damaged glycolytic pathways and directly fund
  mitochondrial repair from alternative fuel sources
- Respiratory CO₂ retraining (MECH-AUTO-006) activates the
  vagal brake and parasympathetic cascade that initiates
  cellular repair processes — the repair signal comes from
  autonomic state, not energy substrate

**The clinical expression:**
The trap state is the mechanistic explanation for:
- Burnout that worsens with continued rest — substrate is
  available but the repair loop cannot initiate
- ME/CFS post-exertional malaise — any demand above the
  trap threshold re-triggers depletion before the trap
  has been exited
- The non-linear, non-proportional recovery timelines
  that clinicians observe — recovery is not simply rest
  duration but pathway restoration

**The slow variable — NAD⁺/NADH ratio as hysteresis carrier:**
The variable that creates bistability rather than graded depletion
is redox buffering capacity — specifically the NAD⁺/NADH ratio.
NAD⁺ is required for mitochondrial repair signaling (sirtuins,
PARP, and the TCA cycle maintenance pathway). Below the redox
threshold, repair machinery cannot operate even when glucose and
ATP substrate are present. This is why rest restores substrate
but not function — the repair signal requires NAD⁺ that the
depleted redox state cannot supply. The NAD⁺/NADH ratio changes
on a timescale of days to weeks, creating the hysteresis that
distinguishes the trap regime from ordinary depletion.

**The bistability condition — phase portrait:**
The system has two stable states separated by a saddle point
at the NAD⁺/NADH threshold:
- State A (above threshold): depletion → rest → recovery
  → return to baseline; the repair loop can operate
- State B (below threshold): depletion → efficiency degrades
  → repair loop fails → further depletion → rest prevents
  further decline but cannot restore; the system is stable
  in the trap but cannot climb back over the saddle point
  without targeted intervention on the slow variable

Exit from State B requires either NAD+ precursor support
(NMN, NR) to restore the redox substrate, or movement-driven
AMPK activation (MECH-MET-002) which bypasses the NAD+
requirement by providing a mechanical demand signal that
initiates mitochondrial biogenesis through a parallel pathway.

**The policy lock-in — learned effort suppression:**
Once the organism has experienced repeated effort → crash
cycles through the trap mechanism, a control policy update
occurs: effort is pre-emptively suppressed because the
system has learned that effort above a threshold reliably
triggers depletion below the recovery floor. This policy
is adaptive within the trap — it prevents catastrophic
repeated depletion — but maintains the low-output regime
even when marginal energy recovery occurs, creating a
behavioral expression of the trap that persists even if
the metabolic floor partially recovers.
The policy lock-in is distinct from the metabolic trap
itself — it can persist after partial metabolic recovery
and requires behavioral recalibration (graded activity
with confirmed non-crash outcomes) to update, not just
metabolic intervention.

---

## Evidence
- [[E-MET-DEPLETION-BURNOUT-2019-01]] — Phair et al. (2019)
  provides the theoretical framework for metabolic trap state
  dynamics — metabolic pathways lock into low-energy states
  that resist return to normal function without targeted
  intervention; Melamed et al. confirms the burnout metabolic
  cognitive link that marks trap state expression

---

## Related Mechanisms
- [[MECH-MET-008]] — Rapid attractor cycling → metabolic
  reserve depletion (primary upstream driver of trap entry)
- [[MECH-MET-009]] — Metabolic depletion → prediction error
  volatility (cognitive expression of trap state)
- [[MECH-MET-001]] — Reduced energy availability → decreased
  regulatory precision (the floor condition for trap entry)
- [[MECH-MET-012]] — Mitochondrial efficiency → regulatory
  energy floor (the mechanism that degrades inside the trap)
- [[MECH-MET-002]] — Physical activity → AMPK/BDNF signaling
  (the primary trap-exit mechanism — movement provides
  the signaling that rest cannot)
- [[MECH-AUTO-006]] — Slow controlled breathing →
  parasympathetic activation → cellular repair signaling
  (secondary trap-exit pathway via autonomic route)
- [[MECH-MET-018]] — Shared metabolic budget (simultaneous
  immune and cognitive load accelerates trap entry)

---

## Notes
- The trap state distinction is qualitative not quantitative —
  it describes a different regime of metabolic dynamics,
  not just a more severe depletion; this is why the
  clinical presentation shifts from proportional fatigue
  to disproportionate, non-recovering fatigue
- This mechanism formalizes the anomaly that the depletion
  model alone cannot explain: why some individuals do not
  recover with rest but do recover with targeted metabolic
  intervention
- The movement-as-exit prediction is the most clinically
  actionable implication — and the most counterintuitive;
  exhausted individuals are often advised against activity,
  but MECH-MET-002's AMPK signaling is the primary pathway
  the trap exit requires
- Pacing and graded exercise therapy in ME/CFS debate is
  partially explained by this mechanism: activity below
  the threshold that re-triggers depletion provides the
  AMPK signal needed for trap exit; activity above the
  threshold re-depletes before exit occurs; the therapeutic
  window is real and narrow
- The trap state hypothesis from Phair et al. is modelling-
  based — direct empirical confirmation in human depletion
  populations is the next evidence target; search:
  *mitochondrial dysfunction recovery AMPK activation
  burnout ME/CFS intervention*
- Flag for new prediction: individuals in trap state should
  show greater cognitive recovery from a short movement
  bout than from equivalent-duration passive rest —
  testable within-session design