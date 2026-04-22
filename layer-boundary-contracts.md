---
title: layer-boundary-contracts
tags: [meta, architecture, boundary, audit, invariants, BAOFL]
date: 2026-04-16
---

# Layer Boundary Contracts

This document defines the formal contracts governing every cross-layer
interface in the model. Each contract specifies what counts as a valid
input, what counts as a valid output, what cannot cross the boundary,
and what must cross the boundary.

These contracts are the primary tool for audit mode to detect mechanism
drift, layer confusion, circular definitions, and cross-layer leakage.

See Invariants section 1.2 — no cross-layer shortcuts permitted.
See metabolic-autonomic-interfaces for extended definitions of
BOUNDARY-MET-AUTO-001 and BOUNDARY-MET-AUTO-002.

---

## How to Use This Document

When auditing any mechanism chain that crosses a layer boundary:

1. Identify which boundary the chain crosses
2. Locate the contract for that boundary below
3. Check that the chain passes through the defined crossover point
4. Confirm no prohibited crossings are present
5. Confirm all required crossings are included

A chain that skips a crossover point or violates a prohibition
is an invariant 1.2 violation and must emit a U object.

---

## CONTRACT 1 — MET ↔ AUTO

**Boundary definition:**
The interface between metabolic variables (glucose, CO₂, ATP, insulin,
mitochondrial output) and autonomic variables (vagal tone, sympathetic
activation, HRV, heart rate, respiratory rate).

**Valid inputs from metabolic layer:**
- CO₂ concentration in blood and tissues
- Neuronal glucose availability at brainstem nuclei
- Metabolic reserve level (ATP availability)
- Insulin curve amplitude and rate of change

**Valid outputs to autonomic layer:**
- Vagal brake recruitment or suppression
- Sympathetic activation probability shift
- HRV floor elevation or depression
- Respiratory drive urgency

**Required crossover points:**
- CO₂ → autonomic: must pass through brainstem chemoreceptor
  threshold interpretation (BOUNDARY-MET-AUTO-001)
- Insulin/glucose → autonomic: must pass through neuronal glucose
  availability at dorsal vagal complex or nucleus tractus solitarius
  (BOUNDARY-MET-AUTO-002)
- Metabolic depletion → autonomic instability: must pass through
  regulatory energy floor threshold (MECH-MET-001 → MECH-AUTO-003)

**Prohibited crossings:**
- Direct claim that dietary glycemic index affects HRV without
  specifying the neuronal glucose or insulin intermediate
- Direct claim that food entropy affects vagal tone without routing
  through interoceptive noise → prediction error → modulation layer
- Direct claim that caloric restriction affects sympathetic tone
  without specifying the energy availability pathway

**Canonical mechanism files:**
- MECH-MET-006 — CO₂ tolerance → vagal brake (crosses via BOUNDARY-MET-AUTO-001)
- MECH-MET-007 — Low CO₂ tolerance → sympathetic activation (crosses via BOUNDARY-MET-AUTO-001)
- MECH-MET-004 — Insulin spike → neuronal glucose volatility (crosses via BOUNDARY-MET-AUTO-002)
- MECH-MET-008 — State cycling → reserve depletion → autonomic instability

---

## CONTRACT 2 — AUTO ↔ MOD

**Boundary definition:**
The interface between autonomic variables (vagal tone, sympathetic
activation, HRV, RSA, respiratory cycle phase) and modulation variables
(precision gain, hemispheric dominance, ECS tone, activation thresholds,
prediction window width).

**Valid inputs from autonomic layer:**
- Vagal brake strength on exhale
- RSA amplitude (heart rate variability across breath cycle)
- Vagal afferent burst magnitude
- Sympathetic/parasympathetic balance ratio
- Respiratory cycle phase (inhale vs exhale)

**Valid outputs to modulation layer:**
- ECS tone modulation (via vagal afferent → CB1 activation)
- Hemispheric dominance shift (via RSA-driven lateralization)
- Precision gain signal amplitude
- Activation threshold shift across downstream layers
- Prediction window width change

**Required crossover points:**
- Vagal brake → ECS: must pass through vagal afferent burst
  → CB1 receptor activation in PFC (MECH-MOD-012)
