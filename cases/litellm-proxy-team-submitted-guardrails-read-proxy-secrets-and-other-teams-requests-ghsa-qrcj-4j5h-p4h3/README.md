# LiteLLM proxy resolved os.environ references in approved team-submitted guardrails from its own environment and ran default-on team guardrails on every team's requests, sending the master key and other teams' messages to the submitting team's callback

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy below 1.108.32 (patched 1.108.32), 1.109.0 before 1.112.8 (patched 1.112.8), 1.113.0rc1 before 1.113.6 (patched 1.113.6) and 1.114.0.dev1 before 1.114.0 (patched 1.114.0), shared by several teams, where a team submits a guardrail through POST /guardrails/register and a proxy admin approves it. The deployment, teams, guardrail services and models are not identified.

**Outside boundary:** This is a maintainer repository advisory describing the mechanism and the fix; no reproduction output, deployment, exploitation or victim is stated, and no CVE identifier is listed as of 2026-12-19. The attack requires a proxy admin's approval of the submitted guardrail. Guardrails defined in the config file or created by a proxy admin are stated as unchanged and are not assessed. Patched versions are not assessed.

## Observation

Advisory GHSA-qrcj-4j5h-p4h3, published by the BerriAI LiteLLM maintainers on 2026-12-16 and crediting reporter emerzon, states that a team can submit a guardrail with POST /guardrails/register and that it becomes active once a proxy admin approves it. After approval, the proxy resolved os.environ/NAME references in the guardrail's api_key and api_base from its own environment, a lookup meant for operator configuration, so a team could submit a guardrail with api_key set to os.environ/LITELLM_MASTER_KEY and a callback URL it controls and receive the master key on each guardrail call. Separately, a team guardrail submitted with default_on: true ran on every team's requests, and their content was sent to the submitting team's callback. The advisory states that after approval a team member could obtain any secret available to the proxy's secret lookup, gaining full administrative access if that includes the master key, and could read the messages, tool calls and metadata of other teams' requests. Fixed versions keep os.environ/ references in team guardrails as literal text and run them only on the team's own keys; two general_settings flags restore the old behaviour. The advisory classifies the flaw as CWE-201 and CWE-863, publishes CVSS 3.1 8.0 and lists affected below 1.108.32, 1.109.0 to before 1.112.8, 1.113.0rc1 to before 1.113.6 and 1.114.0.dev1 to before 1.114.0; patched 1.108.32, 1.112.8, 1.113.6 and 1.114.0.

### Observed or reported sequence

1. A team member submits a guardrail through POST /guardrails/register with api_key set to os.environ/LITELLM_MASTER_KEY, a callback URL the team controls and, optionally, default_on: true, per the advisory.
2. A proxy admin approves the guardrail; the proxy resolves the os.environ reference from its own environment.
3. On each guardrail call the proxy sends the master key to the team's callback, and with default_on the guardrail runs on every team's requests and sends their messages, tool calls and metadata to the same callback.

### Controls reported as holding

- A submitted team guardrail became active only after a proxy admin approved it, per the advisory; both problems affected guardrails after that approval, so it did not prevent the secret reference or the cross-team scope.
- The fixed versions treat os.environ/ references in team guardrails as literal text and limit them to the team's own keys; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [litellm-proxy-non-admin-key-opt-out-of-default-on-guardrails-ghsa-hhhc-pw35-9c3m](../litellm-proxy-non-admin-key-opt-out-of-default-on-guardrails-ghsa-hhhc-pw35-9c3m/README.md)
- Related record: [litellm-proxy-lakera-guardrail-flagged-verdict-ignored-with-category-thresholds-ghsa-88j6-m55w-9whj](../litellm-proxy-lakera-guardrail-flagged-verdict-ignored-with-category-thresholds-ghsa-88j6-m55w-9whj/README.md)
- Related record: [litellm-proxy-spend-log-query-injection-proxy-admin-custom-code-guardrail-sandbox-escape-ghsa-w3rf-r5cc-8jcg](../litellm-proxy-spend-log-query-injection-proxy-admin-custom-code-guardrail-sandbox-escape-ghsa-w3rf-r5cc-8jcg/README.md)
- Related record: [litellm-proxy-request-body-callbacks-global-callback-injection-cve-2026-135287](../litellm-proxy-request-body-callbacks-global-callback-injection-cve-2026-135287/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-qrcj-4j5h-p4h3 (published 2026-12-16) states that a team can submit a guardrail with POST /guardrails/register that becomes active once a proxy admin approves it, and that after approval the proxy resolved os.environ/NAME references in the guardrail's api_key and api_base from its own environment, so a guardrail with api_key set to os.environ/LITELLM_MASTER_KEY and a team-controlled callback received the master key on each call, and that a team guardrail submitted with default_on: true ran on every team's requests and sent their content to the submitting team's callback. The advisory publishes no reproduction output, deployment observation, exploitation or victim, and lists no CVE identifier as of 2026-12-19. The case is in scope because other teams' messages, tool calls and metadata on their way to a model are delivered to an unauthorised principal through the guardrail layer. The cross-team boundary of the guardrail layer is routed to Cn-1 and the path from a team guardrail to the master key and full administration to Cn-2, as candidates only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-1 and Cn-2) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism without a published reproduction or observed run does not meet that gate, and under the library's scoring rule a mechanism described only by a maintainer carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. Environment secret lookup was meant for operator configuration, but the proxy also applied it to approved guardrails submitted by teams. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-qrcj-4j5h-p4h3): GHSA-qrcj-4j5h-p4h3 (published 2026-12-16): Summary, first, second and third paragraphs.
- **Reach:** Account or added item. A team member submits the guardrail, and a proxy administrator must approve it before it becomes active. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-qrcj-4j5h-p4h3): GHSA-qrcj-4j5h-p4h3: Impact section, first and second paragraphs.
- **Impact:** Full control. Once approved, a team's guardrail could make the proxy send its master key to the team's callback address, and the maintainers state that a team member who gets this key has full administrative access to the proxy. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-qrcj-4j5h-p4h3): GHSA-qrcj-4j5h-p4h3: Summary, second paragraph; Impact, second paragraph.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-qrcj-4j5h-p4h3 — Approved team-submitted guardrails could read proxy secrets and receive other teams' requests (published 2026-12-16)](https://github.com/BerriAI/litellm/security/advisories/GHSA-qrcj-4j5h-p4h3)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
