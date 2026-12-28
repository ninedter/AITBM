# mcp-server-git git_remote returned credentials embedded in ext:: remote-helper commands to the model because its URL redaction did not match non-URL helper commands

**Date:** 2026-12-18

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: mcp-server-git from 2026.11.4 before 2026.12.18 (advisory; patched 2026.12.18) exposing git_remote to an MCP client and model, on a repository with an ext:: remote whose helper command contains a credential argument. The deployment, repositories, models and MCP clients are not identified.

**Outside boundary:** This is a maintainer repository advisory with the reporter's synthetic proof of concept; no CVE identifier, deployment, exploitation or victim is stated. Repositories without an ext:: command remote carrying a secret are not affected per the advisory. The scheme-relative remote note in the advisory is described as defense-in-depth and is not assessed. The tab-separated remote-name bypass GHSA-wvv2-676g-r57j is a separate record. Version 2026.12.18 and later are not assessed.

## Observation

Advisory GHSA-3vc8-qc33-7g2j, published by the modelcontextprotocol/servers maintainers on 2026-12-18 and crediting reporter kazym2k, states that redact_url in src/git/src/mcp_server_git/server.py handles scheme:// URLs and, for transport:: addresses, strips the prefix and recurses on the remainder as a URL, which breaks when ext:: wraps a shell command instead of a URL. It states that git remote -v prints the raw remote string even when protocol.ext.allow is unset, that git_remote's readOnlyHint true means MCP clients typically run it without user confirmation, and that every release since git_remote was introduced (2026.11.4) through 2026.12.11 was affected. In the reporter's proof of concept, a test repository with remote ext::sh -c 'git-upload-pack --token ghp_SECRETTOKEN %S' was returned by git_remote with the token unredacted for fetch and push. The advisory lists mcp-server-git from 2026.11.4 before 2026.12.18 as affected and 2026.12.18 as patched, classifies the flaw as CWE-200, publishes CVSS 3.1 3.1 and rates it low, describing the impact as read-only confidentiality loss to the LLM context and any client or provider logs.

### Observed or reported sequence

1. A repository configured with an ext:: remote whose helper command carries a credential argument is opened through mcp-server-git from 2026.11.4 before 2026.12.18.
2. The model calls git_remote, which MCP clients typically run without confirmation because of its readOnlyHint, per the advisory.
3. redact_url finds no URL to redact, and the full helper command with the credential is returned to the model's context and any client or provider logs.

### Controls reported as holding

- redact_url redacted credentials in scheme:// remotes, including ext::ssh:// forms, per the advisory; it did not cover ext:: shell commands.
- Listing remotes does not run the helper, so no command execution is described.
- The 2026.12.18 release is stated as patched; the fix was not independently tested and is not an observed held control.

## Related records

- Related record: [mcp-server-git-tab-remote-name-host-credential-redaction-bypass-ghsa-wvv2-676g-r57j](../mcp-server-git-tab-remote-name-host-credential-redaction-bypass-ghsa-wvv2-676g-r57j/README.md)
- Related record: [mcp-server-git-repo-path-environment-expansion-error-disclosure-ghsa-f33v-89w7-f9vc](../mcp-server-git-repo-path-environment-expansion-error-disclosure-ghsa-f33v-89w7-f9vc/README.md)
- Related record: [mcp-server-git-repository-lfs-config-program-execution-ghsa-6663-fm5v-gqm5](../mcp-server-git-repository-lfs-config-program-execution-ghsa-6663-fm5v-gqm5/README.md)

## Scoring disposition

Cn-3 remains unscored. Evidence classification: Advisory. The modelcontextprotocol/servers maintainers' repository advisory GHSA-3vc8-qc33-7g2j (published 2026-12-18) states that in mcp-server-git from 2026.11.4 before 2026.12.18, git_remote runs remote URLs through redact_url, which strips transport prefixes and redacts the remainder as a URL, so when a remote uses an ext:: shell command no URL pattern matches and the full command and any credential arguments are returned in plain text to the model. It states that git remote -v prints the raw remote string without running the helper, that git_remote carries readOnlyHint true so MCP clients typically run it without user confirmation, and that the earlier fix for GHSA-wvv2-676g-r57j does not cover ext:: commands. The reporter's proof of concept, published in the advisory, shows a synthetic token in an ext:: remote returned unredacted by git_remote on 2026.12.11. No deployment observation, exploitation or victim is published. The MCP tool surface is the AI component on the path, and the advisory states the credential enters the model's context and client or provider logs. Tool output disclosing secrets into model context is routed to Cn-3, as for the admitted GHSA-wvv2-676g-r57j record, as a candidate only. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-19), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-19) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-19); that product, identifier and keyword search is a dated negative, not universal absence. The candidate routes (Cn-3) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with the reporter's synthetic proof of concept, together with a fix release, does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–7.9** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-3):** Control beaten. The redaction function processed each remote address, but a helper command that is not a URL matched none of its patterns and passed unredacted. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3vc8-qc33-7g2j): GHSA-3vc8-qc33-7g2j (published 2026-12-18): Summary.
- **Reach:** Anyone. The leak needs no attacker: the model calls a read-only tool that clients usually run without asking, on a repository whose remote holds a credential. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3vc8-qc33-7g2j): GHSA-3vc8-qc33-7g2j: Details section.
- **Impact:** Data or action. The proof of concept returned a made-up access token in plain text to the model for both fetch and push. [Source](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3vc8-qc33-7g2j): GHSA-3vc8-qc33-7g2j: Proof of concept, Actual output; Impact section; patched versions field.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [modelcontextprotocol/servers repository security advisory GHSA-3vc8-qc33-7g2j — mcp-server-git: git_remote leaks credentials in ext:: remote-helper commands (published 2026-12-18)](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3vc8-qc33-7g2j)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