- Respiratory phase → hemispheric shift: must pass through
  RSA-driven autonomic oscillation → lateralization signal
  (MECH-MOD-010, MECH-MOD-011)
- Sympathetic bias → hemispheric dominance: must pass through
  sustained sympathetic state → left hemisphere coupling
  (MECH-MOD-006)

**Prohibited crossings:**
- Direct claim that HRV predicts cognitive flexibility without
  specifying the ECS or hemispheric mechanism intermediate
- Direct claim that breathing rate affects prediction window
  without routing through vagal tone → ECS or hemispheric pathway
- Direct claim that parasympathetic tone affects precision
  without specifying the vagal afferent → modulation signal step

**Canonical mechanism files:**
- MECH-MOD-012 — Vagal brake → ECS regulation (primary AUTO↔MOD crossover)
- MECH-MOD-006 — Sympathetic bias → left hemisphere dominance
- MECH-MOD-007 — Complete breath cycle → hemispheric alternation
- MECH-MOD-010 — Inhale stroke → right hemisphere opens
- MECH-MOD-011 — Exhale stroke → left hemisphere consolidates

---

## CONTRACT 3 — MOD ↔ COG

**Boundary definition:**
The interface between modulation variables (precision gain, activation
thresholds, ECS tone, hemispheric dominance) and cognitive variables
(prediction error magnitude, internal model updating, attentional
allocation, working memory load).

**Valid inputs from modulation layer:**
- Precision gain signal level
- Activation threshold setting across cognitive circuits
- ECS tone at PFC (noise suppression capacity)
- Hemispheric accessibility state (broad vs narrow processing mode)

**Valid outputs to cognitive layer:**
- Prediction error weighting (how heavily errors update the model)
- Attentional bandwidth available
- Working memory maintenance capacity
- Future simulation field width (prediction window expressed cognitively)

**Required crossover points:**
- Precision gain → prediction error weighting: must pass through
  precision as gain control on error signals (MECH-MOD-001)
- ECS tone → cognitive noise suppression: must pass through
  CB1 activation → GABAergic inhibition of noise circuits
  (MECH-MOD-013)
- Threshold shift → cognitive reactivity: must pass through
  global threshold change → probability of cognitive activation
  (MECH-MOD-002 → MECH-MOD-003)

**Prohibited crossings:**
- Direct claim that vagal tone affects prediction error without
  routing through the precision gain intermediate
- Direct claim that hemispheric dominance affects memory without
  specifying the attentional bandwidth pathway
- Direct claim that ECS affects cognition without specifying
  the CB1 noise suppression step

**Canonical mechanism files:**
- MECH-MOD-001 — Precision modulation → downstream sensitivity (primary MOD↔COG crossover)
- MECH-MOD-013 — ECS activation → cognitive noise suppression
- MECH-COG-001 — Prediction error signals → internal model updating
- MECH-COG-003 — Over-precise errors → precision amplification feedback

---

## CONTRACT 4 — COG ↔ INTERO

**Boundary definition:**
The interface between cognitive variables (prediction errors, internal
model state, attentional allocation) and interoceptive variables
(body-state signals, visceral afferents, proprioceptive input,
metabolic state representation).

**Valid inputs from interoceptive domain:**
- Body-state prior accuracy (how well the generative model
  predicts current body state)
- Interoceptive signal quality (signal-to-noise ratio of
  visceral and proprioceptive inputs)
- Metabolic state representation accuracy

**Valid outputs to cognitive layer:**
- Baseline prediction error level (set by body-state prior accuracy)
- Noise floor elevation or depression
- Cognitive precision calibration state

**Required crossover points:**
- Interoceptive accuracy → cognitive precision: must pass through
  body-state prior quality → prediction error noise floor
  (MECH-MULTI-004)
- Interoceptive noise → cognitive volatility: must pass through
  uncertain body-state priors → elevated baseline prediction error
  (MECH-MULTI-005)
- Proprioceptive input → interoceptive calibration: must pass
  through proprioceptive signal → prior update pathway
  (MECH-MET-003)

