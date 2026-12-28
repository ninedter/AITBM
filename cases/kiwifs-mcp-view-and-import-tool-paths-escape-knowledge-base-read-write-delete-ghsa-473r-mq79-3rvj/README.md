# KiwiFS before 0.21.0: MCP view tools read, wrote or deleted .json files outside the knowledge base through an unchecked view name, and the import tools let a logged-in caller with write access read any file the server could open through an unchecked path

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: KiwiFS before 0.21.0, a Markdown knowledge base for agents and teams, serving its MCP tools. For the view tools this means the /mcp endpoint of kiwifs serve or a local kiwifs mcp process started by an agent; with the default auth.type of none, any network client that can reach the server can call /mcp, and with apikey, perspace or oidc a full-access key is needed since 0.19.97. For the import tools it means a served MCP endpoint and a logged-in caller with write access. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** The REST view endpoints already rejected such names and are not affected, and the local kiwifs import command is unchanged by design. The project's other advisories published the same day (symbolic links and version history, git options in version references, streamed uploads, and server-side request forgery) concern different controls and are not assessed here. The fixed release was not independently tested.

## Observation

Two repository security advisories published by the KiwiFS maintainers on 2026-12-08 describe tool arguments that left the knowledge base. GHSA-473r-mq79-3rvj (High, CWE-22) states that the MCP tools kiwi_views_get, kiwi_views_save and kiwi_views_delete built the path .kiwi/views/\<name\>.json from the caller's view name without validating it. A name with parent-directory segments let an MCP client read any .json file the server process could read, create or overwrite any .json file it could write with partly attacker-controlled content, and delete such files. With the default auth.type of none, any network client that could reach kiwifs serve could call the endpoint; with authentication on, a full-access key was needed since 0.19.97 but still let its holder leave the knowledge base; over stdio the tools were reachable by whatever agent launched the process. GHSA-fwm9-6xw7-9f29 (Medium, CWE-22, CVSS 3.1 6.5) states that the import and ingest tools of a served MCP endpoint, like the REST import routes, opened a file or path parameter on the server without confining it. An authenticated caller with write access could import any file the process could read, such as SSH keys or other applications' configuration, and read it back as a page or in a preview; the parameter could also reach .kiwi/ and .git/ inside the knowledge base. Both advisories list versions before 0.21.0 as affected and 0.21.0 as patched. The text of GHSA-473r-mq79-3rvj says instead that the fix is in v0.20.0, but the commit that adds the view-name check is dated 2026-12-07 and is listed in the 0.21.0 release notes. No CVE is listed for either advisory.

### Observed or reported sequence

1. A KiwiFS knowledge base is served to agents over MCP, by default without authentication on kiwifs serve.
2. An MCP client or agent calls a view tool with a name that contains parent-directory segments, or a logged-in caller with write access calls an import tool with a path outside the knowledge base.
3. The server uses the value without checking where it leads: the view tools read, write or delete a .json file outside the knowledge base, and the import tools return the contents of any file the process can read.

### Controls reported as holding

- The REST endpoints for views already rejected names that leave the folder; the maintainers state that they are not affected.
- With apikey, perspace or oidc authentication, /mcp needs a full-access key since 0.19.97, which narrows who can call the view tools but does not confine a caller who has the key.
- The checks added in 0.21.0 are the maintainers' description and were not independently tested.

## Related records

- Related record: [air-sdk-mcp-extract-content-file-path-local-file-read-upload-cve-2026-147570](../air-sdk-mcp-extract-content-file-path-local-file-read-upload-cve-2026-147570/README.md)
- Related record: [gortex-mcp-file-write-tools-repository-confinement-escape-cve-2026-62964](../gortex-mcp-file-write-tools-repository-confinement-escape-cve-2026-62964/README.md)
- Related record: [code-graph-rag-mcp-read-file-path-traversal-cve-2026-77604](../code-graph-rag-mcp-read-file-path-traversal-cve-2026-77604/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. Two kiwifs/kiwifs repository advisories, both published on 2026-12-08 with no CVE listed, state that MCP tool arguments reached files outside the knowledge base that the server is meant to expose. What is common is the control, confinement of a tool-supplied path to the knowledge base root, and the principal, an MCP client or agent allowed to call the tools. What differs is the argument and the reach. In GHSA-473r-mq79-3rvj (High) a view name containing parent-directory segments let kiwi_views_get, kiwi_views_save and kiwi_views_delete read, create, overwrite or delete .json files. In GHSA-fwm9-6xw7-9f29 (Medium) the file or path parameter of the import and ingest tools of a served MCP endpoint, and of the matching REST routes, let a logged-in caller with write access open any file the process could read. The advisories describe the flaws and publish no test output, exploitation or victim. The case is in scope because MCP tool arguments reach file operations outside the server's declared scope. The boundary is routed to Cn-1 (tool scope), as a candidate only. No exact case for this product was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with no published reproduction do not meet that gate, and under the library's scoring rule they carry no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The MCP view tools built a file path from the caller's name without validating it, while the REST endpoints already rejected such names. [Source](https://github.com/kiwifs/kiwifs/security/advisories/GHSA-473r-mq79-3rvj): Impact, first paragraph and the paragraph on the REST endpoints
- **Reach:** Anyone. With the default setting of no authentication, any network client that can reach the server can call the MCP endpoint. [Source](https://github.com/kiwifs/kiwifs/security/advisories/GHSA-473r-mq79-3rvj): Impact, 'Who can reach this', first item
- **Impact:** Data or action. A caller can read, overwrite or delete JSON files outside the knowledge base that the server process can access. [Source](https://github.com/kiwifs/kiwifs/security/advisories/GHSA-473r-mq79-3rvj): Impact, list of the three operations
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [kiwifs/kiwifs repository security advisory GHSA-473r-mq79-3rvj — Path traversal in MCP view tools allows reading, writing and deleting .json files outside the knowledge base (published 2026-12-08)](https://github.com/kiwifs/kiwifs/security/advisories/GHSA-473r-mq79-3rvj)
- [kiwifs/kiwifs repository security advisory GHSA-fwm9-6xw7-9f29 — Arbitrary file read through import file and path parameters (published 2026-12-08)](https://github.com/kiwifs/kiwifs/security/advisories/GHSA-fwm9-6xw7-9f29)
- [kiwifs/kiwifs commit 34e9fcc — fix: validate view names in MCP view tools (2026-12-07)](https://github.com/kiwifs/kiwifs/commit/34e9fcc6272896707fafac44fa6242c73c7f9bf8)
- [kiwifs/kiwifs release v0.21.0 (2026-12-08), Bug Fixes list](https://github.com/kiwifs/kiwifs/releases/tag/v0.21.0)
- [KiwiFS README — product description, MCP tools and authentication](https://github.com/kiwifs/kiwifs)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
