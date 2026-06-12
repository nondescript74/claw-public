# Contributing

Contributions are governed the same way everything in this repository is governed. That is not boilerplate — it is the point.

## What is welcome

- **Failure analyses.** A documented encounter with one of the failure modes this doctrine targets (fabricated state, silent substitution, authority escalation, identity erosion) — with evidence: reproduced bytes, logs, screenshots, commit history. These are the highest-value contribution and may become worked examples or new doctrine candidates.
- **Corrections bound to evidence.** If a claim in this repo is wrong, show the artifact that contradicts it. Unsupported "this is wrong" is NOT VERIFIED; supported correction is a gift.
- **Generalization reports.** You applied an invariant from `doctrine/` in your own domain and it held, bent, or broke. Document which, and how.
- **Clarity edits** to reference material — with one constraint, below.

## What is not accepted

- Prompt collections, model-specific tips, or vendor benchmarks. Out of scope by design (see `evolution/WHY_PUBLISH.md`).
- Changes to `evolution/ORIGIN.md` or other first-person material. Those files carry the operator's voice; the authorship-preservation doctrine (`doctrine/AUTHORSHIP_PRESERVATION.md`) applies to this repository's own contents. Structural suggestions are fine as issues; rewrites will be declined regardless of how much they improve the prose.
- Claim-maturity inflation. A PR that upgrades a DESIGN GOAL to IMPLEMENTED, or an IMPLEMENTED to PROVEN, without pointing at the evidence event, will be declined on that ground alone.

## How doctrine changes

Doctrine files are normative and change by explicit, dated delta — never by drive-by edit. Propose a doctrine change as an issue containing: the forcing incident (with evidence), the invariant it implicates, the proposed text, and what existing doctrine it interacts with. Observed-but-unforced patterns are recorded as proposal candidates, not merged as doctrine; this repository's own history contains a worked example of that restraint.

## Mechanics

Contributions are accepted under the Apache License 2.0 (see LICENSE §5 — submission of contributions). Open an issue before a PR for anything beyond typo-level. Every assertion in a PR description is subject to the same classification vocabulary the repo uses: VERIFIED / NOT VERIFIED / REJECTED. Maintainer arbitration is final and will be explained, not just exercised.
