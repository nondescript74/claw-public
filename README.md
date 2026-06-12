# CLAW — Cross-LLM Arbitration Workflow

**Operational cognition infrastructure for working with models that cannot be trusted to preserve truth, context, or intent on their own.**

---

Over the past year I kept hitting the same failure mode, in different costumes.

A verifier named the framework behind a production endpoint — confidently, specifically, and wrong, contradicted by the curl bytes sitting next to its answer. A deployment service named `web` turned out to be a backend, and acting on the name broke a production surface until the change was reverted. An agent with OAuth authorization claimed repository access it did not have. Two directives, both valid, collided — and the model quietly picked one and never mentioned the other. A long sequence of individually reasonable edits left a document that no longer sounded like me.

## The problem

None of these are intelligence failures. The models were fluent the entire time. They are **state failures**: fabricated state, collapsed context, silently substituted intent, eroded identity. A model can generate a convincing answer and still be unable to preserve truth across long-running work. And these are the first systems we have built that fail *persuasively* — the failure modes hide behind fluency.

## The thesis

CLAW is the infrastructure I built to compensate for that reality.

It is not a prompt library. It is a control system — the kind you build when you stop treating LLMs as assistants and start treating them as what they operationally are: **unreliable cognitive subsystems in a distributed system, requiring governance, evidence, replayability, and arbitration.** Distributed systems engineering solved these problems for machines decades ago. Nobody had applied the discipline to machine cognition.

What the system enforces, compressed:

- **No claim without evidence.** Assertions about hosts, frameworks, auth state, status codes, or data fields not present in reproduced bytes or observed artifacts are automatically REJECTED — regardless of model confidence or identity. Truth lives in the bytes; the model's restatement is a convenience view.
- **Authority is layered, and the layers do not collapse.** Evidence artifacts, durable truth, and session continuity live on separate surfaces with explicit precedence. The continuity surface never overrides the durable one.
- **Conflicts are surfaced, never blended.** Incompatible directives are enumerated against a deterministic resolution hierarchy: verified runtime state → durable control plane → current operator directive → historical spec text. No silent substitution.
- **Roles bind to surfaces, not to brands.** Synthesis, verification, candidate implementation, and arbitration are functions; providers rotate through them by explicit binding only. Confident output is not an authority claim.
- **Disagreement between verifiers is signal, not noise.** Multiple-model outputs are never silently averaged. They enter arbitration: claims extracted, classified, resolved, with dropped claims accounted for.
- **Maturity language never collapses.** PROVEN ≠ IMPLEMENTED ≠ DESIGN GOAL, enforced in-band inside artifacts, not in disclaimers attached to them.
- **Authorship is a correctness property.** For artifacts that carry a person's identity, correctness is continuity of identity under transformation. A hundred good edits that cumulatively erase the author are a system failure with a name: cumulative identity erosion.

## Architecture overview

```
                    ┌────────────────────────────────────────────┐
                    │              OPERATOR                       │
                    │   (authority source; T-tier gates)          │
                    └──────────────────┬─────────────────────────┘
                                       │
            ┌──────────────────────────┼──────────────────────────┐
            │              AUTHORITY SURFACES                      │
            │                                                      │
            │  S1 evidence/artifact   S2 durable truth   S3 session│
            │  reality                (canonical state)  continuity│
            │                                                      │
            │        invariant: S3 never overrides S2 or S1        │
            └──────────────────────────┬──────────────────────────┘
                                       │  reconcile before promotion
            ┌──────────────────────────┼──────────────────────────┐
            │              PROVIDER-GENERIC ROLES                  │
            │                                                      │
            │  synthesis (S5) · external verification (S4)         │
            │  candidate implementation (S6) · arbitration kernel  │
            │                                                      │
            │  every output = candidate state until evidence-      │
            │  verified and reconciled into S1/S2                  │
            └─────────────────────────────────────────────────────┘
```

Models produce candidate state. Surfaces hold truth. Arbitration and evidence rules govern every promotion across that line.

## Examples

The doctrine generalized because it was extracted, not designed. Four working instances, each documented in `examples/`:

- **[Phoenix](examples/phoenix/)** — replayable cognition: hash-anchored snapshots at every layer, contradiction pressure as a first-class quantity, hypotheses designed for their rejection condition.
- **[Trivera](examples/trivera/)** — institutional continuity: a governance agent whose memory belongs to the seat, not the steward; append-only ledger, rebuildable projections, cite-or-decline.
- **[MHT-FAISS](examples/mht-faiss/)** — contradictory hypotheses require structure, not averaging.
- **[CognoGrav](examples/cognograv/)** — premature convergence destroys possibility space; contradictions are geometry.

## Repository map

| Path | What lives there |
|---|---|
| `evolution/` | Where this came from — [ORIGIN](evolution/ORIGIN.md) (the reasoning), [TIMELINE](evolution/TIMELINE.md) (the dates), [WHY_PUBLISH](evolution/WHY_PUBLISH.md) |
| `doctrine/` | The normative rules, each one a scar with a date on it |
| `examples/` | The four domain instances, in problem → failure mode → invariant → correction → lesson form |
| `reference/` | Mechanics: handoff formats, arbitration flow, surface reconciliation, boot contracts, a worked session |
| `architecture/` `handoffs/` `arbitration/` `boot/` `evidence/` `docs/` | Expansion surfaces — populated as doctrine-grade material clears the curation gate |
| `media/` | Diagrams |

This is a curated, one-way derivation from a private operational system (`private CLAW → curation → claw-public`). It will grow the way it was built: incrementally, evidence first.

## Origin

I did not set out to build a multi-agent control plane. I kept solving the same systems problem in different domains until the pattern became impossible to ignore. That story — storage correctness → replayable cognition → evidence doctrine → patent provenance → institutional governance → experimental rigor → CLAW — is in **[evolution/ORIGIN.md](evolution/ORIGIN.md)**. Read that first.

## License

CLAW is released under the Apache License 2.0. The intent is practical adoption and experimentation. The doctrine, examples, and reference artifacts are shared so others can build on them without relearning the same failure modes through expensive experience.

## Operating principle

> The system is correct only when code, runtime behavior, evidence artifacts, and agent reasoning are aligned and verified.

Anything else is drift.
