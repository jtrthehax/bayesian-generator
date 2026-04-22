Here's a clean, agent-ready version of the document:

---

# BAOFL System — Next Steps Document
**Version:** 2026-04-20
**Status:** Active
**Owner:** Research/Projects/CLAUDE/Bayesian generator/Workfolder/

---

## Purpose

This document defines the prioritized next steps for scaling the BAOFL research engine without coherence degradation. It is written to be self-structuring — any AI agent loaded with Tier 1 context can pick up from here without prior conversation history. [^1]

---

## Current State Assessment

The system is currently strong on:
- **Depth** — individual mechanisms and predictions are well-developed (70+ MECH files)
- **Indexing** — domain indexes and Dataview properties are partially implemented
- **Single-domain prediction quality** — several P files meet the full specification standard

The system is currently weak on:
- **Cross-layer coherence infrastructure** — [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/_START HERE/layer-boundary-contracts]] is largely empty beyond CONTRACT 3 (MOD↔COG) [^2]
- **Falsification architecture** — [[falsification-map]] has 2 kill shots; a field-leading version requires a full predictive failure map
- **Substrate portability verification at current scale** — reset tests passed at April 15th complexity; untested at 70+ mechanisms [^3]

---

## Governing Invariant

> Prediction depth increases only when structural coherence increases.
> Structural coherence increases only when cross-layer contracts are explicit.
> Therefore: adding content without tightening architecture reduces predictive depth.

This invariant governs sequencing. Do not skip ahead to evidence ingestion or prediction generation until the coherence infrastructure is stable. [^4]

---

## Prioritized Next Steps

### Phase 1 — Establish Coherence Baseline (Do First)

**1.1 Run a full substrate reset test at current complexity**
- Load: [[Research/ontology]], [[Research/Rubik/Invariants]], [[Mechanism Library Index]], full prediction ledger, [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/Model/protocol-inhabit]]
- Do NOT load: evidence files, update logs, conversation history
- Compare regenerated outputs to vault canonical versions
- Log results in [[reset-results]]
- If gaps surface: log as open challenges, do not proceed to Phase 2 until resolved

**1.2 Complete [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/_START HERE/layer-boundary-contracts]] — all five boundaries**
- CONTRACT 1: MOD↔AUTO
- CONTRACT 2: MOD↔IMMUNE
- CONTRACT 3: MOD↔COG *(already populated — verify still current)*
- CONTRACT 4: MET↔AUTO
- CONTRACT 5: DEV↔MULTI
- Each contract must specify: valid inputs, valid outputs, what cannot cross, what must cross

---

### Phase 2 — Build the Falsification Map (Do Second)

**2.1 Expand [[falsification-map]] from 2 kill shots to a full predictive failure map**

Each entry in the map should specify one of:

- **Null result prediction** — a specific study design that will produce a null result, with an explicit mechanistic explanation of why (e.g., measuring prediction window width via IQ proxy instead of CO2 tolerance will fail because the mechanism chain requires autonomic signal quality, not general intelligence)
- **Misinterpretation prediction** — a finding that will be published as supporting a competing framework but is better explained by BAOFL; include the misattribution mechanism
- **Timing prediction** — which domain will produce the first strong replication and the mechanism that makes that domain more tractable

**Target:** minimum 10 entries across at least 3 domains before resuming large-scale evidence ingestion.

---

### Phase 3 — Prediction Quality Audit (Do Third)

**3.1 Audit all P files against the full specification standard**

Each P file must have:
- A falsification condition (not just a test design)
- A population specification
- A secondary prediction where applicable
- A mechanism chain with no free miracles [^4]

Files that don't meet this standard are prediction-shaped placeholders. Flag them with `status: needs-revision` and route through [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/Model/protocol-audit]].

**3.2 Backfill Dataview properties on all P files**
- Priority order: metabolic → autonomic → cognitive → immune → developmental → multi
- This unlocks the gap scanner and makes indexing self-maintaining

---

### Phase 4 — Expansion (Resume After Phase 1–3 Complete)

Only resume large-scale evidence ingestion and prediction generation after:
- Reset test passes at current complexity
- All five boundary contracts are populated
- Falsification map has ≥10 entries
- P file audit is complete

This is not a bottleneck — it is the error-correction layer that makes expansion safe. [^2]

---

## Agent Handoff Instructions

If this document is being loaded by an AI agent:

1. Load Tier 1 context first: [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/_START HERE/Session starter]]
2. Check [[session-log]] for current open items — they take priority over this document
3. Identify which Phase is active based on the Current State Assessment above
4. Do not skip phases — the sequencing is causal, not arbitrary
5. All outputs must comply with [[Research/Rubik/Invariants]] — emit U objects for any violations found, do not modify predictions directly
6. Log all session outputs per [[workflow-refinement]]

---

## Key Files Referenced

| File | Purpose |
| --- | |
| [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/_START HERE/layer-boundary-contracts]] | Primary coherence infrastructure — complete this first |
| [[falsification-map]] | Predictive failure map — expand in Phase 2 |
| [[reset-results]] | Substrate reset test log |
| [[substrate-reset-test]] | Reset test instructions |
| [[Research/Rubik/Invariants]] | Structural laws — governs all phases |
| [[workflow-refinement]] | Full closed-loop workflow |
| [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/Model/protocol-audit]] | Audit mode — use for P file quality audit |
| [[session-log]] | Current session state — always check first |

---

#### Sources
[^1]: [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/_START HERE/Session starter]]
[^2]: [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/_START HERE/layer-boundary-contracts]]
[^3]: [[reset-results]]
[^4]: [[Research/Rubik/Invariants]]