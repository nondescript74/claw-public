# Append-Only Substrate, Rebuildable Projections

**Status:** Normative.
**Origin domain:** institutional governance (the TriveraAgent deployment — see `examples/trivera/`), generalizing a pattern first built for storage and replayable cognition.

---

## 1. The model

Persistent truth is an **append-only ledger of events** — motions, votes, decisions, closeouts, intake records, remediation actions, whatever the domain's atoms of fact are. Everything a human actually looks at — dashboards, summaries, status pages, "current state" views — is a **projection** of that ledger, and every projection MUST be rebuildable from it.

Two consequences, both load-bearing:

- **Operational truth must not exist only in projection state.** If a fact lives in a dashboard but cannot be re-derived from the ledger, it is not a fact yet — it is drift wearing a UI.
- **The source record is never mutated.** When an append-only overlay event (a verdict, a closure, a reopening) changes an item's operative status, the surface renders the *effective* state derived from the latest overlay — and exposes only the actions valid in that state. A closed item leaves the active list; a reopen is itself a new event. History stays honest.

## 2. Why this matters for AI-mediated work

Language models are projection machines. Ask one "what's the current state?" and it will synthesize a fluent answer from whatever context it holds — which is to say, it will *generate a projection with no ledger underneath it*. The append-only discipline is the structural antidote: the agent's view of state is only as authoritative as its ability to point at the events that produced it. An agent answer that cannot be rebuilt from ledger events gets the same treatment as a dashboard that can't: candidate state, not truth.

## 3. Supporting rules observed in deployment

**Verification before crystallization.** A scanned or OCR'd source is an operational dependency only until a steward verifies its materialized text once. After acceptance: the materialized text is the operational substrate; the raw source becomes provenance — retained, auditable, never silently re-derived. For governance-grade primitives, promotion requires a **two-seat floor**: the reviewing seat is distinct from the extracting seat. No silent OCR-and-trust.

**Closure requires evidence artifacts.** Closing an open question or downgrading a risk signal requires a referenced artifact — a document, a vote record, a confirmation. Closure narrative alone ("we discussed this and resolved it") is not closure.

**Continuity ≠ closeout.** A container (a topic, a lane, an initiative) stays ACTIVE after a contained task closes; deferred follow-ups attach to the container's lineage rather than blocking the task's closure. Conflating container state with task state is an error in both directions.

**Authenticity axes do not collapse.** Three independent questions about any document or claim: *source* authenticity (who originated it — provenance), *text* authenticity (it is the text it claims to be — integrity), and *governance* authenticity (it was produced under actual authority and procedure — legitimacy). A textually verified document is not thereby governance-authentic. Systems that merge these axes inherit the weakest one while displaying the confidence of the strongest.

## 4. The pattern's lineage

This is the same architecture three times: a storage engine where hash-chained records are the substrate and every reconstruction is verifiable against them; a cognition substrate where hash-anchored snapshots make every displayed belief re-derivable; a governance agent where the ledger is the institution's memory and every dashboard is disposable. Substrate is sacred, projections are cheap, and the direction of derivation never reverses.
