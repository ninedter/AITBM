# LiteLLM proxy with custom auth and custom_auth_run_common_checks enforced a key's model list only when a second, off-by-default setting was on, so custom-auth keys could call any model

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), using custom auth with general_settings.custom_auth_run_common_checks: true, relying on the models list returned by the custom auth function, and without litellm_settings.enable_post_custom_auth_checks. The deployment, auth function, models and providers are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. Deployments that do not use custom auth, or that enabled enable_post_custom_auth_checks, are stated as not affected. Patched versions are not assessed.

## Observation

Advisory GHSA-66f6-xwjj-2w44, published by the BerriAI LiteLLM maintainers on 2026-12-16, states that with custom auth the supplied function returns a UserAPIKeyAuth object for each request that can carry a models list limiting which models the key may call, and that general_settings.custom_auth_run_common_checks: true is documented as applying the proxy's standard checks to that object, including the model list. In practice the key's model list was only checked when litellm_settings.enable_post_custom_auth_checks was also turned on, which is off by default; without it a custom-auth key could call any model on the proxy, on deployments, providers or budgets the user was not granted. Fixed versions check the key's model list against the requested model and request fallbacks when common checks are on and return HTTP 403 otherwise; general_settings.custom_auth_enforce_key_models set to false restores the old behaviour. The advisory classifies the flaw as CWE-285, CWE-639, CWE-862 and CWE-863, publishes CVSS 3.1 4.3 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A LiteLLM proxy in the affected ranges uses custom auth with custom_auth_run_common_checks: true and relies on the models list returned by the auth function, without enable_post_custom_auth_checks, per the advisory.
2. A user authenticated through custom auth requests a model outside the list their key was given.
3. The proxy does not check the key's model list and runs the request on that model.

### Controls reported as holding

- Turning on litellm_settings.enable_post_custom_auth_checks enforced the key's model list, per the advisory's workaround; it was off by default.
- The fixed versions enforce the list when common checks are on; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-exact-response-cache-shared-across-teams-ghsa-9g9p-q4rr-2ch5](../litellm-proxy-exact-response-cache-shared-across-teams-ghsa-9g9p-q4rr-2ch5/README.md)
- Related record: [litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v](../litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v/README.md)
- Related record: [litellm-proxy-project-vector-store-allowlist-not-enforced-ghsa-3r6x-69x7-386g](../litellm-proxy-project-vector-store-allowlist-not-enforced-ghsa-3r6x-69x7-386g/README.md)
- Related record: [litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681](../litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-66f6-xwjj-2w44 (published 2026-12-16) states that with custom auth the operator's function returns a UserAPIKeyAuth object that can carry a models list, that general_settings.custom_auth_run_common_checks: true is documented as applying the proxy's standard checks, including the model list, and that in practice the key's model list was only checked when litellm_settings.enable_post_custom_auth_checks was also on, which is off by default, so a custom-auth key could call any model on the proxy regardless of its models list. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because the defect decides which models execute requests for a principal not authorised to use them. The model-access boundary is routed to Cn-1, as a candidate only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The documented model-list check ran only when a second setting was on, and that setting is off by default. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-66f6-xwjj-2w44): GHSA-66f6-xwjj-2w44 (published 2026-12-16): Summary, first paragraph.
- **Reach:** Account or added item. The caller must be a user who has authenticated through the proxy's custom auth. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-66f6-xwjj-2w44): GHSA-66f6-xwjj-2w44: Impact section, first and second paragraphs.
- **Impact:** Data or action. Such a user could run requests on models, and possibly providers or budgets, that their key was not granted. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-66f6-xwjj-2w44): GHSA-66f6-xwjj-2w44: Impact section, first and second paragraphs.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-66f6-xwjj-2w44 — Custom auth with custom_auth_run_common_checks does not enforce a key's model list (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-66f6-xwjj-2w44)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
