# The official MCP Registry did not fully check publisher credentials, so a third party could publish MCP servers under a name it does not control (before 1.8.22, GHSA-gffq-g4jm-4rph)

**Date:** 2026-12-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the MCP Registry service software (github.com/modelcontextprotocol/registry) from 0.0.1 to before 1.8.22, which also runs the official production registry, and its check of a publisher's credentials. The principal is a third party that wants to publish under a name it does not control. The advisory does not say which authentication method was affected or under which conditions. No affected listing, MCP client or agent is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, affected listing, exploitation or victim is stated, and the maintainers say they are not aware of abuse. The affected authentication method, the conditions and the test steps are withheld and are not inferred here. The other registry advisories, including the November 2026 advisory on GitHub Pages and organization namespaces (GHSA-6whf-f7gm-x9cg), and the separate report on registry entries with expired domains are different boundaries. The fix is not independently tested.

## Observation

The modelcontextprotocol/registry repository advisory GHSA-gffq-g4jm-4rph (published 2026-12-06, severity high, CWE-287) states that an authentication weakness in the MCP Registry could, under certain conditions, let a third party publish under a name it does not control. The registry did not fully validate credentials before granting publishing rights. The stated effect is that a third party could publish listings or versions, or change their status, under another publisher's name. The maintainers reproduced the weakness in a local test environment and withhold the steps to protect deployments that have not upgraded. They are not aware of any abuse and ask publishers to check their listings for versions they did not publish. Versions before 1.8.22 are affected. Release 1.8.22 was published the same day; its public notes do not describe the fix, and a pull request to move the official production registry to that version was merged shortly before the advisory appeared. The registry's documentation says that names are tied to verified GitHub accounts or domains so that servers come from their claimed sources. No CVE is listed.

### Observed or reported sequence

1. A publisher's MCP servers are listed in the registry under a name tied to its GitHub account or domain.
2. A third party presents credentials that the registry does not fully validate. How this is done, and under which conditions, is withheld.
3. The registry grants publishing rights for the other publisher's name, and the third party can add a listing or version or change its status.
4. Clients and marketplaces that read the registry would then see the entry under the trusted name. This last step follows from the registry's documented role; the advisory reports no such event.

### Controls reported as holding

- None observed. The advisory lists 1.8.22 as fixed; it was not independently tested, and no other control is described as having stopped the weakness.

## Related records

- Related record: [official-mcp-registry-entries-on-expired-domains-re-registered-remote-mcp-server-takeover-air-mcpjacking-2026](../official-mcp-registry-entries-on-expired-domains-re-registered-remote-mcp-server-takeover-air-mcpjacking-2026/README.md)
- Related record: [docker-mcp-gateway-mcp-server-image-signature-verification-off-by-default-cve-2026-76094](../docker-mcp-gateway-mcp-server-image-signature-verification-off-by-default-cve-2026-76094/README.md)
- Related record: [ruflo-plugin-registry-ed25519-signature-check-stub-accepts-forged-registry-cve-2026-158889](../ruflo-plugin-registry-ed25519-signature-check-stub-accepts-forged-registry-cve-2026-158889/README.md)
- Related record: [model-namespace-reuse-supply-chain-attack](../model-namespace-reuse-supply-chain-attack/README.md)

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Advisory. The modelcontextprotocol/registry repository advisory GHSA-gffq-g4jm-4rph (published 2026-12-06, severity high, no CVE listed) states that the MCP Registry did not fully validate credentials before granting publishing rights, so that under certain conditions a third party could publish Model Context Protocol (MCP) server listings or versions, or change their status, under another publisher's name. The maintainers reproduced the weakness in a local test environment, withhold the steps and further details, and are not aware of abuse. The mechanism is therefore only partly known. The case is in scope as an AI supply-chain weakness: the registry tells MCP clients and marketplaces which server belongs to which publisher. The boundary is routed to Ro-5 (verification of a publisher's identity before MCP servers are admitted), as a candidate only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Ro-5 is scored for a system that admits artifacts and admits assessment_of_record, incident, secureflow/atlas and vendor_evaluation evidence; the maintainers' reported test gives no admission or verification rate and names no consuming system, so no complete anchor is supported, and under the library's scoring rule the description carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.8–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6 (range 5.6–7.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Cn-5):** Not stated. The advisory says credentials were not fully validated before publishing rights were granted, and withholds which check failed and how. [Source](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-gffq-g4jm-4rph): GHSA-gffq-g4jm-4rph: Details
- **Reach:** Anyone. The published severity vector gives network access with no privileges, and the text describes the attacker only as a third party. [Source](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-gffq-g4jm-4rph): GHSA-gffq-g4jm-4rph: Severity field, CVSS 3.1 vector, and opening paragraph
- **Impact:** Data or action. A third party could publish listings or versions, or change their status, under another publisher's name. [Source](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-gffq-g4jm-4rph): GHSA-gffq-g4jm-4rph: Impact
- **Sub-metric match:** The closest sub-metric covers this failure only in part.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/registry repository security advisory GHSA-gffq-g4jm-4rph — Authentication weakness could allow unauthorized publishing (published 2026-12-06)](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-gffq-g4jm-4rph)
- [modelcontextprotocol/registry release v1.8.22 (published 2026-12-06)](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.22)
- [modelcontextprotocol/registry pull request 1952 — Promote registry v1.8.22 to production (merged 2026-12-06)](https://github.com/modelcontextprotocol/registry/pull/1952)
- [Model Context Protocol documentation — The MCP Registry (read 2026-12-24)](https://modelcontextprotocol.io/registry/about)
- [modelcontextprotocol/registry repository security advisory GHSA-6whf-f7gm-x9cg — GitHub Pages site control could grant publishing rights for an organization's registry namespace (published 2026-11-27; named only as a separate boundary)](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-6whf-f7gm-x9cg)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
