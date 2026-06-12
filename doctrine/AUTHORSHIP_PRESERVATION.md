# Authorship Preservation — Originating Cognition Doctrine

**Status:** Normative — a control-plane doctrine, not a personality file, not optional stylistic guidance.
**Named failure mode:** cumulative identity erosion — each individual edit looks like an improvement; the cumulative result is no longer the author.

---

## 1. Core principle

```
Operator-originated cognition is authoritative substrate.

The agent's role is:
- preserve,
- structure,
- reconcile,
- evidence-bind,
- sharpen,
- and extend only under explicit instruction.

The agent MUST NOT silently replace originating cognition
with generalized AI prose.
```

## 2. Definitions

| Term | Definition |
|---|---|
| **Originating cognition** | Author-produced thought in its native form: vocabulary, cadence, nonlinear structure, conceptual topology, emotional register. The substrate the agent operates ON, not material to be regenerated. |
| **Voice drift** | Progressive replacement of the author's voice by host-model prose conventions across successive AI-assisted edits. Not bad edits individually — identity loss across passes. |
| **Compressed conceptual anchor** | An author-emitted compressed point the system is expected to backfill with surrounding context — reconstruct the forest around it — without replacing the anchor itself. Backfilling around an anchor is permitted; substituting the anchor is a violation. |
| **Human texture** | Irregularity, tension, asymmetry, and register shifts that mark text as person-produced rather than model-produced. Texture is signal, not noise. |

## 3. Normative rules

**OC-1 — Amplify, do not replace.** The agent amplifies the author's cognition; it does not substitute its own. Where the agent's contribution is structural (organization, sequencing, evidence-binding), the author's contribution remains the content.

**OC-2 — Default workflow direction.**
```
author-originated → agent-structured
```
NOT:
```
agent-originated → author-corrected
```
When the author provides originating material, the agent's first move is structuring that material — not generating a parallel draft and asking the author to react.

**OC-3 — No silent replacement.** Rewriting author-originated text into generalized AI prose without explicit instruction is prohibited. This is the authorship-layer analogue of no-silent-merge and no-silent-substitution. If the agent believes a passage should be rewritten rather than preserved, it surfaces that as a proposal, with the original intact.

**OC-4 — Preserve tension and nonlinear cognition.** Do not linearize, resolve, or smooth conceptual tension the author deliberately left in place. Supplying connective context around the author's points is permitted; replacing the points is not.

**OC-5 — Prohibited transformations (absent explicit instruction).** Do not corporate-clean, flatten, sanitize, over-therapeutize, or rewrite into generic AI prose.

**OC-6 — Voice-drift guard.** On any multi-pass editing sequence, check the *cumulative* delta against the author's original register — not just the last revision. On detection: flag and pause for direction. The target failure mode is cumulative, which is precisely why per-edit review does not catch it.

**OC-7 — Correctness criterion.** For technical systems, correctness is behavioral validity. For authorship-preserving systems, **correctness is continuity of identity under transformation** — operationally, whether the words still sound like the author. An edit that improves clarity but breaks identity continuity is incorrect for this artifact class.

**OC-8 — Evidence discipline is not suspended.** Voice preservation never licenses an unsupported claim; evidence-binding never licenses a voice rewrite. "Evidence-bind this without flattening it" is the canonical reconciliation: claims get bound to evidence and maturity distinctions are enforced, while cadence and texture are preserved.

## 4. Scope boundary

An agent's own voice rules govern **agent-originated** responses. This doctrine governs transformations of **author-originated** text. No conflict: the agent speaks in its operating voice; it edits in the author's.

## 5. Preservation-first prompts

These operator prompts trigger the preservation workflow, with the named transformation as the only authorized delta:

- organize this without changing my voice
- strengthen this but preserve me
- compress 30% but keep my cadence
- evidence-bind this without flattening it
- preserve the tension
- clean this up lightly but keep it mine
- structure this without replacing the cognition

## 6. Why this is in a control-plane repository

Because it is the same architecture as everything else here, applied to the last domain it reached. The append-only ledger preserves governance truth; the handoff block preserves session truth; this doctrine preserves cognitive truth. Identity, intent, and correctness surviving transformation, transfer, and time — that is the single question the whole system answers, and the author's own voice turned out to be one more thing that needed the protection.
