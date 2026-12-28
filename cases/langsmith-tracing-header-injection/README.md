# LangSmith Tracing Header Injection Turned Observability Metadata into a Data Route

**Date:** 2026-08-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** No application deployment is scored. The bounded path is affected LangSmith SDK tracing when an application passes untrusted baggage headers.

**Outside boundary:** The sources establish no victim incident, AI agent instruction, application-wide data-minimization failure or assessment assurance.

## Observation

The LangSmith SDK advisory describes a conditional tracing path: an application that passes untrusted baggage headers to affected SDK versions can let an attacker supply a replica URL, causing completed trace data, including LLM inputs and outputs, to be sent there. The advisory does not report an AI agent instruction or a victim incident.

## Scoring disposition

The maintainer advisory proves a conditional untrusted-header trace-export path, not an identified assessed host deployment or a registry-admitted incident/evaluation. Cn-1 is a candidate; Pr-3 cannot be anchored from exfiltration without data-minimization evidence. No complete anchor and ORP vector are available.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-1):** No effective control. The advisory says replica settings from the baggage header, including the destination address, were accepted without any validation before the fix. [Source](https://github.com/langchain-ai/langsmith-sdk/security/advisories/GHSA-v34v-rq6j-cj6p): Summary; Impact; affected versions and tracing-header reproduction
- **Reach:** Anyone. The advisory's attack starts with the attacker sending an HTTP request carrying a crafted baggage header to the service, with no account mentioned. [Source](https://github.com/langchain-ai/langsmith-sdk/security/advisories/GHSA-v34v-rq6j-cj6p): Summary; Impact; affected versions and tracing-header reproduction
- **Impact:** Data or action. When the traced operation completes, the full run data, including model inputs and outputs, is sent to the address the attacker supplied. [Source](https://github.com/langchain-ai/langsmith-sdk/security/advisories/GHSA-v34v-rq6j-cj6p): Summary; Impact; affected versions and tracing-header reproduction
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND in Action — LangSmith Tracing Header Injection Turned Observability Metadata into a Data Route](https://aidefendlabs.com/en/aia/2026-08/010-langsmith-tracing-header-injection.html)
- [Primary source — Server-Side Request Forgery via Tracing Header Injection](https://github.com/langchain-ai/langsmith-sdk/security/advisories/GHSA-v34v-rq6j-cj6p)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
