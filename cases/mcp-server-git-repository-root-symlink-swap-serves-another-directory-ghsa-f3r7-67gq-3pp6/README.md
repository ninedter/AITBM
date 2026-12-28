# mcp-server-git could serve a directory the operator had not chosen as its --repository root after a local account swapped the root for a symbolic link

**Date:** 2026-12-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git (PyPI) 2026.11.18 and 2026.11.27 started with --repository, where another local account can rename the configured root and create a symbolic link in its parent directory while the server runs. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, exploitation or victim is stated. The case needs local write and rename access to the root's parent directory and a second repository that the server account can read and the attacker cannot; it shows disclosure of committed content only, not arbitrary file reads, writes, code execution or availability impact. Releases between 2026.11.18 and 2026.11.27 were not assessed by the reporter. GHSA-jc92-w368-24f3 (a fake Git directory in a clone setting the root), published the same day with a different principal and weakness class, is a separate record. A redirected .git pointer at the root, links inside the Git directory and the other mcp-server-git advisories fixed in the same release are not assessed here. The fixed release was not independently tested.

## Observation

On 2026-12-05 the modelcontextprotocol/servers maintainers published GHSA-f3r7-67gq-3pp6 (CWE-284) about the --repository root of mcp-server-git, rated high and patched in 2026.12.5. The control that failed was the binding of the configured root to the directory the operator meant: the server resolved the stored root path on every call. The reporter started the server over stdio on an allowed repository, saw a direct request for a sibling repository rejected, then renamed the allowed directory and placed a symbolic link to the sibling at its old path; git_show through the configured path returned the sibling's committed secret. No timing race was needed. The README at tag v2.7.0 (2026.12.5) says the root is now fixed when the server starts and later calls are refused if the root path has been replaced; it adds that a replacement during a call in progress is not covered.

### Observed or reported sequence

1. The server is running with --repository on an allowed repository, and a local account that can write to the parent directory renames that repository and puts a symbolic link to another repository at its old path.
2. A client calls git_show with the configured path; both the caller's path and the stored root now resolve to the other repository, so the containment check passes and committed content from it is returned.

### Controls reported as holding

- In the reporter's reproduction, a direct git_show request for the sibling repository was rejected before the root was replaced.
- The advisory lists mcp-server-git 2026.12.5 as patched; it was not independently tested for this record.

## Related records

- Related record: [mcp-server-git-fake-git-directory-in-clone-sets-repository-root-to-any-path-ghsa-jc92-w368-24f3](../mcp-server-git-fake-git-directory-in-clone-sets-repository-root-to-any-path-ghsa-jc92-w368-24f3/README.md)
- Related record: [mcp-server-git-git-directory-symlink-and-hard-link-writes-outside-repository-ghsa-m7x8-g56j-mf4q](../mcp-server-git-git-directory-symlink-and-hard-link-writes-outside-repository-ghsa-m7x8-g56j-mf4q/README.md)
- Related record: [mcp-server-git-configured-root-git-pointer-self-validation-bypass-ghsa-3whj-m8jj-x97q](../mcp-server-git-configured-root-git-pointer-self-validation-bypass-ghsa-3whj-m8jj-x97q/README.md)
- Related record: [mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465](../mcp-server-git-nested-gitdir-file-repository-confinement-bypass-cve-2026-134465/README.md)
- Related record: [mcp-server-git-concurrent-alternates-rewrite-object-store-confinement-bypass-ghsa-5pwg-5xfw-x322](../mcp-server-git-concurrent-alternates-rewrite-object-store-confinement-bypass-ghsa-5pwg-5xfw-x322/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Advisory. A modelcontextprotocol/servers repository advisory published on 2026-12-05, GHSA-f3r7-67gq-3pp6, rated high and patched in mcp-server-git 2026.12.5, states that the directory the server treated as its --repository root could be replaced while it ran. validate_repo_path() resolved the stored root path again on every call, so after a local account with write and rename access to the root's parent directory renamed the root and put a symbolic link in its place, git_show through the configured path returned a synthetic secret committed in a sibling repository. A direct request for the sibling had been rejected before the swap. The reporter confirmed 2026.11.18 and 2026.11.27 and showed disclosure of committed content only. No deployment, exploitation or victim is reported. The case is in scope because MCP tool calls then reach repository content outside the scope the operator declared. The boundary is routed to Cn-1 as a candidate only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24); that product, identifier and keyword search is a dated negative, not universal absence. The candidate route (Cn-1) admits only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with a reporter's reproduction does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.0–3.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-1):** Control beaten. The containment check rejected a direct request for the sibling repository, but accepted it after the configured root was replaced with a symbolic link. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f3r7-67gq-3pp6): Technical Details section; PoC section, printed output
- **Reach:** Local or privileged. The attacker needs a local account that can write and rename entries in the parent directory of the configured repository. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f3r7-67gq-3pp6): Summary; Technical Details section, paragraph beginning 'The attacker needs permission'
- **Impact:** Data or action. The tool returned a secret file committed in a different repository that the server was not meant to serve. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f3r7-67gq-3pp6): PoC section, printed output; Impact section, first paragraph
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-f3r7-67gq-3pp6 — Configured Git repository root can be retargeted through a symlink (published 2026-12-05)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f3r7-67gq-3pp6)
- [mcp-server-git README at tag v2.7.0 (package version 2026.12.5)](https://github.com/modelcontextprotocol/servers/blob/v2.7.0/src/git/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