**Prohibited crossings:**
- Direct claim that gut health affects cognition without routing
  through interoceptive signal quality → prior accuracy → noise floor
- Direct claim that body awareness affects working memory without
  specifying the prediction error noise floor pathway
- Direct claim that movement affects cognition without routing
  through proprioceptive → interoceptive calibration intermediate

**Canonical mechanism files:**
- MECH-MULTI-004 — Interoceptive accuracy → cognitive precision calibration (primary COG↔INTERO crossover)
- MECH-MULTI-005 — Interoceptive noise → prediction error volatility
- MECH-MET-003 — Proprioceptive input → interoceptive calibration signal

---

## CONTRACT 5 — INTERO ↔ DEV

**Boundary definition:**
The interface between interoceptive variables (body-state prior accuracy,
noise floor level, calibration state) and developmental variables
(calibration setpoints, plasticity windows, prior establishment,
developmental baseline).

**Valid inputs from developmental layer:**
- Calibration setpoint established during developmental window
- Prior established through repeated early experience
- Plasticity window state (open vs closed for recalibration)

**Valid outputs to interoceptive domain:**
- Baseline interoceptive noise floor level (set by developmental prior)
- Default body-state prior accuracy (set by early calibration)
- Recalibration rate under adult corrective input

**Required crossover points:**
- Early experience → adult interoceptive baseline: must pass through
  developmental calibration window → prior setpoint establishment
  (MECH-DEV-005, MECH-DEV-006, MECH-DEV-009, MECH-DEV-010)
- Adult corrective input → prior recalibration: must pass through
  repeated corrective experience → gradual setpoint shift
  (MECH-DEV-007, MECH-DEV-008)
- Interoceptive training → developmental prior update: must pass
  through sustained practice → prior recalibration pathway
  (MECH-DEV-008)

**Prohibited crossings:**
- Direct claim that childhood experience affects adult cognition
  without routing through the interoceptive calibration setpoint
  intermediate
- Direct claim that early nutrition affects adult regulation
  without passing through metabolic volatility baseline
  calibration (MECH-DEV-009)
- Direct claim that adult practice reverses developmental priors
  without specifying the gradual recalibration pathway and
  noting the persistence of the original prior under stress

**Canonical mechanism files:**
- MECH-DEV-005 — Early respiratory pattern → autonomic baseline calibration
- MECH-DEV-006 — Early movement → interoceptive calibration
- MECH-DEV-007 — Repeated corrective experience → gradual recalibration
- MECH-DEV-008 — Sustained interoceptive training → prior recalibration
- MECH-DEV-009 — Early feeding regularity → metabolic volatility baseline
- MECH-DEV-010 — Early locomotion → proprioceptive-metabolic calibration

---

## CONTRACT 6 — AUTO → MET

**Boundary definition:**
The interface where autonomic variables (rhythmic movement signals,
autonomic stabilization output) enter the metabolic layer and produce
changes in metabolic signaling capacity and energy availability.

**Valid inputs from autonomic layer:**
- Rhythmic movement-driven autonomic stabilization signal
- Parasympathetic activation output from sustained rhythmic activity
- Cardiovascular output changes from movement-driven autonomic state

**Valid outputs to metabolic layer:**
- AMPK activation (movement → metabolic signaling cascade)
- BDNF upregulation → mitochondrial biogenesis signaling
- Increased metabolic capacity and energy availability
- Metabolic reserve replenishment rate

**Required crossover point:**
- Autonomic movement signal → metabolic signaling cascade:
  must pass through MECH-MET-002 (physical activity → AMPK/BDNF
  metabolic signaling → increased metabolic capacity)
- No autonomic mechanism may directly modify metabolic reserve
  or energy availability without passing through MECH-MET-002
  as the defined crossover point

**Prohibited crossings:**
- Direct claim that rhythmic movement improves cognitive precision
  without routing through the metabolic signaling intermediate
- Direct claim that autonomic stabilization increases metabolic
  reserve without specifying the AMPK/BDNF cascade step
- Direct claim that exercise affects brain function without routing
  through either the metabolic (MECH-MET-002) or autonomic
  (MECH-AUTO-008) defined pathways

