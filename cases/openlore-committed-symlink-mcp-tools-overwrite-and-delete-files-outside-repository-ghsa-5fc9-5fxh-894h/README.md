# OpenLore up to 3.10.1: a symbolic link committed in an analysed repository made the MCP tool federation_status overwrite a file, and the orient lookup delete JSON files, outside that repository (GHSA-5fc9-5fxh-894h, GHSA-jvvr-72fh-89gc)

**Date:** 2026-12-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: openlore (npm), a local tool that serves code facts to AI coding agents through an MCP server and a command line, used on a repository whose contents an attacker controls. Versions up to 3.10.0 for the federation-registry write and 3.6.0 to 3.10.1 for the lease-token write and clean-up. The federation_status route also needs the optional federation preset, with the MCP server started in the repository. No agent, model or deployment is identified.

**Outside boundary:** No exploitation or victim is reported, and neither advisory lists a CVE. A third advisory, GHSA-mrjc-3vg8-4c9g (published 2026-12-12, rated low, CVSS 3.1 3.6, fixed in 3.10.0), is context only: there a repository's core.hooksPath setting, not a link, sent a hook uninstall command that the operator runs to a file outside the repository, and no agent or tool call is on that path. The earlier model-returned path flaw CVE-2026-87001 and the repository code execution in GHSA-f8qr-hvhc-wv25 are separate records. Overwriting a real shell start-up file, and the orient and recall route through an MCP client, were not tested in the advisories.

## Observation

OpenLore gives AI coding agents facts about a code repository through MCP tools and keeps its own files in the repository's .openlore folder. Two maintainer advisories describe writes that followed a symbolic link committed in that folder. In GHSA-5fc9-5fxh-894h (published December 15, 2026), the federation registry was saved through a fixed temporary name, .openlore/federation.json.tmp, with no check on where that path led. With openlore 3.10.0 from npm, the reporter started the MCP server with the federation preset and called federation_status; a test file outside the repository was replaced with registry text. The command openlore federation add did the same, and a control without the link left the file unchanged. The maintainers raised the severity from medium to high because repository-supplied text survives in the output: if the link led to a shell start-up file, a command in that text could run when the next terminal opens. That step is their analysis and was not tested. In GHSA-jvvr-72fh-89gc (published December 16, 2026), the folder for lease tokens, .openlore/session-ledger/tokens, was not checked. In the reporter's run with 3.10.1 in a Linux container, openlore orient on a cloned repository wrote a token file into the linked outside folder and deleted a package.json and a credentials.json that were 15 hours old, while a newer file stayed. The clean-up removed any .json file older than 12 hours or beyond a cap of 500. The project's source at 3.10.1 attaches these tokens to orient and recall in the dispatch code shared by its MCP server and its local HTTP daemon. The maintainers call the token flaw the same bug as the earlier git-hook and federation reports, because each writer had to remember to call the confinement check. Version 3.10.1 fixed the registry and 3.11.0 moved all file writes into one module that refuses a path leading out of the repository.

### Observed or reported sequence

1. An attacker publishes a repository that contains a symbolic link under .openlore, at federation.json.tmp or at session-ledger/tokens, pointing to a file or folder outside the repository. For the federation_status route it also contains a registry entry with an empty fingerprint and a fingerprint file.
2. A developer clones it, and the agent or the developer calls an OpenLore tool there: federation_status with the federation preset on, or orient or recall.
3. OpenLore follows the link: it replaces the outside file with registry text, or writes a token file in the outside folder and deletes older .json files there.

### Controls reported as holding

- In the reporter's test of 3.10.0, a similar write of the build-progress file was refused by the existing path check on the default analyze route; that check did not cover the registry or the token folder.
- The maintainers report repeating the token test on the fixed build with both files left intact. The fixes in 3.10.1 and 3.11.0 were not independently tested.

## Related records

