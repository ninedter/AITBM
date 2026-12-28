# LiteLLM proxy stored project vector-store allowlists but did not load them when authenticating requests, so project keys could query vector stores outside the project's list

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), with object_permission vector-store allowlists set on projects and keys whose own or team permissions allow additional vector stores. The deployment, vector stores, models and data are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. Vector stores that the key and team permissions did not allow stayed out of reach, per the advisory, and are not part of the boundary. Deployments that do not set object_permission on projects are stated as not affected. Patched versions are not assessed.

## Observation

Advisory GHSA-3r6x-69x7-386g, published by the BerriAI LiteLLM maintainers on 2026-12-16 and crediting reporter lullu57, states that /project/new and /project/update accept an object_permission for a project, which can list the vector stores that keys in the project may use. The proxy stored this setting but did not load it when it authenticated a request, and the vector-store access check looked only at the key's and the team's permissions, so the project's list was never applied. The advisory states that a key belonging to a project with a vector-store allowlist could query vector stores outside that list, as long as the key's or team's permissions allowed them, and that stores the key and team permissions did not allow stayed out of reach. Fixed versions also apply the project's object_permission.vector_stores list and return HTTP 401 for a store outside it. The advisory classifies the flaw as CWE-863, publishes CVSS 3.1 3.1 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A LiteLLM proxy in the affected ranges has a project whose object_permission lists the vector stores its keys may use, per the advisory.
2. A key in that project, whose own or team permissions allow other vector stores, queries one of those stores.
3. The access check consults only key and team permissions, not the project's list, and the query is served.

### Controls reported as holding

- Vector stores that the key and team permissions did not allow stayed out of reach, per the advisory.
- The fixed versions apply the project list and return HTTP 401 for stores outside it; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-exact-response-cache-shared-across-teams-ghsa-9g9p-q4rr-2ch5](../litellm-proxy-exact-response-cache-shared-across-teams-ghsa-9g9p-q4rr-2ch5/README.md)
- Related record: [litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v](../litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v/README.md)
- Related record: [litellm-proxy-custom-auth-common-checks-skip-key-model-list-ghsa-66f6-xwjj-2w44](../litellm-proxy-custom-auth-common-checks-skip-key-model-list-ghsa-66f6-xwjj-2w44/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-3r6x-69x7-386g (published 2026-12-16) states that /project/new and /project/update accept an object_permission listing the vector stores keys in the project may use, that the proxy stored this setting but did not load it when authenticating a request, and that the vector-store access check looked only at the key's and team's permissions, so a project key could query vector stores outside the project's list as long as key or team permissions allowed them. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because vector stores supply retrieval content to model requests and the defect lets a principal query stores its project was meant to be kept away from. The retrieval-source boundary is routed to Cn-1, as a candidate only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The project's vector-store list was saved but not loaded at authentication; the access check looked only at key and team permissions. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-3r6x-69x7-386g): GHSA-3r6x-69x7-386g (published 2026-12-16): Summary, first paragraph.
- **Reach:** Account or added item. The caller needs a key that belongs to a project and whose key or team permissions allow the other stores. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-3r6x-69x7-386g): GHSA-3r6x-69x7-386g: Impact section, first paragraph.
- **Impact:** Data or action. A project key could query vector stores outside the project's allowed list. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-3r6x-69x7-386g): GHSA-3r6x-69x7-386g: Impact section, first paragraph.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-3r6x-69x7-386g — Project vector store allowlists are accepted but not enforced on requests (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-3r6x-69x7-386g)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