**Canonical mechanism files:**
- [[MECH-AUTO-008]] — Rhythmic movement → autonomic stabilization (autonomic side of crossing)
- [[MECH-MET-002]] — Physical activity → AMPK/BDNF → metabolic signaling and energy availability (crossover point)

**Relationship to CONTRACT 1:**
CONTRACT 1 defines MET→AUTO (metabolic variables entering autonomic layer).
CONTRACT 6 defines the reverse direction — AUTO→MET (autonomic movement signals entering metabolic layer).
Together they close the bidirectional MET↔AUTO interface.

---

## CONTRACT 7 — MET → MOD Prohibition

**Boundary definition:**
A direct crossing from the metabolic layer to the modulation layer
is not a valid mechanism chain step. All metabolic influence on
modulation variables must route through at least one intermediate layer.

**Why this contract exists:**
Multiple predictions were filed with chains of the form
MECH-MET-X → MECH-MOD-001, skipping the autonomic or interoceptive
intermediate. The contracts define MET↔AUTO (CONTRACT 1) and
AUTO↔MOD (CONTRACT 2) as separate interfaces. A direct MET→MOD
jump bypasses both and violates invariant 1.2.

**Valid crossover routes from MET to MOD:**

Route A — MET → AUTO → MOD:
- Metabolic variable enters autonomic layer via CONTRACT 1 crossover
- Autonomic variable enters modulation layer via CONTRACT 2 crossover
- Example: MECH-MET-001 → MECH-AUTO-004 → MECH-MOD-001

Route B — MET → INTERO → COG:
- Metabolic variable produces interoceptive noise or stability
- Interoceptive variable enters cognitive layer via CONTRACT 4 crossover
- Cognitive precision is the modulation-equivalent output
- Example: MECH-MET-017 → MECH-MULTI-005 → MECH-MULTI-004

**Prohibited crossing:**
- Any chain of the form MECH-MET-X → MECH-MOD-Y without an
  autonomic or interoceptive intermediate step
- Direct claim that dietary patterns, energy availability, or
  metabolic timing affects precision gain or prediction window
  without routing through AUTO or INTERO intermediate

**Predictions corrected under this contract:**
- P-MET-001 — corrected via Route A (U-MET-REFINE-001)
- P-MET-003 — corrected via Route A (U-MET-REFINE-003)
- P-MET-010 — corrected via Route B (U-MET-REFINE-005)

**Audit check:**
Any mechanism chain that arrives at a MOD layer mechanism
from a MET layer mechanism must identify which route it used
and confirm the intermediate crossover mechanism is present.
---

## Contract 8 — IMMUNE ↔ AUTO Boundary

**Boundary ID:** BOUNDARY-IMMUNE-AUTO-001
**Interface:** Immune layer → Autonomic layer
**Direction:** Bidirectional — immune activation dysregulates autonomic
output; autonomic state modulates immune activation thresholds

---

### Direction A — IMMUNE → AUTO

**Metabolic side (immune layer):**
Inflammatory cytokine production is an immune layer event. Cytokine
concentration in circulation reflects immune activation state —
it is a measurement of immune output, not an autonomic variable.

**Crossover point:**
Brainstem nucleus action on vagal output. Circulating pro-inflammatory
cytokines (IL-1β, IL-6, TNF-α) act directly on brainstem nuclei —
particularly the nucleus tractus solitarius and dorsal motor nucleus
of the vagus — reducing vagal efferent output. This is the point at
which an immune variable becomes an autonomic constraint. The cytokine
is the immune signal; the reduction in vagal efferent firing rate is
the autonomic consequence.

**Autonomic side:**
Once vagal output is suppressed by cytokine action at brainstem nuclei,
downstream effects — reduced HRV, weakened parasympathetic brake,
sympathetic disinhibition — are autonomic expressions of the immune
input. They are not immune events.

**Mechanism files that cross this boundary:**
- MECH-IMMUNE-005 — elevated inflammatory signaling → autonomic
  dysregulation
- MECH-IMMUNE-006 — chronic inflammation → sustained autonomic
  dysregulation

