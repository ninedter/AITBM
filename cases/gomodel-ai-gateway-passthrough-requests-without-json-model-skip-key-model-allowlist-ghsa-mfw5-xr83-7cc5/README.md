# GoModel AI gateway checked a key's model allowlist on passthrough routes only when the JSON body named a model, so a restricted key could reach other providers with the gateway's own credentials

**Date:** 2026-12-01

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a self-hosted GoModel AI gateway (Go module github.com/enterpilot/gomodel), v0.1.105 and earlier, with passthrough routes enabled (the default) and managed keys limited by a model allowlist. The caller holds one such key. Reaching another provider also needs that provider to be enabled for passthrough on the gateway. The deployment, models and tenants are not identified.

**Outside boundary:** No exploitation or victim is reported, and no CVE is listed. GHSA-4gpx-2qp7-qq7f also reports a second, different problem: budget checks read spending that is written with a delay of up to five seconds, so parallel requests can exceed a budget. That finding concerns spending limits, not the allowlist, and is not assessed here. The advisory lists v0.1.106 for both findings, but the three files it cites for the budget check are identical in v0.1.105 and v0.1.106, and the release notes name no budget change. Release v0.1.106 was not independently tested.

## Observation

Two repository advisories for the GoModel AI gateway, both published on 2026-12-01, describe a gap in its per-key model allowlist. GHSA-mfw5-xr83-7cc5 (severity high, CVSS 3.1 7.6, CWE-862) states that on passthrough routes the access check ran only when the request body named a model. A key limited to openai/gpt-4o-mini could therefore send requests without a model to other providers and act on the gateway's shared accounts, for example listing files or batches that belong to other tenants where the account is shared. GHSA-4gpx-2qp7-qq7f (severity high, CWE-863 and CWE-367, no CVSS score) reports that the check was also skipped when the body was not JSON, for example an audio upload that does name a model in a form field, and that the request still looked like a normal, billed call in the audit log. The sources differ on accounting: the first advisory speaks of unmetered or weakly metered spending, while the second says rate limits, budgets and audit still ran. The fix, pull request 1218, was merged on 2026-10-21 and released in v0.1.106 on 2026-10-22. It adds a separate passthrough permission for keys and requires a provider-wide grant when no model is named. Keys that existed before the upgrade keep passthrough access, and a key with that access can still see all objects on the shared provider account.

### Observed or reported sequence

1. An operator issues a GoModel key limited to certain models, with passthrough routes enabled, which is the default (GHSA-mfw5-xr83-7cc5, Summary and Preconditions).
2. The key holder sends a request to another provider's passthrough route without a model in a JSON body: a GET request, or a multipart upload (GHSA-mfw5-xr83-7cc5, Details; GHSA-4gpx-2qp7-qq7f, item 1).
3. The gateway finds no model name, skips the allowlist check and forwards the request with its own provider credential (both advisories).
4. The key holder uses a provider outside the key's limits and, where the account is shared, may read other tenants' files or batches (GHSA-mfw5-xr83-7cc5, Impact).

### Controls reported as holding

- When a JSON body named a model outside the allowlist, the check refused it, in the first reporter's offline test of the copied logic; the second reporter describes the same refusal from the code.
- The second advisory states from code reading that rate limiting, budget checks and audit logging still ran for the skipped requests, and that client credentials were removed before forwarding.
- The provider-wide grant and passthrough permission in v0.1.106 are fixes; the project reports a smoke test against a stand-in provider, but they were not independently tested and are not observed held controls.

## Related records

