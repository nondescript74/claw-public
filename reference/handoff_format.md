# Handoff Format

Context transfer between sessions or between agents is a formatted, auditable act — never an assumption of memory. No platform reliably persists cross-session context; the handoff block is the authoritative record of session state. If no handoff block is provided, the session starts clean, and the agent says so rather than pretending continuity.

## Three canonical shapes

| Shape | Use | Never use for |
|---|---|---|
| **Full (9-field)** | Session closure for multi-lane, claim-bearing, external-facing, or maturity-elevating work — anything producing durable state | — (most expensive; always sufficient) |
| **Fast (5-line)** | Single-lane rapid iteration, no claim elevation, no cross-lane dependencies | External-facing or claim-bearing work |
| **Node packet (6-field)** | Mid-session routing message between agents | Session closure of any kind — a packet is a message *inside* a session; a full handoff is the session's terminal record |

**No-substitution rule:** a node packet presented as closure for work that requires the full shape triggers an upgrade demand — the agent regenerates in full form before the session is considered closed.

## Full handoff (9 fields)

```
FROM / TO          routing identifiers
SESSION_DATE       YYYY-MM-DD
TASK_ID            short label, used for archive keying
TASK_SUMMARY       2–4 sentences: current state + what remains
COMPLETED_STEPS    specific, not vague
PENDING_STEPS      ordered; dependency chain explicit
CONSTRAINTS_AND_DECISIONS
                   locked decisions — not to be re-litigated without instruction
CRITICAL_CONTEXT   highest-priority field: every numerical value, spec,
                   identifier, parameter the next session must not hallucinate
ARTIFACTS_PRODUCED what was generated; whether attached
+ RESUME_INSTRUCTION  first action for the receiving session
```

## Fast handoff (5 lines)

```
TASK:        one line
STATE:       1–2 lines of current state
NEXT:        single next action
CONSTRAINTS: only non-reversible constraints
```

Upgrade obligation: if the thread becomes external-facing, claim-bearing, or multi-agent, emit the upgrade flag and regenerate in full form before proceeding.

## Node packet (6 fields)

```
---HANDOFF---
SOURCE NODE:        emitting agent / platform
TARGET NODE:        receiving agent / platform
TASK:               one sentence
CONTEXT SUMMARY:    2–5 bullets of relevant state
ARTIFACTS:          files, drafts, citations, candidate patches
OPERATOR DIRECTIVE: explicit instruction or open-ended
---END HANDOFF---
```

Candidate-state providers append a `CANDIDATE-STATE FLAGS:` line marking unverified claims.

## Anti-patterns

**Do not paste raw chat transcripts as handoff context.** Transcripts are large, noisy, and contaminated with platform phrasing. The receiving agent should get synthesized state, not a replay.

**Do not assume the receiving agent remembers anything.** Even where a platform has memory features, treat handoff memory as zero until the block is parsed — platform memory is incomplete and sometimes wrong, which is worse.

**Do not hand off mid-reasoning.** Finish the current chain, log the result, then hand off. A handoff in the middle of an incomplete analysis transfers a degraded state.

**Do not omit numerical values from critical context.** The dominant handoff failure: the receiving session hallucinates a value that was established but not carried forward. Identifiers, parameters, dates, filing numbers — explicit, every time.