**Audit check:**
Any chain moving from immune activation to autonomic state must pass
through cytokine action at brainstem nuclei as the crossover point.
Direct jumps from cytokine levels to HRV or sympathetic tone without
specifying brainstem nucleus action violate invariant 1.2.

---

### Direction B — AUTO → IMMUNE

**Autonomic side:**
Vagal tone is an autonomic variable. HRV, vagal brake strength, and
parasympathetic output are measurements of autonomic state — they are
not immune variables.

**Crossover point:**
Vagal efferent signaling → splenic nerve → immune cell activation
threshold. The vagus nerve projects to the spleen via the celiac
ganglion. Vagal efferent signals modulate splenic macrophage activation
thresholds via the cholinergic anti-inflammatory pathway (CAP).
This is the point at which an autonomic variable becomes an immune
constraint — the vagal signal is the autonomic output; the shift in
macrophage activation threshold is the immune consequence.

**Immune side:**
Once macrophage activation threshold has shifted due to vagal efferent
signaling, downstream effects — altered cytokine production, modified
innate activation probability — are immune layer events, not autonomic
ones.

**Mechanism files that cross this boundary:**
- MECH-MULTI-001 — autonomic state → modulation of immune activation
  thresholds

**Audit check:**
Any chain moving from autonomic state to immune threshold must pass
through vagal efferent → splenic nerve → macrophage threshold as the
crossover point. Direct jumps from HRV or parasympathetic tone to
cytokine levels without this intermediate violate invariant 1.2.
---

## Contract 9 — IMMUNE ↔ MET Boundary

**Boundary ID:** BOUNDARY-IMMUNE-MET-001
**Interface:** Immune layer ↔ Metabolic layer
**Direction:** Bidirectional — immune activation depletes metabolic
reserve; metabolic state modulates immune activation thresholds

---

### Direction A — IMMUNE → MET

**Immune side:**
Immune activation is an immune layer event. Cytokine production,
mast cell degranulation, and acute phase response initiation are
immune outputs — they describe the activation state of the immune
system, not metabolic variables.

**Crossover point:**
ATP competition at the shared regulatory budget. Immune activation
is energetically expensive — cytokine synthesis, immune cell
proliferation, and acute phase protein production draw directly
from the same ATP pool that supports autonomic and cognitive
regulation. The crossover point is the ATP budget interface:
when immune activation draws down shared ATP availability below
the threshold required for other regulatory functions, immune
activity has become a metabolic constraint. The immune activation
is the cause; the reduction in available metabolic reserve is the
metabolic consequence.

**Metabolic side:**
Once ATP availability has been reduced by immune demand, downstream
effects — reduced regulatory precision, impaired autonomic nuclei
function, elevated interoceptive noise — are metabolic and
downstream regulatory expressions of the immune input. They are
not immune events.

**Mechanism files that cross this boundary:**
- MECH-IMMUNE-007 — immune activation → metabolic load →
  shared budget depletion
- MECH-MET-018 — shared regulatory budget → competitive
  depletion under simultaneous demands

**Audit check:**
Any chain moving from immune activation to metabolic state must
pass through ATP competition at the shared regulatory budget as
the crossover point. Direct jumps from cytokine levels or immune
activation to energy availability or regulatory precision without
specifying the ATP budget intermediate violate invariant 1.2.

---

### Direction B — MET → IMMUNE

**Metabolic side:**
Metabolic reserve level is a metabolic variable. ATP availability,
glucose supply, and mitochondrial output are measurements of
metabolic state — they are not immune variables.

**Crossover point:**
Metabolic floor threshold → immune activation threshold shift.
When metabolic reserve falls below the floor required to maintain
regulatory precision (MECH-MET-001), the precision loss cascades
through the autonomic layer (MECH-AUTO-004) into reduced vagal
output. Reduced vagal output weakens the cholinergic
anti-inflammatory pathway, shifting immune activation thresholds
downward. The metabolic variable is energy availability; the
immune consequence is a lowered threshold for innate immune
activation.

**Immune side:**
Once immune activation thresholds have shifted due to metabolic
floor depression, downstream effects — elevated cytokine
production, increased mast cell reactivity, disinhibited innate
signaling — are immune layer events. They are not metabolic ones.

