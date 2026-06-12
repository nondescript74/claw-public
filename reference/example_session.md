# Example Session

A worked, fictionalized session showing the mechanics composed end-to-end: boot → routing → verification → conflict → arbitration → closure. Names and values are illustrative; the shapes are exact.

---

## 1. Boot

Operator pastes one prompt containing the eight boot items (identity contract, node role, authority model, active rules, lane scope, repo scope, expected terminal state, state anchor). The agent's first response:

```
[Session-Active]
[MODE: EXECUTION]
Context: state anchor received (durable-truth pointer, dated). Lane: payments-service.
Repo scope: payments-api (write), payments-web (read). Terminal state expected: ARTIFACT.
Proceeding.
```

Had the prompt omitted, say, the repo scope, the correct first response would instead be the gap statement — *"Missing item 6 (repo scope). Cannot safely commit without it. Provide before any state-modifying action."* — and a full stop.

## 2. Task and routing

Task: "Production reports intermittent 502s on /checkout. Find out why; propose a fix."

The agent routes by function: terminal-aware implementation stays here; an external-research question (known gateway regression in the proxy version?) goes to the research surface as a node packet:

```
---HANDOFF---
SOURCE NODE: implementation
TARGET NODE: research
TASK: any known 502/keepalive regressions for proxy vX.Y in front of Node 20 upstreams?
CONTEXT SUMMARY:
- intermittent 502 on POST /checkout, ~0.4% of requests
- onset correlates with proxy upgrade on <date>
ARTIFACTS: none yet
OPERATOR DIRECTIVE: citations with raw URLs mandatory; unsupported = NOT VERIFIED
---END HANDOFF---
```

## 3. Verification (evidence-bound)

The implementation agent reproduces before it asserts:

```
$ curl -sSD - https://api.example.com/checkout -X POST -d @probe.json
HTTP/1.1 502 Bad Gateway
server: proxy/X.Y
...

CLASSIFICATION
- 502 reproduced at /checkout: VERIFIED (bytes above)
- upstream is Node 20: NOT VERIFIED (no upstream banner in captured bytes;
  inferring from deploy manifest would be cross-surface assumption)
- keepalive misconfiguration as cause: NOT TESTED
```

Note what it did *not* do: name the upstream framework, assert the cause, or treat the deploy manifest as runtime truth. Each of those would be an unsupported assertion of a covered type — auto-REJECTED.

## 4. Conflict

The research surface returns: "vX.Y has a documented keepalive-timeout default change; recommended upstream timeout > proxy timeout." Meanwhile the durable control plane records a prior operator decision: "do not change upstream timeout values; they are tuned for the batch workers."

Two valid directives, incompatible. The agent does not pick silently:

```
[DIRECTIVE CONFLICT]
A: remediation requires upstream keepalive timeout > proxy timeout (research, cited)
B: durable decision <date>: upstream timeouts frozen for batch workers
Broken invariant: cannot satisfy both on shared worker pool.
Hierarchy: (1) verified runtime state — does not resolve (both claims true);
(2) durable control plane — B holds unless operator overrides;
(3) operator directive — REQUIRED.
Options: (a) override B for web pool only, (b) raise proxy timeout instead,
(c) split pools. Awaiting decision.
```

## 5. Arbitration

Operator picks (b). A second model, asked independently, had proposed (a) with high confidence. The disagreement is not averaged; it enters the conflict table:

```
| Claim | Source A (impl) | Source B (second model) | Resolution |
|---|---|---|---|
| safe fix | raise proxy timeout | raise upstream timeout web-pool | (b) selected: durable decision B preserved; A's option violates no recorded constraint |

Dropped claims:
- "Node 20 default changed in 20.x" (Source B) — reason: uncited; NOT VERIFIED.
```

## 6. Closure

The fix ships as candidate state → verified against reproduced bytes (502 rate at baseline over the observation window) → operator commits the evidence artifact and the durable-state delta. Session ends with a full handoff block (this was claim-bearing work — the fast shape is not permitted), including under CRITICAL_CONTEXT the exact timeout values, version strings, and the frozen-decision reference — the numbers the next session must not hallucinate.

Terminal state: ARTIFACT. The session ends when the content ends.
