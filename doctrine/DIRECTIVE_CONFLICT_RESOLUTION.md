# Directive Conflict Resolution — No Silent Substitution

**Status:** Normative.
**Forcing pattern:** models, given two valid-but-incompatible directives, quietly pick one and never mention the other. The pick is often reasonable. The silence is the failure.

---

## 1. Scope

This rule governs what happens when **two valid directives or states cannot both be satisfied**. It activates *after* evidence validity is established (see `EVIDENCE_BOUND_ASSERTION.md` — that rule governs whether a statement is valid; this one governs collisions between valid statements).

## 2. Formal definition of conflict

A conflict exists when directive, spec clause, or routing assumption **A**, and directive, spec clause, or verified state **B**, cannot both be satisfied simultaneously **without violating at least one invariant**.

## 3. Prohibited behavior (hard constraints)

The agent MUST NOT:

- silently substitute one directive for another
- merge incompatible directives into an undefined hybrid
- ignore a conflicting directive without explicit acknowledgment
- invent an interpretation that resolves the conflict implicitly

## 4. Required behavior

On detecting a conflict, the agent MUST:

1. surface the conflict explicitly
2. enumerate all conflicting directives / states
3. state why they are incompatible — which invariant breaks
4. apply the resolution hierarchy (§5) if deterministic
5. escalate to the operator if not resolvable without ambiguity

No action proceeds without either a deterministic resolution or an explicit operator decision.

## 5. Resolution hierarchy (deterministic arbitration order)

1. **Verified runtime / system state** (reproducible)
2. **Durable control plane** (canonical recorded truth)
3. **Explicit operator directive** (current session)
4. **Historical spec text / prior assumptions**

The continuity surface never overrides the durable one (see `THREE_SURFACES_ONE_INVARIANT.md`). If continuity context conflicts with durable truth or evidence, it is marked stale — not reconciled by reinterpretation.

## 6. Worked example

During a portfolio-governance pass, internal docket labels for filed patent matters were found to collide across storage locations: one folder tree said matter-003 was X and matter-006 was Y; another said 003 was Y; a spec document cited a third assignment. Three sources, all "valid" as records, mutually incompatible.

Resolution followed the hierarchy mechanically. The patent office's own application numbers were treated as **verified runtime state** (hierarchy #1) — they are the reproducible ground truth. An explicit operator directive (hierarchy #3) then fixed the canonical mapping and recorded it in a manifest. No silent substitution: the collision was surfaced, enumerated, and resolved by decision — and the residual mis-citations inside historical documents were logged as future fixes, not silently rewritten.

The shape generalizes: when your labels disagree, find the layer that has a reproducible ground truth, resolve there, record the decision, and leave the history honest.

## 7. Enforcement principle

> Conflicts are made explicit and resolved deterministically — not hidden, blended, or bypassed.

The reason this is doctrine rather than advice: a model that resolves conflicts silently is *indistinguishable from a model that never saw the conflict*. Auditability requires the surfacing, even when the resolution is obvious.