**Mechanism files that cross this boundary:**
- MECH-MET-001 — reduced energy availability → decreased
  regulatory precision (metabolic side of crossing)
- MECH-AUTO-004 → MECH-MULTI-001 — autonomic bridge to immune
  threshold (defined in CONTRACT 8, Direction B)

**Note on routing:**
Direction B does not cross directly from MET to IMMUNE — it
routes through the autonomic layer per CONTRACT 1 and CONTRACT 8.
A direct MET → IMMUNE chain is prohibited. BOUNDARY-IMMUNE-MET-001
Direction B describes the metabolic origin of the sequence, but
the formal crossing into immune territory occurs at the
BOUNDARY-IMMUNE-AUTO-001 Direction B crossover point.

**Audit check:**
Any chain claiming that metabolic deficit affects immune activation
thresholds must route through the autonomic intermediate per
CONTRACT 1 and CONTRACT 8. A direct MET → IMMUNE jump without
this routing violates invariant 1.2.
---

## Contract 10 — AUTO ↔ DEV Boundary

**Boundary ID:** BOUNDARY-AUTO-DEV-001
**Interface:** Autonomic layer ↔ Developmental layer
**Direction:** Bidirectional — early autonomic experience calibrates
developmental setpoints; developmental setpoints constrain adult
autonomic baseline

---

### Direction A — AUTO → DEV

**Autonomic side:**
Respiratory pattern and rhythmic movement signals are autonomic
variables. Breathing rate, vagal tone, and proprioceptive input
from rhythmic movement are measurements of autonomic state —
they are not developmental variables.

**Crossover point:**
Repeated autonomic experience during the developmental plasticity
window → calibration of brainstem autonomic nuclei default setpoint.
The crossover is not a single event but a cumulative process: repeated
activation of specific autonomic patterns during the critical window
(prenatal to age 5 for respiratory calibration; birth to age 7 for
movement calibration) causes the brainstem nuclei to encode that
pattern as the expected default state. The autonomic variable is the
repeated signal; the developmental consequence is the encoded prior.
This crossover point is defined by MECH-DEV-005 (respiratory) and
MECH-DEV-006 (movement).

**Developmental side:**
Once the brainstem nuclei have encoded a default setpoint through
repeated early experience, that setpoint is a developmental variable
— it is a calibration state, not a live autonomic measurement. It
persists independently of current autonomic state and functions as a
prior that shapes autonomic responses to subsequent inputs. Changes
to this setpoint require the recalibration pathway defined in
MECH-DEV-007, not acute autonomic intervention.

**Mechanism files that cross this boundary:**
- MECH-DEV-005 — Early respiratory pattern → autonomic baseline
  calibration (primary crossover for respiratory channel)
- MECH-DEV-006 — Early movement experience → interoceptive and
  proprioceptive calibration (primary crossover for movement channel)
- MECH-DEV-009 — Early feeding regularity → metabolic volatility
  baseline (metabolic channel — crosses at same developmental window)
- MECH-DEV-010 — Early locomotion → proprioceptive-metabolic
  calibration (movement-metabolic channel)

**Audit check:**
Any chain claiming that early respiratory or movement experience
affects adult autonomic baseline must pass through the developmental
plasticity window → setpoint encoding crossover. Direct claims that
childhood breathing patterns affect adult HRV without specifying the
developmental prior-setting mechanism violate invariant 1.2.

---

### Direction B — DEV → AUTO

**Developmental side:**
The calibration setpoint established during the developmental window
is a developmental variable. It is not an autonomic measurement —
it is a structural prior that was encoded by early experience and
persists into adulthood.

**Crossover point:**
Developmental setpoint → adult autonomic resting state expression.
The encoded developmental prior manifests as the adult autonomic
resting baseline — the default vagal tone, sympathetic resting
level, and HRV range that the system returns to in the absence of
acute load. This is the point at which a developmental variable
becomes a live autonomic constraint. The setpoint is the
developmental output; the resting baseline HRV and vagal tone are
the autonomic expressions of it.

