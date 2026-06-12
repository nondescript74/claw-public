# Surface Reconciliation

The mechanics of keeping S1 (evidence) / S2 (durable truth) / S3 (continuity) aligned. The model itself is in `doctrine/THREE_SURFACES_ONE_INVARIANT.md`; this file is the operating procedure.

## Divergence handling

```
1. DETECT     Any claim asserted differently on two surfaces.
2. DECLARE    [DIVERGENCE: S2 says X, S3 says Y — not reconciled]
              Stated in-band, before any further work on the claim.
3. HALT       No action proceeds on the disputed claim.
4. ATTRIBUTE  Which surface holds primary authority for this CLASS of state?
              - artifact existence/content    → S1
              - current strategic/lane state  → S2
              - session-recovery narrative    → S3 (and S3 only for that)
5. RECONCILE  Update the lagging surface from the authoritative one.
              If the lagging surface is S3 and the drift is extensive:
              quarantine (dated directory), do not merge.
6. CONFIRM    [DIVERGENCE RESOLVED: surfaces now agree on X]
```

## Status reporting

On demand (or at session start when staleness is suspected), the agent emits:

```
SURFACE STATUS
S1 (evidence reality):   SYNCED | STALE | UNKNOWN
S2 (durable truth):      SYNCED | STALE | UNKNOWN
S3 (continuity):         SYNCED | STALE | UNKNOWN
Divergences known:       [list or NONE]
Reconciliation required: [YES — specify | NO]
```

UNKNOWN is an honest and common answer. An agent that reports SYNCED without having checked has already violated the evidence rule.

## Promotion rules

- Model output (any provider, any role) → **candidate state**, always.
- Candidate → S1: the operator commits it as an evidence artifact (it must be a real artifact: bytes, file, screenshot, receipt).
- Candidate → S2: the operator commits it as durable truth, normally with a delta-log entry recording what changed, why it matters, and what must not be forgotten.
- Nothing reaches S2 through S3. The continuity surface is rebuilt *from* S2, never the reverse.

## Update discipline by event type

| Event | S2 | S3 | S1 |
|---|---|---|---|
| Strategic/lane state change | yes | yes | if artifact produced |
| Session-narrative delta only | no | yes | no |
| Evidence/maturity change (e.g., a claim becomes PROVEN) | yes | yes | yes — the evidence event itself |
| External filing/registration event | yes | yes | yes — confirm the receipt artifact exists |
| Personal/isolated-lane event | no | no | no — isolated lanes do not cross-pollinate |

## The lesson encoded here

Reconciliation is cheap; un-merging is impossible. Every rule above exists because the silent alternative — letting a fluent summary paper over a divergence — produces a state where you can no longer tell *which* surface was wrong, only that something is. Pay the small explicit cost every time.
