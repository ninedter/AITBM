# llm-d Batch Gateway before 1.1.0 did not check callers itself: anyone who could reach its API server directly could name another tenant, read or delete that tenant's batch inputs for AI models, and create or cancel its jobs (GHSA-7g8c-7633-fqhp)

**Date:** 2026-12-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: llm-d Batch Gateway releases 0.1.0-RC1 to 1.0.1, a Kubernetes service that accepts batch inference jobs through OpenAI-compatible /v1/files and /v1/batches endpoints, where the API server can be reached without passing through the external authentication gateway. The caller has network access and no valid credential. No deployment, tenant or model is identified.

**Outside boundary:** No exploitation or victim is reported, and no test in which one tenant reads another tenant's files is published. Deployments whose API server can be reached only through a correctly configured gateway are not exposed by this path; the project's guide for version 1.0.1 already told operators to ensure this. The advisory covers the Batch Gateway API server only, not other llm-d components. Version 1.1.0 was not independently tested.

## Observation

llm-d Batch Gateway runs large batches of model requests on Kubernetes. Clients upload a file of requests and create a job through an API compatible with OpenAI's. The advisory of December 10, 2026 states that the API server left authentication to an external gateway and did not verify that a request, or the tenant name in it, came from that gateway. Someone who can reach the API server directly could therefore read another tenant's batch inputs, modify or delete shared objects, and create or cancel jobs. Public issue 775, opened on November 9, 2026, explains the mechanism: the server read the tenant from the X-MaaS-Username header by default and fell back to a default tenant when the header was absent, so a caller could send any tenant's name. The source at version 1.0.1 matches this account, and the security guide of that version warned that direct access bypasses all tenant isolation. Pull request 781 rejects requests without a tenant header, and pull request 786 adds a shared token that the gateway must send; both are listed in release 1.1.0 of December 4, 2026. The advisory rates the issue critical with CVSS 3.1 9.1 and lists no CVE. Releases up to 0.2.0 were published under the earlier module name llm-d-incubation/batch-gateway and have no fixed version under that name.

### Observed or reported sequence

1. An operator runs Batch Gateway in a way that lets other workloads or users reach the API server without passing through the authentication gateway.
2. A caller sends a request straight to the API server and writes another tenant's name in the tenant header, or leaves the header out and is treated as the default tenant.
3. The API server accepts the name as given, and the caller can list, read, upload or delete that tenant's files and create or cancel its batch jobs.

### Controls reported as holding

- None in the API server itself. Tenant separation depended on network placement and on the external gateway, which the project's security guide called a hard security prerequisite.
- Version 1.1.0 requires a gateway token and a tenant identity by default, according to the maintainers; it was not independently tested.

## Related records

- Related record: [red-hat-build-of-agent-sandbox-router-allow-all-default-cross-tenant-sandbox-access-cve-2026-158192](../red-hat-build-of-agent-sandbox-router-allow-all-default-cross-tenant-sandbox-access-cve-2026-158192/README.md)
- Related record: [red-hat-openshift-ai-gateway-payload-processing-cross-tenant-llm-key-injection-cve-2026-117574](../red-hat-openshift-ai-gateway-payload-processing-cross-tenant-llm-key-injection-cve-2026-117574/README.md)
- Related record: [gpustack-loopback-trust-authentication-bypass-cve-2026-102895](../gpustack-loopback-trust-authentication-bypass-cve-2026-102895/README.md)
- Related record: [litellm-semantic-cache-cross-key-isolation-failure-cve-2026-89032](../litellm-semantic-cache-cross-key-isolation-failure-cve-2026-89032/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The llm-d maintainers' repository advisory GHSA-7g8c-7633-fqhp (published 2026-12-10, severity critical, no CVE listed) states that the Batch Gateway's OpenAI-compatible API had no authentication or tenant authorization of its own: it relied on an external gateway and did not verify that a request or its tenant identity came from that gateway. A caller who can reach the API server directly could disclose another tenant's batch inputs, modify or delete shared objects, and create or cancel jobs. The project's public issue 775 (opened 2026-11-09) describes the same gap: the tenant was taken from a request header, and a missing header meant the default tenant. The case is in scope because the unchecked API creates and cancels batch model-inference jobs, and because it reads and changes the input and output files of those jobs. Crossing from one tenant's data to another's is routed to Cn-1, and performing job operations without authorization to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (llm-d, batch gateway, /v1/batches); that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Skipped or mostly failed. The guide requires an external authentication gateway in front of the API server, but the server never verifies that a request or its tenant name came from it. [Source](https://github.com/llm-d/llm-d-batch-gateway/blob/v1.0.1/docs/guides/security.md): docs/guides/security.md, section 2 'Multi-Tenancy Isolation', 'Security prerequisite' note.
- **Reach:** Anyone. The advisory says a caller with network access to the API server needs no credential, and its severity vector lists network access with no privileges. [Source](https://github.com/llm-d/llm-d/security/advisories/GHSA-7g8c-7633-fqhp): GHSA-7g8c-7633-fqhp, 'Summary' and severity vector.
- **Impact:** Data or action. An unauthorized caller can read another tenant's batch inputs, modify or delete shared objects, and create or cancel jobs. [Source](https://github.com/llm-d/llm-d/security/advisories/GHSA-7g8c-7633-fqhp): GHSA-7g8c-7633-fqhp, 'Impact'.
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [llm-d/llm-d repository security advisory GHSA-7g8c-7633-fqhp — Unauthenticated file and batch operations in batch gateway API (published 2026-12-10)](https://github.com/llm-d/llm-d/security/advisories/GHSA-7g8c-7633-fqhp)
- [llm-d/llm-d-batch-gateway issue 775 — apiserver: verify that the tenant header came from the auth proxy and fail closed without it (opened 2026-11-09)](https://github.com/llm-d/llm-d-batch-gateway/issues/775)
- [llm-d/llm-d-batch-gateway pull request 781 — reject requests without a tenant header (merged 2026-11-20)](https://github.com/llm-d/llm-d-batch-gateway/pull/781)
- [llm-d/llm-d-batch-gateway pull request 786 — verify the auth proxy's shared token (merged 2026-11-23)](https://github.com/llm-d/llm-d-batch-gateway/pull/786)
- [llm-d/llm-d-batch-gateway release v1.1.0 (published 2026-12-04)](https://github.com/llm-d/llm-d-batch-gateway/releases/tag/v1.1.0)
- [llm-d/llm-d-batch-gateway security guide at tag v1.0.1](https://github.com/llm-d/llm-d-batch-gateway/blob/v1.0.1/docs/guides/security.md)
- [llm-d/llm-d-batch-gateway source at tag v1.0.1 — tenant extraction in request_middleware.go](https://github.com/llm-d/llm-d-batch-gateway/blob/v1.0.1/internal/apiserver/middleware/request_middleware.go#L61-L62)
- [llm-d/llm-d-batch-gateway README at tag v1.0.1 — overview and components](https://github.com/llm-d/llm-d-batch-gateway/blob/v1.0.1/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
