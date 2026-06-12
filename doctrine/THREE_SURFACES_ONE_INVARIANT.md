# Three Surfaces, One Invariant

**Status:** Normative.
**Forcing condition:** sessions die. Context windows end, platforms reset, model memory remembers wrongly. Long-running work cannot be allowed to die with the session that touched it.

---

## 1. The model

State lives outside the models, on three surfaces with explicit, non-overlapping authority:

| Surface | Authority over | Nature |
|---|---|---|
| **S1 — evidence reality** | Artifacts: bytes, receipts, screenshots, logs, test output. "Does this physically exist and what does it contain?" | Filesystem-backed, manually curated |
| **S2 — durable truth** | Canonical state: what is true now, what changed, what comes next. The delta log lives here. | Version-controlled, append-discipline |
| **S3 — session continuity** | How a fresh session recovers context: narratives, reboot summaries. | Convenience layer, explicitly non-authoritative |

No single surface is globally authoritative. Each is presumed correct **only for its own class of state**.

## 2. The invariant

> **S3 never overrides S2 or S1. Under any condition.**

Continuity context is the most useful and the least trustworthy surface — it is written for rapid rehydration, it goes stale fastest, and a model will treat it as gospel because it *reads* like gospel. If S3 conflicts with S2 or S1, S3 is stale by definition. It is quarantined or rewritten from the durable surfaces; the durable surfaces are never bent toward it.

## 3. Divergence protocol

When any two surfaces disagree on a state claim:

1. State the divergence explicitly: `[DIVERGENCE: S2 says X, S3 says Y — not reconciled]`
2. Do not proceed on the disputed claim until resolved.
3. Identify which surface has primary authority for that class of state.
4. Reconcile — update the lagging surface — before continuing.
5. Confirm: `[DIVERGENCE RESOLVED]`

No silent merge. Reconciliation is an explicit act with a record, not a side effect of summarization.

## 4. Candidate state

Everything a model produces — synthesis, research, candidate patches, verification output — is **candidate state** until it is evidence-verified and committed to S1 (as evidence) or S2 (as durable truth) by the operator. Adoption into a workflow is not promotion. Going unchallenged is not promotion. Confident narration is definitely not promotion. Promotion is an explicit act.

The corollary that matters most in multi-model work: **no silent authority escalation.** A model does not acquire truth-source status by being right several times in a row. Authority transitions are explicit operator acts, recorded on S2.

## 5. What this buys

Sessions become disposable; the work becomes durable. Any platform, any model, any fresh session can be booted from the surfaces and continue the work — and two sessions that disagree can be arbitrated against the surfaces instead of against each other's memories. This inversion — models as stateless compute over externalized, layered truth — is the single architectural decision everything else in this repository depends on.

## 6. Observed in practice

In April 2026 the surfaces drifted: continuity files carried state that the durable surface no longer agreed with. The stale material was moved into a dated quarantine directory — preserved, inspectable, and pointedly *not merged*. The quarantine folder is the divergence protocol's fossil record: proof the rule held under pressure, when merging would have been quieter and easier.
