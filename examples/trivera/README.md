# Trivera — Institutional Continuity

## 1. Public surfaces

None yet — deliberately. The first deployment is a working homeowners-association board agent, and its operational environment is private for hard reasons (member records, contracts, institutional documents). This case study *is* the public surface, and that is consistent with the example's own doctrine: deployments inherit doctrine, never each other's implementation details. The same rule applies to readers: what generalizes is published here; what is operational stays with the institution.

## 2. Problem domain

Volunteer institutions have rolling memory loss as a structural feature. Board members rotate; the person who knew why a policy exists leaves; decisions live in email threads owned by individuals; scanned documents accumulate that nobody has verified. Every seat transition is a small institutional stroke. The obvious fix — "give the board an AI assistant over its documents" — runs straight into this repository's founding failure mode.

## 3. Failure mode

**Fabricated recall:** a fluent model over an unverified corpus answers "what does our policy say about X" even when no verified document supports it — confident answers with fabricated provenance, worse than no memory. **Memory bound to persons:** knowledge traveling with the steward evaporates at every transition. **Silent OCR-and-trust:** corrupted text extractions become canonical by default because nobody ever explicitly verified them.

## 4. CLAW pattern expressed

- **Memory belongs to the seat, not the steward.** Dashboards, audit logs, drafts, and pending queues travel with the position; people rotate orthogonally. Institutional continuity is session continuity at a different timescale.
- **Append-only ledger + rebuildable projections** (`doctrine/APPEND_ONLY_PROJECTION.md`). Operational truth must not exist only in projection state.
- **Cite or decline.** The agent answers only from verified ingested context; missing context is named, not invented. Every answer carries a maturity label (VERIFIED · PARTIALLY VERIFIED · NOT FOUND · CONFLICT · STALE · …), and the gate is mechanical: zero verified text *forces* NOT FOUND; low-confidence extraction *caps* at PARTIALLY VERIFIED.
- **Two-seat promotion.** Scanned documents enter a remediation queue and never auto-promote; crystallizing extracted text into canonical substrate requires a reviewing seat distinct from the extracting seat.
- **Closure requires evidence artifacts.** "We discussed this and resolved it" is not closure.
- **Three authenticity axes, never collapsed:** source (provenance), text (integrity), governance (legitimacy). A textually verified document is not thereby governance-authentic.

## 5. What this example demonstrates

The honest-bootstrap pattern: the deployment launched with its decision table visibly empty and most of its corpus labeled unverified — because an institutional memory that starts by overstating what it knows has already failed. It also demonstrates doctrine restraint: a post-deployment review checked every pattern the deployment produced against core doctrine and concluded the core needed **no mutation** — observed patterns were recorded as candidates, not promoted. The system's immune response against its own feature creep held at exactly the moment success made creep tempting.

## 6. What remains private or intentionally abstracted

Everything operational: the institution's documents, members, finances, vendor terms, remediation queue contents, open questions, and the deployment codebase. The seven operating invariants are published above in domain-generic form; their institution-specific bindings are not.
