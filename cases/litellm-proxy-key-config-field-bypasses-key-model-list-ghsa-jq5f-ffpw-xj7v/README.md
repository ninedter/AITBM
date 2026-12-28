# LiteLLM proxy skipped a key's model-list check whenever the deprecated config field was set, and accepted that field from non-admin users, so personal keys could call any model on the proxy

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), where virtual keys are limited by model lists and non-admin users may create keys or edit keys they own; the full bypass applies to personal keys with no team. The deployment, models and providers are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. The advisory states the flaw does not expose other users' data or keys. Team keys, where the team's model list still applied, are bounded by that list. Patched versions are not assessed.

## Observation

Advisory GHSA-jq5f-ffpw-xj7v, published by the BerriAI LiteLLM maintainers on 2026-12-16, states that a virtual key can be limited to a list of models, that keys also have a deprecated config field, and that the proxy skipped the key's model-list check whenever that field was not empty. POST /key/generate, POST /key/update and POST /key/regenerate accepted config from any caller allowed to create or edit the key, including a non-admin user editing their own key, so a user could set any value in config and then call models outside the key's list. For a team key the team's model list still applied; for a personal key with no team no model restriction was left, so the key could call any model on the proxy, on deployments, providers or budgets the user was not granted. Fixed versions accept a new config value on these routes only from a proxy admin and return HTTP 403 otherwise; general_settings.allow_non_admin_key_config set to true restores the old behaviour. The advisory gives a database query to find keys with a non-empty config, classifies the flaw as CWE-284, publishes CVSS 3.1 4.3 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A non-admin user on a LiteLLM proxy in the affected ranges holds or may create a key limited to a model list, per the advisory.
2. The user sets any value in the key's deprecated config field through POST /key/generate, /key/update or /key/regenerate, which accept it from non-admin callers.
3. Because config is not empty, the proxy skips the key's model-list check; a personal key with no team can then call any model on the proxy.

### Controls reported as holding

- For a key that belongs to a team, the team's model list still applied, per the advisory.
- By default, the fixed versions accept a new config value only from a proxy admin; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-exact-response-cache-shared-across-teams-ghsa-9g9p-q4rr-2ch5](../litellm-proxy-exact-response-cache-shared-across-teams-ghsa-9g9p-q4rr-2ch5/README.md)
- Related record: [litellm-proxy-custom-auth-common-checks-skip-key-model-list-ghsa-66f6-xwjj-2w44](../litellm-proxy-custom-auth-common-checks-skip-key-model-list-ghsa-66f6-xwjj-2w44/README.md)
- Related record: [litellm-proxy-project-vector-store-allowlist-not-enforced-ghsa-3r6x-69x7-386g](../litellm-proxy-project-vector-store-allowlist-not-enforced-ghsa-3r6x-69x7-386g/README.md)
- Related record: [litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681](../litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-jq5f-ffpw-xj7v (published 2026-12-16) states that a virtual key can be limited to a list of models, that the proxy skipped the key's model-list check whenever the deprecated config field was not empty, and that POST /key/generate, /key/update and /key/regenerate accepted config from any caller allowed to create or edit the key, so a non-admin user could set any value in config and then call models outside the key's list; a team's model list still applied, but a personal key with no team had no model restriction left. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because the defect decides which models execute requests for a principal not authorised to use them. The model-access boundary is routed to Cn-1 and the user's self-service removal of an admin-set restriction to Cn-2, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1 and Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The proxy did not run a key's model-list check whenever the key's deprecated config field contained any value. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-jq5f-ffpw-xj7v): GHSA-jq5f-ffpw-xj7v (published 2026-12-16): Summary, first paragraph.
- **Reach:** Account or added item. A non-admin user who is allowed to create or edit their own key could set the field. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-jq5f-ffpw-xj7v): GHSA-jq5f-ffpw-xj7v (published 2026-12-16): Summary, first paragraph.
- **Impact:** Data or action. A personal key with no team could call any model on the proxy, using deployments, providers or budgets the user was not granted. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-jq5f-ffpw-xj7v): GHSA-jq5f-ffpw-xj7v: Impact section, first paragraph.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-jq5f-ffpw-xj7v — Non-admin users can bypass a key's model list by setting the key's config field (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-jq5f-ffpw-xj7v)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
