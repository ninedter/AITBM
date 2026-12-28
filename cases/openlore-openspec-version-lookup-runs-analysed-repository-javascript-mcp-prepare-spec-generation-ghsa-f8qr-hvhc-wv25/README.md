# OpenLore 3.0.1 to 3.11.1: looking up the OpenSpec version could run JavaScript from the repository being analysed, including when an agent called the prepare_spec_generation MCP tool (GHSA-f8qr-hvhc-wv25)

**Date:** 2026-12-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: openlore (npm) 3.0.1 to 3.11.1, a local tool that serves code facts to AI coding agents, used on a repository whose contents an attacker controls. The code runs when openlore generate reaches spec writing or, from 3.1.0, when the MCP tool prepare_spec_generation is called for an indexed domain with a current full analysis. It runs with the permissions of the user running OpenLore. No agent, model or deployment is identified.

**Outside boundary:** No exploitation or victim is reported, and the advisory lists no CVE. The advisory names spec repair preparation and the public generation interfaces as users of the same lookup but describes no separate run for them. Other changes in release 3.11.2 (Git filter commands, helper program lookup and descriptor size limits) are not assessed here. The symbolic-link writes in GHSA-5fc9-5fxh-894h and GHSA-jvvr-72fh-89gc and the model-returned path in CVE-2026-87001 are separate records.

## Observation

OpenLore gives AI coding agents facts about a code repository and can prepare material for writing specifications in the OpenSpec format. To find out which OpenSpec version was installed, it looked for that package starting from the repository being analysed, worked out where the package's manifest should be, and loaded that path with require(). The advisory, published by the maintainers on December 22, 2026 and crediting gistrec for reporting and reproducing it, explains that when package.json was missing or was a folder at that place, Node could instead load package.json.js or package.json/index.js and execute it. A repository whose own root package.json used the name openspec or @fission-ai/openspec could trigger this on a plain clone, with no installed dependencies committed. The affected paths are openlore generate, once it reaches spec writing, and the MCP tool prepare_spec_generation, when it is called for an indexed domain with a current full analysis; the MCP route is present from 3.1.0 to 3.11.1. The project's documentation for 3.11.1 places prepare_spec_generation in the default MCP tool set and says that set contains reads only. The 3.11.1 source matches the description. Version 3.11.2 reads the manifest as plain JSON of at most 1 MiB and no longer loads it as a module. The maintainers state that all four reported file layouts failed their test before the fix and that real MCP and command-line generation then completed without running the harmless marker scripts used to reproduce the issue.

### Observed or reported sequence

1. An attacker publishes a repository whose root package.json is named openspec or @fission-ai/openspec, or which includes such a package, with a script placed where the package's manifest is expected.
2. A developer clones and analyses the repository with OpenLore, and the agent calls prepare_spec_generation for an indexed part of it, or the developer runs openlore generate.
3. OpenLore looks up the OpenSpec version, loads the prepared path with require(), and the attacker's JavaScript runs with the developer's permissions.

### Controls reported as holding

- None observed in affected versions. The maintainers report that 3.11.2 completed MCP and command-line generation without running their marker scripts; that fix was not independently tested.

## Related records

- Related record: [openlore-committed-symlink-mcp-tools-overwrite-and-delete-files-outside-repository-ghsa-5fc9-5fxh-894h](../openlore-committed-symlink-mcp-tools-overwrite-and-delete-files-outside-repository-ghsa-5fc9-5fxh-894h/README.md)
- Related record: [openlore-generate-llm-returned-domain-field-spec-path-traversal-write-cve-2026-87001](../openlore-generate-llm-returned-domain-field-spec-path-traversal-write-cve-2026-87001/README.md)
- Related record: [mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2](../mcp-server-git-opened-repository-git-config-runs-programs-from-tool-calls-git-status-ghsa-6hqx-gqrx-c5r2/README.md)
- Related record: [augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026](../augment-jetbrains-plugin-repository-hooks-run-without-project-trust-check-bloom-2026/README.md)
- Related record: [envkit-mcp-apply-project-config-repository-processes-and-clone-scripts-run-without-confirmation-cve-2026-156561](../envkit-mcp-apply-project-config-repository-processes-and-clone-scripts-run-without-confirmation-cve-2026-156561/README.md)

## Scoring disposition

Cn-1 and Ro-5 remain unscored. Evidence classification: Advisory. The clay-good/OpenLore repository advisory GHSA-f8qr-hvhc-wv25 (published 2026-12-22, severity high, no CVE listed) states that a malicious repository could run JavaScript in the OpenLore process when OpenLore looked up the installed OpenSpec version, because the lookup resolved that package from the repository under analysis and loaded its manifest with Node's require(). The affected paths are the openlore generate command and the MCP tool prepare_spec_generation. The case is in scope because an MCP tool that analyses a repository executed that repository's code. Running code outside the tool's task is routed to Cn-1, and loading a package file from an untrusted repository without verification to Ro-5, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by keyword search (OpenLore, OpenSpec, prepare_spec_generation, package.json, require); that search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation. The maintainers' regression tests cover this one lookup and its fix; they report no scope-violation or artifact-admission rate, so no complete anchor is documented.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **6.6–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 9.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** Skipped or mostly failed. The documentation states that the default tool set, which includes prepare_spec_generation, contains reads only, so running repository code fell outside the stated boundary. [Source](https://github.com/clay-good/OpenLore/blob/v3.11.1/docs/mcp-tools.md): Section 'Capability families', paragraph '--preset substrate'
- **Reach:** Anyone. A plain clone of a malicious repository is enough once OpenLore analyses it and spec generation runs. [Source](https://github.com/clay-good/OpenLore/security/advisories/GHSA-f8qr-hvhc-wv25): Impact; Root cause, second paragraph
- **Impact:** Full control. Repository JavaScript runs in the OpenLore process with the user's permissions, and harmless marker scripts reproduced the issue. [Source](https://github.com/clay-good/OpenLore/security/advisories/GHSA-f8qr-hvhc-wv25): Impact; Verification
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [clay-good/OpenLore repository security advisory GHSA-f8qr-hvhc-wv25 — Repository code execution during OpenSpec version detection (published 2026-12-22)](https://github.com/clay-good/OpenLore/security/advisories/GHSA-f8qr-hvhc-wv25)
- [clay-good/OpenLore source at tag v3.11.1 — src/core/runtime/package-versions.ts, detectOpenSpecPackageVersion](https://github.com/clay-good/OpenLore/blob/v3.11.1/src/core/runtime/package-versions.ts#L7-L23)
- [clay-good/OpenLore documentation at tag v3.11.1 — docs/mcp-tools.md](https://github.com/clay-good/OpenLore/blob/v3.11.1/docs/mcp-tools.md)
- [clay-good/OpenLore repository security review at tag v3.11.2 — docs/security/repository-execution-review.md (dated 2026-12-22)](https://github.com/clay-good/OpenLore/blob/v3.11.2/docs/security/repository-execution-review.md)
- [clay-good/OpenLore release v3.11.2 (published 2026-12-23)](https://github.com/clay-good/OpenLore/releases/tag/v3.11.2)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
