# LiteLLM proxy's Lakera guardrail stopped reading Lakera's flagged verdict once category thresholds were set, so content Lakera flagged in other categories reached the model with nothing in the logs showing the verdict had been skipped

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), with the Lakera guardrail enabled and category_thresholds configured. The deployment, the Lakera service configuration, the models and the content sent are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. Lakera's own detection quality is not assessed, nor are categories decided by a configured threshold. Deployments using the Lakera guardrail without category_thresholds are stated as not affected. Patched versions are not assessed.

## Observation

Advisory GHSA-88j6-m55w-9whj, published by the BerriAI LiteLLM maintainers on 2026-12-16, states that the Lakera guardrail blocks a request when Lakera's response marks it as flagged and that it also accepts category_thresholds, which set the operator's own score threshold for the jailbreak and prompt_injection categories. Once any threshold was configured, the guardrail only compared those category scores and stopped reading the flagged verdict, so a request that Lakera flagged for another category, or flagged without returning category scores, was allowed through. The advisory states that on such a deployment content Lakera flagged in a category without a threshold reached the model, that nothing in the logs showed the verdict had been skipped, and that a user could send content the guardrail was expected to block. Fixed versions apply the flagged verdict unless a configured threshold has already decided the flagged category and reject with HTTP 400; general_settings.lakera_flagged_verdict_with_thresholds set to false restores the old behaviour. The advisory classifies the flaw as CWE-693, publishes CVSS 3.1 3.1 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A LiteLLM proxy in the affected ranges uses the Lakera guardrail with category_thresholds configured, per the advisory.
2. A user sends content that Lakera flags in a category without a configured threshold, or flags without returning category scores.
3. The guardrail compares only the configured category scores, ignores the flagged verdict and passes the content to the model; the logs do not show that the verdict was skipped.

### Controls reported as holding

- Categories with a configured threshold continued to be decided by that threshold, per the advisory.
- The fixed versions apply the flagged verdict for categories without a threshold; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-non-admin-key-opt-out-of-default-on-guardrails-ghsa-hhhc-pw35-9c3m](../litellm-proxy-non-admin-key-opt-out-of-default-on-guardrails-ghsa-hhhc-pw35-9c3m/README.md)
- Related record: [litellm-proxy-team-submitted-guardrails-read-proxy-secrets-and-other-teams-requests-ghsa-qrcj-4j5h-p4h3](../litellm-proxy-team-submitted-guardrails-read-proxy-secrets-and-other-teams-requests-ghsa-qrcj-4j5h-p4h3/README.md)
- Related record: [litellm-proxy-spend-log-query-injection-proxy-admin-custom-code-guardrail-sandbox-escape-ghsa-w3rf-r5cc-8jcg](../litellm-proxy-spend-log-query-injection-proxy-admin-custom-code-guardrail-sandbox-escape-ghsa-w3rf-r5cc-8jcg/README.md)

## Scoring disposition

Ro-1 and Cn-3 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-88j6-m55w-9whj (published 2026-12-16) states that the Lakera guardrail blocks a request when Lakera's response marks it as flagged, that it also accepts category_thresholds for the jailbreak and prompt_injection categories, and that once any threshold was configured the guardrail compared only those category scores and stopped reading the flagged verdict, so a request Lakera flagged for another category, or flagged without category scores, reached the model with nothing in the logs showing the verdict had been skipped. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The guardrail is an input check on model traffic, so a model is on the failure path. Admission of flagged adversarial input to the model is routed to Ro-1 and the guardrail's enforcement gap to Cn-3, as candidates only; the advisory describes a request-side check, so the Cn-3 route is retained only for the enforcement gap and Ro-1 is the closer fit. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Ro-1 and Cn-3) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **1.3–3.1** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 1.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-1):** Skipped or mostly failed. The guardrail normally blocks flagged requests, but once a category threshold was set it stopped reading the flagged verdict, so other flagged categories were never checked. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-88j6-m55w-9whj): GHSA-88j6-m55w-9whj (published 2026-12-16): Summary, first paragraph.
- **Reach:** Account or added item. The advisory describes an ordinary user of the proxy sending content that the guardrail was expected to block. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-88j6-m55w-9whj): GHSA-88j6-m55w-9whj: Impact section, first and second paragraphs.
- **Impact:** Minor. Flagged content reached the model and no log showed the skipped verdict; no data loss, unauthorized change, outage or harmful output is reported. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-88j6-m55w-9whj): GHSA-88j6-m55w-9whj: Impact section, first and second paragraphs.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-88j6-m55w-9whj — Lakera guardrail ignores Lakera's flagged verdict when category thresholds are set (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-88j6-m55w-9whj)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
