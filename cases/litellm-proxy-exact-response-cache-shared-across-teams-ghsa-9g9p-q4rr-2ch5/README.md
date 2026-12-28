# LiteLLM proxy's exact response cache keyed entries only on the request, so a caller on another key, team or organization sending an identical request received the model response generated for the first caller

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), with response caching enabled using the exact cache and one cache shared between callers who should be kept apart. The deployment, cache backend, models and callers are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. The semantic cache, which the advisory states already scoped entries to the caller, is covered by the separate CVE-2026-89032 record. Deployments without response caching, or with separate caches per group, are stated as not affected. Patched versions are not assessed.

## Observation

Advisory GHSA-9g9p-q4rr-2ch5, published by the BerriAI LiteLLM maintainers on 2026-12-16 and crediting reporter davidbors-snyk, states that when response caching is enabled the proxy stores each response under a cache key built from the request, and that for the exact cache the key did not include who made the request, so two callers with different keys, teams or organizations who sent the same request shared one cache entry and the second caller received the response generated for the first. The semantic cache already scoped its entries to the caller. The advisory states that a user with a valid key could receive a response generated for another key, team or organization by sending an identical request, which can disclose another caller's model output and return an answer produced under a different caller's context. Fixed versions scope exact cache entries to the caller's team by default through cache_params.exact_cache_scope (team, key or shared; shared restores the old behaviour). The advisory publishes CVSS 3.1 4.2 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A LiteLLM proxy in the affected ranges has exact response caching enabled with one cache shared across keys, teams or organizations, per the advisory.
2. One caller sends a request and the model's response is cached under a key built only from the request content and parameters.
3. A caller on another key, team or organization sends an identical request and receives the cached response generated for the first caller.

### Controls reported as holding

- The semantic cache already scoped its entries to the caller, per the advisory; this did not apply to the exact cache.
- The fixed versions scope exact cache entries to the caller's team by default; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v](../litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v/README.md)
- Related record: [litellm-proxy-custom-auth-common-checks-skip-key-model-list-ghsa-66f6-xwjj-2w44](../litellm-proxy-custom-auth-common-checks-skip-key-model-list-ghsa-66f6-xwjj-2w44/README.md)
- Related record: [litellm-proxy-project-vector-store-allowlist-not-enforced-ghsa-3r6x-69x7-386g](../litellm-proxy-project-vector-store-allowlist-not-enforced-ghsa-3r6x-69x7-386g/README.md)
- Related record: [litellm-semantic-cache-cross-key-isolation-failure-cve-2026-89032](../litellm-semantic-cache-cross-key-isolation-failure-cve-2026-89032/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-9g9p-q4rr-2ch5 (published 2026-12-16) states that with response caching enabled the proxy stores each response under a cache key built from the request, such as the model, the messages and other parameters, that for the exact cache this key did not include who made the request, and that two callers with different keys, teams or organizations sending the same request therefore shared one entry, the second receiving the response generated for the first; the semantic cache already scoped entries to the caller. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because model output generated for one principal is returned to another. The cross-tenant cache boundary is routed to Cn-1, as a candidate only, following the scored precedent for the semantic-cache isolation failure. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The semantic cache kept entries separate by caller, but the exact cache key did not include who made the request. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-9g9p-q4rr-2ch5): GHSA-9g9p-q4rr-2ch5 (published 2026-12-16): Summary, first paragraph
- **Reach:** Account or added item. The attacker needs a valid API key and must send a request identical to the first one. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-9g9p-q4rr-2ch5): GHSA-9g9p-q4rr-2ch5: Impact section, first and second paragraphs
- **Impact:** Data or action. A user could receive a model response that was generated for another key, team or organization. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-9g9p-q4rr-2ch5): GHSA-9g9p-q4rr-2ch5: Impact section, first and second paragraphs
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-9g9p-q4rr-2ch5 — Exact response cache returns cached responses to callers on other teams (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-9g9p-q4rr-2ch5)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
