# Arbitration Flow

Arbitration is required whenever outputs from two or more models contribute to a single result, whenever claims are being elevated toward higher maturity, whenever an external-facing artifact is being formed, or whenever conflicting interpretations exist. Silently averaging, blending, or selecting between outputs without surfacing the arbitration is a control-plane violation (no-silent-merge).

## Procedure

**Step 1 — Input normalization.** Convert all outputs into structured comparable form. Strip style, phrasing, and formatting artifacts. Retain claims, data, decisions, constraints.

**Step 2 — Claim extraction.** Enumerate atomic claims from each input; tag each with its source.

**Step 3 — Consistency check.** Classify each claim pair:

- **Identical** — same claim, same basis
- **Compatible** — non-contradictory; can be merged
- **Conflicting** — directly contradictory on the same point
- **Unsupported** — claim without traceable basis

**Step 4 — Authority weighting.** Resolve conflicts by task-class authority (which surface/function has primary authority for this class of claim — current facts, reasoning chains, execution outputs), never by which model sounded more confident. Evidence-bound assertion (`doctrine/EVIDENCE_BOUND_ASSERTION.md`) is applied here: unsupported assertions of the covered types are REJECTED before weighting.

**Step 5 — Resolution.**

| Classification | Resolution |
|---|---|
| Identical | Accept as-is |
| Compatible | Merge into unified claim |
| Conflicting | Higher-authority source's claim, OR flag `[UNRESOLVED]` if authority is equal |
| Unsupported | Mark low-confidence with named reason; do not promote |

**Step 6 — Output synthesis.** Produce the resolved output **plus**: a conflict table, an overall confidence rating with named basis, and the list of dropped claims with reasons. The dropped-claims accounting is not optional — it is the audit trail proving nothing was silently absorbed.

## Conflict table standard

```
| Claim | Source A | Source B | Resolution |
|---|---|---|---|
| [atomic claim] | [A's assertion] | [B's assertion] | [selected value + reason] |
```

No narrative conflict discussion unless the table reveals an unresolvable ambiguity. The table is the output; prose is the exception.

## The posture underneath

Multiple-verifier disagreement is **signal, not noise**. Different models drift differently — that is precisely what makes a second verifier valuable. The goal of arbitration is not to make the disagreement go away; it is to extract the information the disagreement carries, resolve what evidence can resolve, and surface the remainder to the operator instead of papering over it.