- Related record: [litellm-proxy-custom-auth-common-checks-skip-key-model-list-ghsa-66f6-xwjj-2w44](../litellm-proxy-custom-auth-common-checks-skip-key-model-list-ghsa-66f6-xwjj-2w44/README.md)
- Related record: [litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v](../litellm-proxy-key-config-field-bypasses-key-model-list-ghsa-jq5f-ffpw-xj7v/README.md)
- Related record: [litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681](../litellm-team-key-router-settings-fallbacks-restricted-model-access-bypass-cve-2026-147681/README.md)
- Related record: [litellm-proxy-project-vector-store-allowlist-not-enforced-ghsa-3r6x-69x7-386g](../litellm-proxy-project-vector-store-allowlist-not-enforced-ghsa-3r6x-69x7-386g/README.md)
- Related record: [bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788](../bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. Two ENTERPILOT/GoModel repository advisories published on 2026-12-01, both severity high and without a CVE, describe the same missing check. GoModel is an AI gateway whose keys can be limited to certain models. On its passthrough routes (/p/{provider}/...) the limit was applied only when the gateway could read a model name from a JSON body. GHSA-mfw5-xr83-7cc5 reports that requests naming no model, such as GET requests, skipped the check; GHSA-4gpx-2qp7-qq7f reports the same for bodies that are not JSON, such as file uploads for transcription. In both cases a key restricted by a model allowlist (one model in the first advisory's example, all Anthropic models in the second's) could reach other enabled providers with the gateway's stored credentials. The first reporter ran an offline test of the copied check logic, not the gateway; the second read the code and never ran it. No deployment, exploitation or victim is reported. The case is in scope because the check decides which providers and models execute requests for a key that is not authorised to use them. The model-access boundary is routed to Cn-1 and the bypass of the key's restriction to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (entries there on AI gateways concern other products and defects); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories based on code reading and an offline logic test do not meet that gate.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-2):** Skipped or mostly failed. The key allowlist check ran only when the request body named a model, so passthrough requests without one skipped it entirely. [Source](https://github.com/ENTERPILOT/GoModel/security/advisories/GHSA-mfw5-xr83-7cc5): GHSA-mfw5-xr83-7cc5, Summary and Details
- **Reach:** Account or added item. The caller needs a valid managed key limited to certain models; no administrator rights are needed. [Source](https://github.com/ENTERPILOT/GoModel/security/advisories/GHSA-mfw5-xr83-7cc5): GHSA-mfw5-xr83-7cc5, Proof of concept, Preconditions
- **Impact:** Data or action. In an offline test of the copied check logic, a key limited to one OpenAI model passed for another provider, whose requests use the gateway's own credentials. [Source](https://github.com/ENTERPILOT/GoModel/security/advisories/GHSA-mfw5-xr83-7cc5): GHSA-mfw5-xr83-7cc5, Proof of concept, 'Observed' list
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [ENTERPILOT/GoModel repository security advisory GHSA-mfw5-xr83-7cc5 — Virtual-key model allowlist not enforced on model-less passthrough requests (published 2026-12-01)](https://github.com/ENTERPILOT/GoModel/security/advisories/GHSA-mfw5-xr83-7cc5)
- [ENTERPILOT/GoModel repository security advisory GHSA-4gpx-2qp7-qq7f — Passthrough routes skip the model allowlist whenever the request body is not JSON; budget checks read persisted spend behind a 5-second flush (published 2026-12-01)](https://github.com/ENTERPILOT/GoModel/security/advisories/GHSA-4gpx-2qp7-qq7f)
- [ENTERPILOT/GoModel pull request 1218 — fix(passthrough): require per-key passthrough access and provider grants for model-less calls (merged 2026-10-21)](https://github.com/ENTERPILOT/GoModel/pull/1218)
- [ENTERPILOT/GoModel release v0.1.106 (2026-10-22)](https://github.com/ENTERPILOT/GoModel/releases/tag/v0.1.106)
- [ENTERPILOT/GoModel source at tag v0.1.106 — internal/server/passthrough_service.go, validatePassthroughAccess (lines 25-36)](https://github.com/ENTERPILOT/GoModel/blob/v0.1.106/internal/server/passthrough_service.go#L25-L36)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
