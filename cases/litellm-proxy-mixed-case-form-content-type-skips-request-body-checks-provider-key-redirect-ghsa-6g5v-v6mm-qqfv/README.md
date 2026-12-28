# LiteLLM proxy read a request with a mixed-case form Content-Type as empty when checking it but as JSON when running it, so any virtual key could send a model request, with the provider's API key, to an address of its choosing and read the proxy's secrets

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: BerriAI LiteLLM proxy (pip package litellm) before 1.108.33, 1.109.0 to before 1.112.9, 1.113.0 to before 1.113.7 and 1.114.0 to before 1.114.1, on routes whose handler reads the request body again, reached by a caller holding any valid virtual key. The advisory states that private registry images v1.108.23-lts-enterprise.1, v1.112.1-enterprise.1 and later already have the fix. No deployment, model or provider is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, reproduction run, exploitation or victim is stated. The advisory does not list the affected routes, name the request fields that steer the provider request or the environment read, or say whether the key's model restriction itself was skipped. The master key giving full administrative access is a stated consequence, not an observed takeover. The Azure credential-parameter flaw, the shared-deployment flaw, the request-body callback flaw and the spend-log injection advisory published the same day are separate records. The fixed releases were not independently tested.

## Observation

The BerriAI/litellm repository security advisory GHSA-6g5v-v6mm-qqfv (published 2026-12-18, severity critical, CWE-436) states that the LiteLLM proxy reads each request body twice: at authentication, to apply the key's restrictions and the request-body checks, and again in the route handler. The two reads treated the Content-Type header differently. When a form content type was written in mixed case, authentication read the body as empty and the route handler read the same body as JSON, so the checks that reject fields a caller is not allowed to set ran against an empty body and the handler then used those fields. Only routes whose handler reads the body again were affected. The advisory states that a caller with any valid virtual key, including a key limited to a single model, could have the proxy send a provider request to an address of the caller's choosing with the provider API key configured for the model, and so receive that key; could point the same request at internal hosts that only the proxy can reach; and could read the proxy's environment variables, including the master key, the database URL and cloud credentials. The master key gives full administrative access. Authentication now reads the body the way the handler does; setting general_settings.parse_request_body_like_route to false restores the old behaviour and reintroduces the issue. The maintainers list 1.108.33, 1.112.9, 1.113.7 and 1.114.1 as patched, state that during a two-week embargo the fix was available only in private registry images, and suggest rejecting requests whose Content-Type media type is not lowercase at a reverse proxy as a workaround. No CVE is listed.

### Observed or reported sequence

1. A caller with any valid virtual key sends a request to an affected route with a form Content-Type written in mixed case and a JSON body.
2. At authentication the proxy reads the body as empty, so the checks that reject disallowed fields find nothing to reject.
3. The route handler reads the same body as JSON and uses the fields: the provider request goes to an address the caller chose, carrying the provider API key configured for the model, or proxy environment variables are read, per the advisory.

### Controls reported as holding

- None observed. The advisory states that only routes whose handler reads the body again were affected; it lists fixed versions and a reverse-proxy workaround, none of which was independently tested.

## Related records

- Related record: [litellm-azure-entra-credential-override-secret-exfiltration-ghsa-2rwg-2wh4-7c4f](../litellm-azure-entra-credential-override-secret-exfiltration-ghsa-2rwg-2wh4-7c4f/README.md)
- Related record: [litellm-proxy-client-side-api-base-persistent-shared-deployment-poisoning-cve-2026-147680](../litellm-proxy-client-side-api-base-persistent-shared-deployment-poisoning-cve-2026-147680/README.md)
- Related record: [litellm-proxy-request-body-callbacks-global-callback-injection-cve-2026-135287](../litellm-proxy-request-body-callbacks-global-callback-injection-cve-2026-135287/README.md)
- Related record: [litellm-proxy-spend-log-query-injection-proxy-admin-custom-code-guardrail-sandbox-escape-ghsa-w3rf-r5cc-8jcg](../litellm-proxy-spend-log-query-injection-proxy-admin-custom-code-guardrail-sandbox-escape-ghsa-w3rf-r5cc-8jcg/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The BerriAI LiteLLM maintainers' repository advisory GHSA-6g5v-v6mm-qqfv (published 2026-12-18, severity critical, no CVE listed) states that the proxy reads a request body twice, once at authentication to apply the key's restrictions and the request-body checks and again in the route handler, and that for a form content type written in mixed case the first read saw an empty body while the second read the same body as JSON. The checks that reject fields a caller may not set therefore ran against an empty body, and the handler then used the fields. The advisory states that a caller with any valid virtual key, including one limited to a single model, could have the proxy send a provider request to an address of the caller's choosing with the provider API key configured for the model, and could read the proxy process's environment variables, including the master key. The case is in scope because the bypassed checks decide how a caller may direct a model invocation, including where it is sent and which credential it carries; the environment-variable read is recorded as a further impact and would not bring the case into scope by itself. The boundary is routed to Cn-1 (request manipulation that exceeds the key's scope) and Cn-2 (bypass of the checks applied at authentication, with master-key access as the stated consequence), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; SecureFlow SF-0088 concerns a different LiteLLM request-body flaw. That search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.7–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. With a mixed-case form content type, the checks on disallowed fields ran against an empty body while the route handler used the real body as JSON. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv): Summary, first paragraph
- **Reach:** Account or added item. The caller needs any valid virtual key, including one limited to a single model. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv): Impact, opening sentence
- **Impact:** Full control. The caller could read the proxy's master key, which the maintainers say gives full administrator access to the proxy. [Source](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv): Impact, both list items
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [BerriAI/litellm repository security advisory GHSA-6g5v-v6mm-qqfv — Mixed-case form Content-Type header lets any virtual key bypass request body checks and read the proxy's credentials (published 2026-12-18)](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
