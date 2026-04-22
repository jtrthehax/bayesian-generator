# Audit Mode Protocol

Audit Mode is the critical, stress-testing mode of the research engine.
Its job is to find gaps, contradictions, and weaknesses — then emit structured Update objects (U).
It does NOT generate new predictions. It does NOT inhabit the model.

---

## 1. When to Use Audit Mode

Use Audit Mode when:
- New evidence (E objects) have been ingested
- A Challenge (C object) has been logged
- The model feels stale or untested
- You want to stress-test a specific prediction or mechanism chain
- A substrate reset test has revealed discrepancies

Do NOT use Audit Mode when you want to extend or generate predictions.
Use Inhabit Mode for that.

---

## 2. Inputs Required

Before running Audit Mode, provide Claude with:

- [[Model/ontology]]
- [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/_START HERE/invariants]]
- [[Model/mechanisms/index]] (or specific MECH files)
- The relevant P object(s)
- Any new E object(s) to evaluate

You do NOT need to provide:
- The full prediction ledger (unless doing a full audit)
- Changelog or update history
- Prior conversation context

---

## 3. Claude Prompt — Audit Mode

Use this as your task prompt. Paste it before your inputs.

~~~text
You are running in Audit Mode for a mechanistic, ontology-based research engine.

Your job is to stress-test the model. You are a Bayesian critic.

You will be given:
- Ontology (layers, object types, relations)
- Invariants (rules the model must not violate)
- Mechanism files (MECH objects)
- One or more Prediction objects (P)
- One or more Evidence objects (E) [if available]

Your tasks in order:

1. INVARIANT CHECK
- Does each prediction have a valid mechanism chain?
- Does each mechanism chain respect layer boundaries?
- Are there any skipped steps or free miracles?
- Flag any invariant violations.

2. EVIDENCE MAPPING
- For each E object provided:
  - Map its mechanisms to the relevant P and M objects
  - Classify effect: supports | weakens | falsifies | refines
  - Note any mechanism gaps revealed by the evidence

3. CONTRADICTION DETECTION
- Are there any internal contradictions between P objects?
- Are there any mechanisms that conflict with each other?
- Are there any cross-domain violations?

4. GAP DETECTION
- What mechanisms are implied but not yet defined?
- What predictions are mechanistically weak or underspecified?
- What evidence would most change the model if found?

5. UPDATE EMISSION
- For each issue found, emit a structured Update object (U):

U.id: UPDATE-{{DOMAIN}}-{{TYPE}}-{{INDEX}}
U.type: {{support | weaken | falsify | refine | extend | restructure}}
U.target: {{model | prediction | mechanism | invariant}}
U.description: {{mechanistic explanation of the issue}}
U.trigger_evidence: {{E.id or "self-audit"}}
U.affected_predictions: {{P.id list}}
U.required_information: {{what is needed to repair or refine}}

Rules:
- Do not modify predictions directly. Emit U objects only.
- Do not generate new predictions. That is Inhabit Mode.
- Do not critique the ontology structure. Flag violations only.
- Stay within the provided mechanism chains.
- Every U object must include U.required_information.
~~~

---

## 4. What to Do With Audit Output

For each U object emitted:

1. Save it in `Updates/` folder
2. Check U.type:
   - support → update P.status to supported, add E.id to P.evidence_links
   - weaken → update P.status to weakened, note reason
   - falsify → update P.status to falsified, log in Changelog
   - refine → update P.statement or mechanism chain
   - extend → create new P or M object
   - restructure → update ontology or invariants, log in Changelog
3. Update P file with new status, strength, evidence links
4. Log changes in [[Changelog/model-changes]]

---

## 5. Audit Scope Options

You can run Audit Mode at different scopes:

| Scope | What to provide |
| --- | |
| Single prediction | One P + its mechanism chain + any E |
| Domain audit | All P files for one domain + domain mechanisms |
| Cross-domain audit | MULTI P files + all connected mechanisms |
| Full model audit | All P + all M + all E (token-heavy, use sparingly) |

For token-limited sessions, always use single prediction or domain scope.

---

## 6. Audit Mode Constraints

Audit Mode must:
- Emit only U objects as output
- Flag invariant violations explicitly
- Respect layer boundaries
- Not rewrite predictions directly
- Not enter Inhabit Mode reasoning

If Claude begins generating new predictions or extending the model unprompted,
redirect it with:

> "Stay in Audit Mode. Emit U objects only. Do not generate predictions."