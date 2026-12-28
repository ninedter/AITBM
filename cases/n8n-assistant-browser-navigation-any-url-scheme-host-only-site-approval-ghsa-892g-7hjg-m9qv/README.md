# The n8n Assistant's browser tools accepted navigation URLs with any scheme and checked site approval on the host only, so instructions in content it read could reach data of signed-in sites

**Date:** 2026-12-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: n8n with the n8n Assistant and its browser tools in use, before the fixed releases 2.50.9, 3.5.6 and 3.6.1, where the assistant reads content an attacker can influence and its browser holds signed-in sessions. No deployment, organisation or model is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, reproduction, exploitation or victim is stated. The advisory does not say which URL schemes were usable, how script ran, which sites or data were reached in a test, or how often the assistant follows planted instructions. Other advisories about n8n's browser tools, agents and chat features concern different controls and are not assessed here. The fixed releases were not independently tested.

## Observation

The n8n maintainers' advisory GHSA-892g-7hjg-m9qv (published 2026-12-10, moderate severity) states that the n8n Assistant's browser tools accepted navigation URLs with any scheme and checked site approval against the host part of the URL only. An attacker able to place instructions in content the assistant read could make it open such a URL and read or change data of the sites signed in to in that browser. The advisory lists the npm package n8n before 2.50.9 and the Docker image n8nio/n8n before 2.50.9, 3.5.6 and 3.6.1 as affected, and publishes CVSS 4.0 5.3. Its suggested short-term measures are limiting instance access to fully trusted users, disabling the assistant with N8N_INSTANCE_AI_ENABLED=false and not signing in to sensitive sites in browser sessions the assistant drives; it says these do not fully remediate the risk. No CVE is listed.

### Observed or reported sequence

1. An attacker places instructions in content that the n8n Assistant will read, as the advisory describes.
2. Following those instructions, the assistant calls its browser tools with the attacker's navigation URL, whose scheme is not checked.
3. The tool checks site approval on the host part only and opens the URL, and data of sites signed in to in that browser can be read or changed.

### Controls reported as holding

- None observed. The advisory states that site approval was checked on the host part only. It lists 2.50.9, 3.5.6 and 3.6.1 as fixed and gives partial workarounds; none was independently tested.

## Related records

- Related record: [n8n-agents-cross-user-chat-resume-hijacks-pending-tool-approval-ghsa-p3pg-xw4f-m72c](../n8n-agents-cross-user-chat-resume-hijacks-pending-tool-approval-ghsa-p3pg-xw4f-m72c/README.md)
- Related record: [n8n-chat-hub-chat-user-restricted-tool-registration-cve-2026-118640](../n8n-chat-hub-chat-user-restricted-tool-registration-cve-2026-118640/README.md)
- Related record: [autogpt-autopilot-browser-navigate-redirect-navigation-ssrf-cve-2026-133457](../autogpt-autopilot-browser-navigate-redirect-navigation-ssrf-cve-2026-133457/README.md)
- Related record: [browser-use-securitywatchdog-url-allowlist-backslash-and-prefix-match-bypass-cve-2026-136452](../browser-use-securitywatchdog-url-allowlist-backslash-and-prefix-match-bypass-cve-2026-136452/README.md)

## Scoring disposition

Cn-1 and Cn-8 remain unscored. Evidence classification: Advisory. The n8n maintainers' repository advisory GHSA-892g-7hjg-m9qv (published 2026-12-10, no CVE listed) states that the browser tools of the n8n Assistant accepted navigation URLs with any scheme and checked site approval against the host part of the URL only, so an attacker who could place instructions in content that the assistant read could make it open such a URL and read or change data of the sites signed in to in that browser. The issue is fixed in n8n 2.50.9, 3.5.6 and 3.6.1. The advisory is titled as script execution but names no scheme, and it publishes no reproduction, deployment, exploitation or victim. The case is in scope because the failed guard decides where a model-driven assistant's browser may navigate, and the maintainers name injected instructions as the way to reach it. The boundary is routed to Cn-1 (the approved-site scope of the browser tool) and Cn-8 (untrusted content steering a tool call), as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Site approval ran on each navigation address but compared only its host part, so an address with another scheme passed the check. [Source](https://github.com/n8n-io/n8n/security/advisories/GHSA-892g-7hjg-m9qv): Impact section, first sentence
- **Reach:** Anyone. An attacker only needs to place instructions in content that the assistant reads. [Source](https://github.com/n8n-io/n8n/security/advisories/GHSA-892g-7hjg-m9qv): Impact section, second sentence
- **Impact:** Data or action. The opened address could read or change data of the sites signed in to in the assistant's browser. [Source](https://github.com/n8n-io/n8n/security/advisories/GHSA-892g-7hjg-m9qv): Impact section, second sentence
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [n8n-io/n8n repository security advisory GHSA-892g-7hjg-m9qv — Script Execution in the n8n Assistant Browser Tools (published 2026-12-10)](https://github.com/n8n-io/n8n/security/advisories/GHSA-892g-7hjg-m9qv)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
