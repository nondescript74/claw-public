# MHT-FAISS — Contradictory Hypotheses Require Structure, Not Averaging

## 1. Public surfaces

- [industriallystrong.com/posts/demomhtfaiss-revamped.html](https://industriallystrong.com/posts/demomhtfaiss-revamped.html) — public demonstration post
- [industriallystrong.com/decks](https://industriallystrong.com/decks) — narrative deck surface (includes the MHT deck)
- [industriallystrong.com/research](https://industriallystrong.com/research) — research overview

## 2. Problem domain

Hypothesis management over high-dimensional evidence — where multiple incompatible interpretations of the same observations must coexist until evidence resolves them. The components come from mature lineages: Multiple Hypothesis Tracking (deferred data association over a branching interpretation tree) and approximate nearest-neighbor retrieval (FAISS-class indexes).

## 3. Failure mode

**Both components are convergence-accelerating by design.** ANN search structurally reinforces dominant interpretations — sparse alternatives fall outside the searched cells, so the system converges toward consensus as a property of the index, not as a conclusion from evidence. Hypothesis pruning compounds it: what n-scan pruning and k-best selection discard is precisely the sparse branches. The aggregate behavior is averaging toward the dominant cluster — exactly where the early signal of a regime change is *not*. The failure does not look like an error. It looks like confidence.

The same dynamic governs multi-model AI workflows: ask three models, embed their answers, take the consensus — and you have built the same convergence accelerator, blind to the minority interpretation that happens to be correct.

## 4. CLAW pattern expressed

- **Sparse hypothesis preservation as the primary epistemic objective** — not a computational cost to minimize. Keep contradictory interpretations alive, at known bounded cost, long enough for evidence to make the resolution legible.
- **Contradictions are information-dense objects:** one that dissipates under new evidence tells you something different from one that compresses — and a system that averages cannot see the difference.
- **Hypothesis collapse is an auditable event,** recorded with the evidence that justified it — never a silent side effect of an index parameter.
- **Disagreement routes to arbitration** (`reference/arbitration_flow.md`), with the storage engine's vocabulary unchanged: divergence surfaced rather than blended; the both-valid case escalated rather than guessed.

## 5. What this example demonstrates

The multi-model doctrine in its purest form: never silently average disagreeing sources — the disagreement is the signal. What arbitration is to two model outputs, structured hypothesis preservation is to two interpretations of evidence. Same invariant, one level deeper in the stack. It also motivated the upstream question — *why* premature convergence is the dangerous failure mode — which became its own line of work (`examples/cognograv/`).

## 6. What remains private or intentionally abstracted

Mechanism-level detail — index construction, retention scoring, branch-collapse criteria, benchmark data — is out of scope here. Related work is the subject of filed patent matter, and the published boundary is drawn accordingly: governance properties yes, claim-bearing mechanism no. The private evidence substrate (experiment outputs, evidence manifests) stays private.
