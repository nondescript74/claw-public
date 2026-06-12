# Evidence-Bound Assertion

**Status:** Normative. Overrides model preference, model identity, model confidence, and tolerance for confident prose.
**Forcing incident:** 2026-04-23 — see §6.

---

## 1. Rule statement

Any verifier output that asserts:

- a backend host
- a framework
- an authentication state
- a status code
- or a data field

that is **not directly present in reproduced bytes or explicitly observed** is automatically classified as **REJECTED**.

No exceptions for: model confidence level, output verbosity or stylistic authority, model identity, prior session reputation, or operator preference for a given verifier.

REJECTED outputs do not enter the evidence surface and do not promote durable state. They may be logged as an incident if the classification exposed a recurring failure mode.

## 2. Definitions

**Reproduced bytes.** Raw response bytes captured by a black-box request — `curl -sSD -`, packet capture, or an equivalent unprocessed fetch. Bytes must be reproducible by the operator at review time.

**Explicitly observed.** A non-byte artifact whose provenance is recorded: a server log line with timestamp and source, a screenshot with the URL bar visible, a DNS record returned by `dig`, a TLS cert chain from `openssl s_client`. Model-summarized text is not "explicitly observed."

**Assertion.** A sentence, table cell, or classification label that names a specific backend host, framework, auth state, status code, or data field.

**Verifier.** Any agent — human or model — producing a classification block (VERIFIED / VIOLATED / UI-API DRIFT / STALE CONFIG / REJECTED / NOT TESTED / NOT VERIFIED).

## 3. Auto-rejection triggers (non-exhaustive)

| Pattern | Why it rejects |
|---|---|
| Naming a framework ("this is a Next.js page") without framework-identifying bytes (build manifest, `__NEXT_DATA__`, header, chunk-hash filename) in the captured body or headers | Framework asserted without artifact |
| Naming a backend host ("backed by X", "proxied through Y") without that host in captured bytes, DNS records, or TLS SAN | Backend topology asserted without artifact |
| Stating "authenticated"/"unauthenticated" without a captured `Authorization`, `Set-Cookie`, `WWW-Authenticate`, or 401/403 response | Auth state asserted without artifact |
| Stating an HTTP status code when the fetcher did not expose the status line | Status asserted without artifact |
| Listing a JSON key, HTML tag, or header not present in the captured body excerpt | Data field asserted without artifact |
| Inferring one endpoint's behavior from another endpoint's response | Cross-endpoint inference without per-endpoint bytes |
| Restating summarizer output as though it were raw bytes | Summary-as-evidence substitution |

The table is illustrative. The rule is categorical; new trigger patterns do not require amendment to be in force.

## 4. Verifier selection discipline

Verifier selection is **evidence-based, not identity-based**. Models are evaluated per session, against the artifacts they actually produced in that session. Prior designations ("primary," "secondary," "excluded") are indicative, not binding. A primary verifier that violates this rule in a session is demoted for that session regardless of standing; an excluded model re-enters any future session by producing compliant output. Exclusions are posture-dependent, not permanent.

The interpreting model — however good — is the **primary interpreter of reproduced bytes, not the primary truth source**. Truth resides in the bytes and the artifacts. The model's restatement is a convenience view, overridable by re-capture at any time. A model classifying without bytes must emit NOT VERIFIED — not VERIFIED, and not invented details to close the finding.

## 5. Enforcement flow

1. Verifier produces a classification block.
2. Arbitrator scans every assertion against §2.
3. Every assertion must trace to a captured byte range or named artifact. Tracing by hostname alone is insufficient; the artifact must contain the claimed element.
4. Unsupported assertions are struck and the parent classification downgraded to REJECTED. **Partial credit is not available** — one unsupported assertion of the covered types rejects the block in whole.
5. A re-run is a new classification event; prior output does not partially transfer.

## 6. Provenance

Formalized from an operator directive of 2026-04-23, following a three-way verifier comparison on the same production endpoint: one model refused to overreach on summarizer-only bytes (compliant); one produced compliant but lower-coverage output; one fabricated framework and backend details directly contradicted by the curl evidence sitting in the same session.

The rule exists to make that class of failure **structurally rejectable rather than reputationally rejectable**. You do not blacklist the model. You reject the unsupported assertion — every time, from every model, including the ones you trust.

## 7. Extension observed in practice

The same rule generalizes beyond web verification wherever an assertion has a retrievable ground truth. In patent prosecution, filing status, application numbers, filing dates, and "on file" claims are evidence-bound assertions: they trace to receipts and notices as retrievable artifacts — never to memory, internal labels (which collide), or prior-session narration. "The drawings are on file" is REJECTED unless the acknowledgement receipt exists as an artifact.
