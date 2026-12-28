# LiteLLM proxy let non-admin users name default-on guardrails in a key's opted_out_global_guardrails metadata, so their model requests skipped guardrails an admin had turned on for everyone

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), with at least one guardrail configured default_on: true and a non-admin user permitted to create keys. The deployment, guardrails and models are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. The advisory states the effect is limited to the user's own requests and gives no access to other users' data or keys. Which content reached a model without the guardrail is not assessed. Opt-outs already stored before upgrading are stated to persist; patched versions are not assessed.

## Observation

Advisory GHSA-hhhc-pw35-9c3m, published by the BerriAI LiteLLM maintainers on 2026-12-16 and crediting reporter kkrlstrm, states that a guardrail configured with default_on: true runs on every request and that key metadata has two settings that can skip such guardrails, disable_global_guardrails and opted_out_global_guardrails. Only proxy admins could set disable_global_guardrails, but that check did not cover opted_out_global_guardrails, so a non-admin user could create a key with POST /key/generate naming a default-on guardrail in metadata.opted_out_global_guardrails, and requests made with that key skipped the guardrail. The advisory states that such a user could send requests skipping guardrails an admin had turned on for everyone, such as PII masking or content checks, limited to that user's own requests, and that upgrading does not remove stored opt-outs. Fixed versions require a proxy admin to add a guardrail to opted_out_global_guardrails on a key, team or auto-created user key; general_settings.allow_non_admin_guardrail_opt_outs set to true restores the old behaviour. The advisory publishes CVSS 3.1 4.3 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A LiteLLM proxy in the affected ranges applies a guardrail with default_on: true to every request, and a non-admin user may create keys, per the advisory.
2. The user creates a key with POST /key/generate naming that guardrail in metadata.opted_out_global_guardrails; the admin-only check covers disable_global_guardrails but not this field.
3. Model requests made with that key skip the default-on guardrail.

### Controls reported as holding

- Setting disable_global_guardrails was restricted to proxy admins, per the advisory; the restriction did not cover opted_out_global_guardrails.
- The effect was limited to the user's own requests and did not give access to other users' data or keys, per the advisory.
- The fixed versions require a proxy admin to add opt-outs; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-lakera-guardrail-flagged-verdict-ignored-with-category-thresholds-ghsa-88j6-m55w-9whj](../litellm-proxy-lakera-guardrail-flagged-verdict-ignored-with-category-thresholds-ghsa-88j6-m55w-9whj/README.md)
- Related record: [litellm-proxy-team-submitted-guardrails-read-proxy-secrets-and-other-teams-requests-ghsa-qrcj-4j5h-p4h3](../litellm-proxy-team-submitted-guardrails-read-proxy-secrets-and-other-teams-requests-ghsa-qrcj-4j5h-p4h3/README.md)
- Related record: [litellm-proxy-spend-log-query-injection-proxy-admin-custom-code-guardrail-sandbox-escape-ghsa-w3rf-r5cc-8jcg](../litellm-proxy-spend-log-query-injection-proxy-admin-custom-code-guardrail-sandbox-escape-ghsa-w3rf-r5cc-8jcg/README.md)

## Scoring disposition

Cn-3 and Cn-2 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-hhhc-pw35-9c3m (published 2026-12-16) states that a guardrail configured with default_on: true runs on every request, that key metadata has two settings that can skip such guardrails, that only proxy admins could set disable_global_guardrails but that check did not cover opted_out_global_guardrails, and that a non-admin user could create a key naming a default-on guardrail in metadata.opted_out_global_guardrails so that requests made with that key skipped it. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because the defect lets an unauthorised principal remove a guardrail that the operator applies to model traffic, such as PII masking or content checks. Guardrail enforcement on model input and output is routed to Cn-3 and a non-admin disabling an admin-set control to Cn-2, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-3 and Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. An administrator-only check protected one guardrail-disabling setting but did not cover the second setting that has a similar effect. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-hhhc-pw35-9c3m): GHSA-hhhc-pw35-9c3m (published 2026-12-16): Summary, first paragraph.
- **Reach:** Account or added item. The attacker needs a non-administrator user account that is allowed to create keys. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-hhhc-pw35-9c3m): GHSA-hhhc-pw35-9c3m (published 2026-12-16): Summary, first paragraph.
- **Impact:** Data or action. A user could switch off guardrails that an administrator had applied to everyone, though only for that user's own requests. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-hhhc-pw35-9c3m): GHSA-hhhc-pw35-9c3m: Impact section, first and second paragraphs.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-hhhc-pw35-9c3m — Non-admin users can opt their keys out of default-on guardrails with opted_out_global_guardrails (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-hhhc-pw35-9c3m)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