**Recalibration note:**
The developmental prior is stable but not fixed. Adult corrective
input — consistent slow breathing practice and rhythmic movement
— provides a sustained counter-signal via MECH-DEV-007. The
recalibration pathway is slow (months to years), non-linear, and
incomplete: the original developmental prior persists as a
vulnerability under high stress conditions even after partial
recalibration. This means the boundary is not one-directional in
adulthood — the developmental prior continuously constrains the
autonomic baseline while adult autonomic practice gradually
modifies the prior.

**Mechanism files that cross this boundary:**
- MECH-DEV-007 — Repeated corrective experience → gradual
  recalibration of autonomic baseline setpoint (adult correction
  pathway crossing DEV → AUTO in the recalibration direction)
- MECH-AUTO-008 — Rhythmic movement → autonomic stabilization
  (adult autonomic input that feeds back into DEV via MECH-DEV-007)
- MECH-AUTO-006 — Slow controlled breathing → parasympathetic
  activation (adult autonomic input that feeds back into DEV
  via MECH-DEV-007)

**Audit check:**
Any chain claiming that a developmental setpoint affects adult
autonomic function must specify that the setpoint manifests as
the resting baseline, not as an acute autonomic response. Any
chain claiming adult practice reverses developmental priors must
route through MECH-DEV-007 and must note that the original prior
persists under stress. Direct claims that breathwork erases
developmental setpoints violate invariant 1.2.

---

### Boundary Asymmetry Note

Direction A (AUTO → DEV) is only operative during developmental
plasticity windows. Outside those windows the crossover point
is effectively closed to new calibration — the setpoint is
encoded and stable. Direction B (DEV → AUTO) operates continuously
across the lifespan — the developmental prior shapes adult
autonomic baseline at all times. This asymmetry is clinically
significant: adult interventions cannot reopen the plasticity
window but can gradually modify the setpoint through the
recalibration pathway.

---

## Boundary Contract Summary Table

| Contract | Input Layer | Output Layer | Primary Crossover Point | Key Risk |
| --- | | | | |
| MET ↔ AUTO | Metabolic | Autonomic | Chemoreceptor threshold / autonomic nuclei glucose sensitivity | Dietary → HRV shortcuts |
| AUTO ↔ MOD | Autonomic | Modulation | Vagal afferent burst → CB1 / RSA → hemispheric lateralization | HRV → cognition shortcuts |
| MOD ↔ COG | Modulation | Cognitive | Precision gain control → prediction error weighting | ECS → memory shortcuts |
| COG ↔ INTERO | Cognitive | Interoceptive | Body-state prior quality → prediction error noise floor | Gut → cognition shortcuts |
| INTERO ↔ DEV | Interoceptive | Developmental | Developmental window → prior setpoint establishment | Experience → adult state shortcuts |

---

## Gap Registry — Additional Boundaries Needed

The following boundary contracts are implied by existing mechanism files
but have not yet been formally defined:

| Boundary | Implied By | Status |
| --- | | --- |
| IMMUNE ↔ AUTO | MECH-IMMUNE-005, MECH-IMMUNE-007 | Not yet defined — cytokine action on brainstem nuclei is the crossover point |
| IMMUNE ↔ MET | MECH-IMMUNE-007, MECH-MET-018 | Not yet defined — ATP competition is the crossover point |
| AUTO ↔ DEV | MECH-DEV-005, MECH-DEV-007 | Not yet defined — developmental plasticity window is the crossover point |
| AUTO → MET | Autonomic | Metabolic | MECH-AUTO-008 → MECH-MET-002 AMPK/BDNF cascade | Movement → cognition shortcuts |
| MET → MOD (prohibition) | Metabolic | Modulation | No direct crossing — must route via AUTO or INTERO | Dietary → precision shortcuts |
These should be added to this document as the model expands into
immune-autonomic and immune-metabolic mechanism territory.

---

## Relationship to Invariants

These contracts operationalize invariant 1.2 — no cross-layer shortcuts.

Where invariant 1.2 states the rule, the contracts define the implementation:
- Invariant 1.2 says: interactions must occur through explicit chains
- Contracts say: here is exactly what counts as explicit for each boundary

Audit mode should check both the invariant and the relevant contract
when evaluating any cross-layer mechanism chain.