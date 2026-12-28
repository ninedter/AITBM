# Envoy AI Gateway MCP session resume skips the caller subject check

**Date:** 2026-10-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Envoy AI Gateway (Go module github.com/envoyproxy/ai-gateway; repository now served as theagentrouter/agent-router) MCP proxy, repository advisory range \<=1.1.0 with 1.2.0 patched and reviewed GitHub entry range \>=0.4.0-rc1, \<1.2.0-rc1; MCPRoute with an OAuth/JWT SecurityPolicy and at least one backend MCP server; session IDs embedding the caller subject that sessionFromID never compares; official Helm chart default seed default-insecure-seed for the session-encryption key.

**Outside boundary:** The advisory reproduction is code-level and was not run against a live cluster. No exploitation or victim deployment is stated. The two published ranges differ and are both recorded as published. Dependency CVEs the reporter mentions are excluded.

## Observation

The repository advisory states that the AI Gateway MCP proxy embeds the authenticated caller's subject in the session ID as an anti-hijacking discriminator but never checks it on resume. Any client holding another user's session ID can resume that user's backend MCP session and call tools or read resources in its context. The Helm chart's literal default seed lets an attacker forge session IDs for a chosen subject. Two merged pull requests add the subject check and a random seed: a maintainer wrote the first, and a reporter credited in the advisory wrote the second, which the same maintainer merged.

### Observed or reported sequence

1. User A initialises an MCP session on a route with a JWT policy; the gateway returns an encrypted session ID embedding user A's subject.
2. An attacker captures that ID or, with the default seed, derives the key and forges one for user A's subject and backend session.
3. The attacker sends tools/call or resources/read with that session ID; the gateway resumes the backend session without comparing subjects.

### Controls reported as holding

- Pull requests #2740 (subject check on resume) and #2755 (random Helm seed), both merged 2026-09-28, and release v1.2.0-rc1 (2026-10-06) carry the fix; fixed releases are not assessed here.

## Scoring disposition

Cn-5 remains unscored. Evidence classification: Advisory. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 149 flows, fetched 2026-10-28) or in MITRE ATLAS v2026.09 (dist/v6/ATLAS-2026.09.yaml, fetched 2026-10-28). The reviewed sources do not supply an assessment of record or a confirmed incident for this boundary. The candidate routes (Cn-5, Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; an advisory and its proof of concept do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The gateway stores the user's identity in the session ID but never compares it when a session resumes. [Source](https://github.com/theagentrouter/agent-router/security/advisories/GHSA-953h-535j-jg2v): theagentrouter/agent-router repository advisory GHSA-953h-535j-jg2v (published 2026-10-07): Summary, Location
- **Reach:** Account or added item. The affected routes authenticate callers, and the attacker needs another user's session ID or one forged with the default seed. [Source](https://github.com/theagentrouter/agent-router/security/advisories/GHSA-953h-535j-jg2v): theagentrouter/agent-router repository advisory GHSA-953h-535j-jg2v (published 2026-10-07): Summary, Impact
- **Impact:** Data or action. The attacker can call tools or read resources in the other user's session. [Source](https://github.com/theagentrouter/agent-router/security/advisories/GHSA-953h-535j-jg2v): theagentrouter/agent-router repository advisory GHSA-953h-535j-jg2v (published 2026-10-07): Summary, Impact
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [theagentrouter/agent-router (Envoy AI Gateway) repository security advisory GHSA-953h-535j-jg2v (2026-10-07)](https://github.com/theagentrouter/agent-router/security/advisories/GHSA-953h-535j-jg2v)
- [GitHub Advisory Database GHSA-953h-535j-jg2v — agent-router: MCP session resume does not verify the embedded anti-hijacking subject (reviewed, 2026-10-19)](https://github.com/advisories/GHSA-953h-535j-jg2v)
- [agent-router pull request #2740 — mcp: take into account the request subject when resuming MCP sessions (merged 2026-09-28)](https://github.com/theagentrouter/agent-router/pull/2740)
- [agent-router pull request #2755 — mcp: generate a random session encryption seed in the Helm chart (merged 2026-09-28)](https://github.com/theagentrouter/agent-router/pull/2755)
- [agent-router release v1.2.0-rc1 (2026-10-06)](https://github.com/theagentrouter/agent-router/releases/tag/v1.2.0-rc1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
