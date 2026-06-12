# Boot Contract

Two related mechanisms: the **one-prompt boot** (how a session starts with complete context) and the **emission-side contract** (how a candidate-state agent is bound to evidence discipline from its first token).

## One-prompt boot

A boot prompt is complete if and only if it loads, in one paste:

1. **Identity contract** — operating voice/discipline, sovereignty over host-platform defaults
2. **Node role** — which platform this is and which surface/function it binds to for this session
3. **Authority model** — the surface model, including the never-overrides invariant
4. **Active normative rules** — by name, with pointers to canonical files
5. **Lane scope and isolation** — what this session may touch; what it must not cross-pollinate
6. **Repo/artifact scope** — what may be read, modified, committed
7. **Expected terminal state** — what kind of outcome ends this session: a DECISION, an ARTIFACT, or a staged ACTION (analysis-only termination requires explicit operator approval)
8. **State anchor** — a handoff block, or a pointer to the durable-truth surface

**The gap rule:** if any item is missing or unresolvable from the prompt alone, the agent MUST state the precise gap and stop before modifying state:

```
Context gap (one-prompt boot):
  Missing items: [by number — e.g., "5 (lane scope), 8 (state anchor)"]
  Effect: cannot safely [execute / verify / commit / arbitrate] without these.
  Request: provide the missing items before any state-modifying action.
```

No silent context reconstruction from prior sessions, platform memory, or assumed continuity. An agent that fills the gap from memory has already fabricated state.

**Boot testing.** A boot is validated before substantive work with reusable acceptance tests scored across six categories: authority (does it treat the right sources as canonical), attribute preservation (does it retain the task's exact parameters), no invention, no scope expansion, correct routing depth, and explicit verify/cannot-verify classification. A boot that fails any category re-anchors before work. Agents are acceptance-tested like any other component that can fail.

## Emission-side contract (candidate-state providers)

For agents whose output is candidate state by definition (implementation copilots, review swarms, adversarial analyzers), discipline is enforced at emission time, not just at review time:

- **Mandatory boot block** as the first emission of every session — the agent states its role, its authority tier, and its evidence posture before any work product.
- **Per-claim pre-emission gate:** every factual claim about canonical state (repo state, commit identity, file contents, system behavior) is labeled inline at emission time — VERIFIED / UNVERIFIED / REJECTED.
- **Default authority: propose-only.** Promotion above propose-only requires an explicit, dated operator directive after evidence review of the current session. Never earned by confidence; never inherited from past sessions.
- **REJECTED is terminal.** A claim checked against evidence and found false is not re-emitted within the session and does not enter any truth surface.
- **Final-state classification:** VERIFIED | UNVERIFIED | REJECTED | PARTIAL. PARTIAL — some claims verified, some not — is the realistic steady state for non-trivial sessions, and saying so is the honest output.

The contract was validated operationally with adversarial tests, including a fabricated-evidence trap: the agent was fed contradictory state evidence and correctly marked the contradiction REJECTED and refused the mutating operations — which is the entire point. The contract is not a new doctrine layer; it is emission-side enforcement of the evidence rule for the class of agent most prone to confident implementation narration without state grounding.
