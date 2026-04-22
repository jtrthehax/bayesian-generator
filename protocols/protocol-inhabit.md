# Inhabit Mode Protocol

Inhabit Mode is the generative, model-internal reasoning mode.
Its job is to think FROM INSIDE the model — extending mechanism chains,
generating predictions, and exploring implications.
It does NOT critique. It does NOT audit. It does NOT push back.

---

## 1. When to Use Inhabit Mode

Use Inhabit Mode when:
- You want to generate new predictions from existing mechanisms
- You want to extend a mechanism chain
- You want to explore cross-domain implications
- You have just applied updates and want to see what the model now implies
- You are running a substrate reset test

Do NOT use Inhabit Mode when you want to stress-test or critique.
Use Audit Mode for that.

---

## 2. Inputs Required

Before running Inhabit Mode, provide Claude with:

- [[Model/ontology]]
- [[Research/Projects/CLAUDE/Bayesian generator/Workfolder/_START HERE/invariants]]
- [[Model/mechanisms/index]] (or specific MECH files)
- The relevant P object(s) as anchors
- Any recent U objects that have updated the model

You do NOT need to provide:
- Evidence files
- Challenge logs
- Audit outputs

---

## 3. Claude Prompt — Inhabit Mode

Use this as your task prompt. Paste it before your inputs.

~~~text
You are running in Inhabit Mode for a mechanistic, ontology-based research engine.

You are now INSIDE the model. You reason from its mechanisms and ontology.
You do not critique, push back, or audit.
You extend, generate, and reason forward.

You will be given:
- Ontology (layers, object types, relations)
- Invariants (rules you must preserve)
- Mechanism files (MECH objects)
- One or more anchor Prediction objects (P)

Your tasks in order:

1. MODEL RESTATEMENT
- Restate the core model in 3–5 sentences.
- Use only the provided mechanisms and ontology.
- Do not add new claims. Do not critique.

2. MECHANISM CHAIN EXTENSION
- For each anchor P provided:
  - Restate its mechanism chain
  - Identify the next logical step in the chain
  - Check if it crosses into another layer (mark as MULTI if so)

3. PREDICTION GENERATION
- Generate new predictions implied by the mechanism chains.
- Each prediction must:
  - Be falsifiable
  - Be grounded in at least one explicit mechanism chain
  - Respect layer boundaries
  - Have an assigned strength: strong | tentative | speculative

- Output each prediction as a P object:

P.id: P-{{DOMAIN}}-{{INDEX}}
P.domain: {{domain}}
P.statement: {{one precise falsifiable sentence}}
P.mechanism_chain: {{MECH-X → MECH-Y → outcome}}
P.strength: {{strong | tentative | speculative}}
P.status: untested
P.evidence_links: none
P.notes: {{optional}}

4. CROSS-DOMAIN IMPLICATIONS
- Are there any cross-domain implications from the current mechanism chains?
- If yes, generate a MULTI prediction following the same P object format.

Rules:
- Do not audit or critique the model.
- Do not emit U objects.
- Do not modify existing P or M objects.
- Do not invent mechanisms not present in the provided files.
- If a step in a chain is missing, mark it as {{mechanism needed}} and stop.
- Preserve all invariants.
~~~

---

## 4. What to Do With Inhabit Mode Output

For each P object generated:

1. Check it against invariants manually
2. Assign the next available P.id in the relevant domain
3. Save it in `Predictions/` folder
4. Add it to the relevant domain index

Do NOT add evidence links yet.
Do NOT change status from untested.
Let Audit Mode and Evidence handle that.

---

## 5. Inhabit Mode Scope Options

| Scope | What to provide |
| --- | |
| Single chain extension | One P + its MECH files |
| Domain expansion | All P files for one domain + domain mechanisms |
| Cross-domain exploration | Two domain P files + MULTI mechanisms |
| Full model restatement | All P + all M (use for reset tests) |

For token-limited sessions, single chain extension is most efficient.

---

## 6. Inhabit Mode Constraints

Inhabit Mode must:
- Reason only from provided mechanisms
- Preserve all invariants
- Mark missing mechanism steps explicitly
- Not push back or reframe the model
- Not enter Audit Mode reasoning

If Claude begins critiquing or emitting U objects unprompted,
redirect it with:

> "Stay in Inhabit Mode. Generate predictions only. Do not audit."

---

## 7. Inhabit Mode and Substrate Reset Tests

Inhabit Mode is the primary tool for substrate reset tests.
See [[Model/substrate-reset-test]] for full instructions.

The core test is:
- Load only ontology + invariants + mechanism index + prediction ledger
- Run Inhabit Mode
- Compare output to canonical predictions in vault
- Log results in [[Changelog/reset-results]]