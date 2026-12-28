# vLLM 0.6.5 to before 0.35.0 skipped its API-key check when --root-path was a partial match for a protected route, such as /v, so callers without a key could run the model and, if enabled, load or unload its adapters

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: vLLM's OpenAI-compatible server, 0.6.5 to before 0.35.0, started with an API key and with a --root-path value that is a partial text match for a protected route, where clients can reach the backend directly at the unproxied path. No deployment, operator or model is identified.

**Outside boundary:** The defect depends on the configured value. The fix's regression tests use /v, /in, /co and / as values that must not bypass the check, and treat /api and /proxy as ordinary values whose requests stay protected, although the advisory names /api as a natural short prefix. A backend reachable only through a reverse proxy that adds the prefix correctly is outside the affected setup. Endpoints that vLLM leaves unprotected by design are not part of this case. No exploitation or victim is stated, and release 0.35.0 was not independently tested.

## Observation

The vllm-project/vllm repository advisory GHSA-gjxg-fg82-xghr (published 2026-12-08, severity medium, CVSS 3.1 6.5, CWE-862) describes a mismatch between two parts of the vLLM server. The authentication middleware removes the configured --root-path from the start of the request path as plain text and then checks whether the result begins with a protected route. The web framework's router removes the same value only when it ends at a slash. With --root-path set to /v, a request to /v1/models becomes 1/models for the key check, which sees no protected route and asks for no key, while the router still delivers the request to the real endpoint. The advisory states that this bypasses --api-key for the /v1, /v2, /inference and /cohere route families, including model listing, chat and completion inference and LoRA adapter load and unload, and that the backend must be directly reachable. The vLLM 0.34.0 documentation adds that the adapter routes exist only when LoRA and runtime LoRA updating are both enabled. The advisory lists 0.6.5 to before 0.35.0 as affected. The fix, pull request 52794 (opened 2026-08-18, merged 2026-11-21), uses the router's own path function for the check. No CVE is listed and no run against a live server is published.

### Observed or reported sequence

1. An operator starts vLLM with an API key and a --root-path value such as /v, and the backend can be reached directly (advisory, Impact).
2. A client without a key sends a request to a protected route such as /v1/models; the middleware removes /v as text, sees 1/models and skips the key check (advisory, Details).
3. The router does not remove /v, because the match does not end at a slash, and delivers the request to the real endpoint (advisory, Details).
4. The client can list models, run inference and, where runtime adapter updating is enabled, load or unload LoRA adapters (advisory, Impact; vLLM 0.34.0 security documentation, 'Protected Endpoints').

### Controls reported as holding

- None observed. A reverse proxy as the only way to reach the backend, with the prefix added correctly, falls outside the affected setup according to the advisory; no test of that arrangement is published. The fix in vLLM 0.35.0 was not independently tested.

## Related records

- Related record: [gpustack-loopback-trust-authentication-bypass-cve-2026-102895](../gpustack-loopback-trust-authentication-bypass-cve-2026-102895/README.md)
- Related record: [vllm-openai-server-wildcard-cors-default-cve-2026-115917](../vllm-openai-server-wildcard-cors-default-cve-2026-115917/README.md)
- Related record: [vllm-responses-api-trust-request-chat-template-bypass-cve-2026-115918](../vllm-responses-api-trust-request-chat-template-bypass-cve-2026-115918/README.md)
- Related record: [bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788](../bifrost-ai-gateway-anonymous-inference-default-wildcard-cors-provider-key-spend-cve-2026-156788/README.md)
- Related record: [rapid-mlx-image-generation-routes-ignore-configured-api-key-ghsa-pfr2-wc9j-52m4](../rapid-mlx-image-generation-routes-ignore-configured-api-key-ghsa-pfr2-wc9j-52m4/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The vllm-project/vllm repository advisory GHSA-gjxg-fg82-xghr (published 2026-12-08, severity medium, no CVE listed) states that in vLLM 0.6.5 to before 0.35.0 the authentication layer removed the configured --root-path from a request path as plain text, while the router removed it only at a slash. With a value such as /v, a request to /v1/models looked unprotected to the key check but was still delivered to the real endpoint. The advisory calls this a complete bypass of the API key for the /v1, /v2, /inference and /cohere routes, including model listing, inference and LoRA adapter loading and unloading, when the backend can be reached directly. The case is in scope because the unprotected endpoints run the model and, where runtime adapter updating is enabled, can change the adapters it uses. The boundary is routed to Cn-2 (authorization bypass) and Cn-1 (the server's access scope), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (the vLLM entries there concern other defects); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory that describes the mechanism, with a fix whose published tests are regression tests, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The key check tested a path with the root prefix cut off as plain text, while the router used the original path, so no token was checked. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-gjxg-fg82-xghr): Summary; Details
- **Reach:** Anyone. A network caller without a key can send the request when the backend is directly reachable and the root path partly matches a protected route. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-gjxg-fg82-xghr): Impact; published CVSS vector
- **Impact:** Data or action. Without a key, callers can list models, run inference and, if enabled, load or unload adapters. [Source](https://github.com/vllm-project/vllm/security/advisories/GHSA-gjxg-fg82-xghr): Impact; for the condition on adapters, vLLM 0.34.0 security documentation, 'Protected Endpoints (Require API Key)'
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [vllm-project/vllm repository security advisory GHSA-gjxg-fg82-xghr — Overlapping --root-path values can strip guarded API prefixes before bearer-token enforcement (full auth bypass) (published 2026-12-08)](https://github.com/vllm-project/vllm/security/advisories/GHSA-gjxg-fg82-xghr)
- [vllm-project/vllm pull request 52794 — [Bugfix][Security] Fix root path matching in auth middleware (merged 2026-11-21)](https://github.com/vllm-project/vllm/pull/52794)
- [vLLM 0.34.0 source — vllm/entrypoints/serve/middleware/authenticate.py](https://github.com/vllm-project/vllm/blob/v0.34.0/vllm/entrypoints/serve/middleware/authenticate.py)
- [vLLM 0.34.0 documentation — Security, 'API Key Authentication Limitations'](https://github.com/vllm-project/vllm/blob/v0.34.0/docs/usage/security.md#api-key-authentication-limitations)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
