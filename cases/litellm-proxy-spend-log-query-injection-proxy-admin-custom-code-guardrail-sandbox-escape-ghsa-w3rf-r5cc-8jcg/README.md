# LiteLLM proxy wrote unchecked request fields into spend-log database queries, letting any virtual key, and through a failed-authentication path any caller, create a proxy_admin, whose custom_code guardrail could then escape its sandbox and run commands in the container

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.33 (patched 1.108.33), 1.109.0 before 1.112.9 (patched 1.112.9), 1.113.0 before 1.113.7 (patched 1.113.7) and 1.114.0 before 1.114.1 (patched 1.114.1) (authenticated path), and below 1.108.21 or 1.109.0 before 1.111.1 for the unauthenticated path, with a database configured, spend or error logging left at the default and the custom_code guardrail available to a proxy_admin. The deployment, models and providers are not identified.

**Outside boundary:** These are maintainer repository advisories describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. The advisory states access stays within the LiteLLM container; host escape is not described. Proxies with spend and error logs disabled remove the injection path and are not assessed. The earlier /guardrails/test_custom_code sandbox escape is a separate event recorded under the LiteLLM control-plane record. Patched versions and private registry images with the fix are not assessed.

## Observation

Advisory GHSA-w3rf-r5cc-8jcg, published by the BerriAI LiteLLM maintainers on 2026-12-18 and crediting reporter paulm-ant, states that a caller who holds any valid virtual key could escalate to proxy_admin and from there run code inside the LiteLLM container on any proxy with a database configured. First, the proxy wrote some request fields into its spend logs without checking their types, and a crafted value in one of those fields could change the database query, letting the caller create a proxy_admin user and a virtual key for it. Second, a proxy_admin could create a custom_code guardrail whose code escaped the sandbox it runs in and executed commands as the proxy process, exposing the master key, salt key, database URL and provider credentials in its environment; the access stays within the LiteLLM container. Fixed versions keep spend-log values to their declared column types and pass only plain values to custom_code guardrail code. The workaround is disable_spend_logs and disable_error_logs under general_settings, and avoiding the custom_code guardrail. Advisory GHSA-pr9m-xfj5-j534, published the same day, states it covers the unauthenticated path to the same issue through a request that failed authentication, closed separately and earlier. The advisory states the issue was under a two-week embargo during which the fix was available only in images from the maintainers' private registry, and that deployments running v1.108.23-lts-enterprise.1, v1.112.1-enterprise.1 or a later private registry image already have the fix. The authenticated advisory classifies the flaw as CWE-502 and CWE-943 with CVSS 3.1 8.8 and lists affected below 1.108.33, 1.109.0 to before 1.112.9, 1.113.0 to before 1.113.7 and 1.114.0 to before 1.114.1; patched 1.108.33, 1.112.9, 1.113.7 and 1.114.1; the unauthenticated advisory lists CWE-288 and CWE-943, CVSS 3.1 9.8, affected below 1.108.21 and 1.109.0 to before 1.111.1, patched 1.108.21 and 1.111.1.

### Observed or reported sequence

1. A caller with any valid virtual key, or on affected earlier versions a caller whose request failed authentication, sends a request whose fields the proxy writes into its spend logs without type checks, per the advisories.
2. A crafted value changes the database query and creates a proxy_admin user and a virtual key for it.
3. As proxy_admin, the caller creates a custom_code guardrail whose code escapes its sandbox and runs commands as the proxy process, exposing the master key, salt key, database URL and provider credentials in its environment.

### Controls reported as holding

- The access stays within the LiteLLM container, per the advisory.
- Disabling spend and error logs removes the write path the escalation starts from, per the advisory's workaround; it is a configuration option, not an observed held control.
- The fixed versions constrain spend-log types and pass only plain values to custom_code guardrail code; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-non-admin-key-opt-out-of-default-on-guardrails-ghsa-hhhc-pw35-9c3m](../litellm-proxy-non-admin-key-opt-out-of-default-on-guardrails-ghsa-hhhc-pw35-9c3m/README.md)
- Related record: [litellm-proxy-lakera-guardrail-flagged-verdict-ignored-with-category-thresholds-ghsa-88j6-m55w-9whj](../litellm-proxy-lakera-guardrail-flagged-verdict-ignored-with-category-thresholds-ghsa-88j6-m55w-9whj/README.md)
- Related record: [litellm-proxy-team-submitted-guardrails-read-proxy-secrets-and-other-teams-requests-ghsa-qrcj-4j5h-p4h3](../litellm-proxy-team-submitted-guardrails-read-proxy-secrets-and-other-teams-requests-ghsa-qrcj-4j5h-p4h3/README.md)
- Related record: [litellm-control-plane-active-exploitation](../litellm-control-plane-active-exploitation/README.md)
- Related record: [litellm-salt-key-proxy-admin-escalation-cve-2026-114612](../litellm-salt-key-proxy-admin-escalation-cve-2026-114612/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-w3rf-r5cc-8jcg (published 2026-12-18) states that a caller holding any valid virtual key could escalate to proxy_admin and run code inside the LiteLLM container on any proxy with a database configured: the proxy wrote some request fields into its spend logs without checking their types, so a crafted value could change the database query and create a proxy_admin user and key, and a proxy_admin could then create a custom_code guardrail whose code escaped its sandbox and executed commands as the proxy process. The companion advisory GHSA-pr9m-xfj5-j534 (published 2026-12-18) states that it is not a separate vulnerability but the unauthenticated path to the same issue, reachable by a request that failed authentication, closed separately and earlier. The advisory states the issue was under a two-week embargo during which the fix was available only in images from the maintainers' private registry, and that deployments running v1.108.23-lts-enterprise.1, v1.112.1-enterprise.1 or a later private registry image already have the fix. The advisories publish no reproduction output, deployment observation, exploitation or victim, and list no CVE identifier as of 2026-12-19. The record is admitted because the advisory names a second, separately fixed defect in an AI-control component: code supplied for a custom_code guardrail escaped the sandbox the guardrail runs in (CWE-502; fixed versions pass only plain values to that code). The advisory does not state that model traffic triggers the escape. This follows the library precedent of the LiteLLM control-plane record (the /guardrails/test_custom_code sandbox escape); the spend-log injection is recorded as the escalation that reaches it and is not a separate record. The escalation to proxy_admin is routed to Cn-2 and the guardrail-code sandbox to Cn-1, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); the SecureFlow flow aidefend-research-sf0007-litellm-guardrail-tester-root-rce concerns an earlier sandbox escape through the /guardrails/test_custom_code endpoint (CVE-2026-40217) and is a related, not an exact, case; that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-2 and Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.3–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The proxy put some request fields into its spend-log database queries without checking their types, which let a crafted value create an administrator. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg): GHSA-w3rf-r5cc-8jcg (published 2026-12-18): Summary, first and second paragraphs.
- **Reach:** Anyone. The companion advisory says the same issue could be reached with no credentials, through a request that failed authentication. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534): GHSA-pr9m-xfj5-j534 (published 2026-12-18): Summary.
- **Impact:** Full control. The caller could run commands as the proxy process, exposing the master key, database URL and provider credentials. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg): GHSA-w3rf-r5cc-8jcg: Impact section.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-w3rf-r5cc-8jcg — Authenticated spend-log query injection yields proxy_admin, and a custom_code guardrail escapes its sandbox to the container (published 2026-12-18)](https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg)
- [BerriAI/litellm repository security advisory GHSA-pr9m-xfj5-j534 — Unauthenticated proxy_admin takeover via failed-authentication spend-log query injection (published 2026-12-18)](https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