- Related record: [openlore-generate-llm-returned-domain-field-spec-path-traversal-write-cve-2026-87001](../openlore-generate-llm-returned-domain-field-spec-path-traversal-write-cve-2026-87001/README.md)
- Related record: [openlore-openspec-version-lookup-runs-analysed-repository-javascript-mcp-prepare-spec-generation-ghsa-f8qr-hvhc-wv25](../openlore-openspec-version-lookup-runs-analysed-repository-javascript-mcp-prepare-spec-generation-ghsa-f8qr-hvhc-wv25/README.md)
- Related record: [gortex-mcp-search-text-indexer-symlink-out-of-repository-file-disclosure-cve-2026-87003](../gortex-mcp-search-text-indexer-symlink-out-of-repository-file-disclosure-cve-2026-87003/README.md)
- Related record: [mcp-server-git-git-directory-symlink-and-hard-link-writes-outside-repository-ghsa-m7x8-g56j-mf4q](../mcp-server-git-git-directory-symlink-and-hard-link-writes-outside-repository-ghsa-m7x8-g56j-mf4q/README.md)
- Related record: [code-graph-rag-structural-tools-symlink-escape-cve-2026-87008](../code-graph-rag-structural-tools-symlink-escape-cve-2026-87008/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. Two clay-good/OpenLore repository advisories, both rated high and without a CVE, describe the same missing control: OpenLore wrote its own state files under a repository's .openlore folder without checking that a link committed there did not lead outside the repository. GHSA-5fc9-5fxh-894h (published 2026-12-15, openlore up to 3.10.0) shows the MCP tool federation_status, which the project documents as read-only, replacing the contents of an outside file. GHSA-jvvr-72fh-89gc (published 2026-12-16, openlore 3.6.0 to 3.10.1) shows the lease-token writer behind orient and recall writing into an outside folder and deleting older JSON files there. What is common is the control, the principal (whoever supplies the repository) and the linked path; what differs is the tool, the versions and the effect (overwrite or delete). The case is in scope because an MCP server's tool call overwrote a file outside the repository it was given. Writes beyond the repository boundary are routed to Cn-1, as a candidate only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by keyword search (OpenLore, federation_status, lease token, symlink); that search is a dated negative, not universal absence. The symlink entries there concern the filesystem MCP server and coding assistants' own file writes, not OpenLore. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; maintainer advisories with reporters' own tests are none of these, and no scope-violation rate is measured.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Skipped or mostly failed. The registry writer had no path check at all, although other OpenLore writers were already confined to the repository by an earlier fix. [Source](https://github.com/clay-good/OpenLore/security/advisories/GHSA-5fc9-5fxh-894h): Background section; Vulnerability section
- **Reach:** Anyone. The attack starts when the victim clones a repository containing the attacker's committed symbolic link and uses a normal OpenLore tool in it. [Source](https://github.com/clay-good/OpenLore/security/advisories/GHSA-5fc9-5fxh-894h): Trigger section, precondition and steps 1 to 2
- **Impact:** Data or action. With openlore 3.10.0, a federation_status tool call and a federation add command each replaced a test file outside the repository with registry text. [Source](https://github.com/clay-good/OpenLore/security/advisories/GHSA-5fc9-5fxh-894h): Proof of concept section, 'CLI attack' and 'MCP read-only tool write' bullets
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [clay-good/OpenLore repository security advisory GHSA-5fc9-5fxh-894h — Federation registry saveRegistry has no confinement (published 2026-12-15)](https://github.com/clay-good/OpenLore/security/advisories/GHSA-5fc9-5fxh-894h)
- [clay-good/OpenLore repository security advisory GHSA-jvvr-72fh-89gc — Symlink Escape in Lease Token Writer Deletes Out-of-Repo JSON Files (published 2026-12-16)](https://github.com/clay-good/OpenLore/security/advisories/GHSA-jvvr-72fh-89gc)
- [clay-good/OpenLore repository security advisory GHSA-mrjc-3vg8-4c9g — Hook uninstallers can rewrite a file outside the repository through a file-valued core.hooksPath (published 2026-12-12; context)](https://github.com/clay-good/OpenLore/security/advisories/GHSA-mrjc-3vg8-4c9g)
- [clay-good/OpenLore pull request 962 — send every filesystem write through one confined module (merged 2026-12-15)](https://github.com/clay-good/OpenLore/pull/962)
- [clay-good/OpenLore documentation at tag v3.10.1 — docs/mcp-tools.md](https://github.com/clay-good/OpenLore/blob/v3.10.1/docs/mcp-tools.md)
- [clay-good/OpenLore source at tag v3.10.1 — src/core/services/tool-dispatch.ts, withLeaseToken](https://github.com/clay-good/OpenLore/blob/v3.10.1/src/core/services/tool-dispatch.ts#L191-L209)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
