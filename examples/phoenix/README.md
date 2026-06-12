# Phoenix — Replayable Cognition and Contradiction Pressure

## 1. Public surfaces

- [industriallystrong.com/cognition](https://industriallystrong.com/cognition) — the unauthenticated evidence surface: production frames of the hypothesis grid, replay-identity footer, runner evidence packets, demonstrator labeling
- [industriallystrong.com/systems/qrlphoenix](https://industriallystrong.com/systems/qrlphoenix) — system overview
- [qrlphoenix.industriallystrong.com](https://qrlphoenix.industriallystrong.com) — live demonstrator
- [compare.industriallystrong.com](https://compare.industriallystrong.com) — architecture comparator surface

## 2. Problem domain

A directional-cognition substrate running against futures markets. Finance is the demonstration substrate, not the thesis — the data is public, contradiction dynamics are continuous, and the failure mode of bad reasoning is observable. The operational question: can you audit what the system believed, why, and how that belief held up — after the fact, at the byte level?

## 3. Failure mode

Two, compounding. **Opaque inference state:** most production AI systems cannot reproduce their own displayed state — the inference runs, renders, and evaporates. **Collapsed evidence:** most systems compress everything into a single directional verdict, so a long thesis with rising contradiction and one with declining contradiction produce the same output. The contradiction gets silently absorbed instead of surfaced.

## 4. CLAW pattern expressed

- **Replay identity.** Every snapshot at every layer carries a deterministic content-addressed hash. Given the same inputs, byte-identical outputs. A reviewer can re-derive any displayed state and check it against the stored hash.
- **Contradiction pressure as a first-class quantity.** Evidence pressure and contradiction pressure tracked as independent scalars, never collapsed into net sentiment. The load-bearing output is whether a belief's structural integrity is strengthening or degrading — not "buy or sell."
- **Design for the rejection condition.** The falsifiability layer is built so the hypothesis is *allowed to fail*: sealed single authoritative evaluation against a content-hash-frozen corpus, and a five-state outcome taxonomy (REJECTED / PARTIAL_USEFUL / USEFUL_BUT_NONGENERALIZABLE / VALIDATED_WITHIN_SCOPE / INVALIDATED_BY_EXPANSION) where most systems have two.
- **Demonstrator governance.** Surfaces running on seeded scenarios carry a DEMONSTRATOR label in-band on every frame, structurally co-located with the data, guarded by regression tests — removable only when the maturity criterion is actually met. PROVEN ≠ IMPLEMENTED ≠ DESIGN GOAL, enforced inside the artifact.

## 5. What this example demonstrates

That contradiction-aware, replay-anchored governance is buildable in production, not aspirational — and that it generalizes: replace "instrument bias" with "policy hypothesis" or "operating belief held by an AI agent" and the same primitives describe a control plane for any autonomous reasoning system. An agent holding a plan that meets contradicting evidence ought to surface the contradiction, not absorb it silently into a new plan.

## 6. What remains private or intentionally abstracted

Locked statistical thresholds, bar/execution semantics, pair-selection mechanics, the backend implementation, and operational state. The governance architecture is the published artifact; the trading mechanics are not. The authenticated cockpit exists but is operator-only by design.
