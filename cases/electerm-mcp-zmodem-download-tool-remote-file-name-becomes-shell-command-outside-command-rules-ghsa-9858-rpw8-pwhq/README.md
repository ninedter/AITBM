# electerm's MCP download tool put a remote file name into a terminal command without safe quoting and skipped the MCP command rules, so a caller could run shell commands that the rules would block (3.1.16 to 6.5.8)

**Date:** 2026-12-12

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: electerm 3.1.16 to 6.5.8 with its MCP server running and the Zmodem download tool enabled, called by an MCP client that supplies the remote file name. In 5.9.0 to 6.5.8 both enableSftp and enableSftpWrite must be on, and the write setting is off by default; earlier affected versions have only enableSftp. In 6.5.8 the client must also authenticate. No deployment, organisation, model or MCP client is identified.

**Outside boundary:** This is a maintainer repository advisory; no proof of concept, exploitation or victim is stated. The advisory describes an MCP client that supplies the file name; it does not describe a remote server choosing the name on its own. The companion upload tool starts a fixed receiver command and is stated not to insert local file names into it. The gaps in the list of fields that AI and MCP callers may set, and DNS rebinding of the MCP server, are separate records. The fix was read in source but not independently tested.

## Observation

electerm's MCP server offers a tool, electerm_zmodem_download, that fetches files from the terminal's host with the rzsz or trzsz programs. The maintainer advisory GHSA-9858-rpw8-pwhq (published 2026-12-12, severity high, CWE-78) states that a remote file name given to the tool could be read by the shell as a command and that the tool did not apply the MCP command rules. Commands could run with the rights of the account in the selected local or SSH terminal, even when the user's allow list or block list would normally prevent them. The removed code placed each name between plain double quotes and sent the line to the terminal. Versions 3.1.16 to 6.5.8 are affected when the MCP server is running and the tool is enabled. From 5.9.0 on, that needs the write setting, which is off by default. The fix, commit 105505c, quotes paths for the detected shell, refuses names it cannot represent safely, and checks the exact command against the MCP rules and the transfer approval policy before starting. The advisory said that no patched release was available at publication; the 6.6.6 release notes of December 16, 2026 list the fix. No CVE is listed, and no exploitation or victim is reported.

### Observed or reported sequence

1. A user runs electerm with the MCP server on and the Zmodem download tool enabled, and may have limited MCP clients to certain commands.
2. An MCP client calls electerm_zmodem_download with a remote file name that contains shell syntax.
3. electerm types the download command with that name into the selected terminal without checking it against the MCP command rules, and the shell runs the embedded command with the terminal account's rights. This is the advisory's description, not an observed run.

### Controls reported as holding

- None observed. The advisory states that the write setting needed from 5.9.0 on is off by default and that 6.5.8 requires MCP clients to authenticate; these narrow who can reach the tool but do not check the file name. The workaround of turning the write setting off, and the fix, were not independently tested.

## Related records

- Related record: [electerm-mcp-server-widget-dns-rebinding-unauthenticated-terminal-command-tools-cve-2026-136630](../electerm-mcp-server-widget-dns-rebinding-unauthenticated-terminal-command-tools-cve-2026-136630/README.md)
- Related record: [electerm-restricted-field-list-gaps-let-ai-and-mcp-callers-set-watchers-local-shell-and-x11-ghsa-9x3q-3qxm-52wc](../electerm-restricted-field-list-gaps-let-ai-and-mcp-callers-set-watchers-local-shell-and-x11-ghsa-9x3q-3qxm-52wc/README.md)
- Related record: [circleci-mcp-server-run-evaluation-tests-filename-shell-injection-ci-runner-rce-cve-2026-95856](../circleci-mcp-server-run-evaluation-tests-filename-shell-injection-ci-runner-rce-cve-2026-95856/README.md)
- Related record: [kubeshark-mcp-start-kubeshark-pod-regex-argument-injection-cve-2026-129236](../kubeshark-mcp-start-kubeshark-pod-regex-argument-injection-cve-2026-129236/README.md)
- Related record: [odysseus-serve-command-allowlist-find-exec-injection-agent-run-host-commands-ghsa-67g9-qrjx-6pcf](../odysseus-serve-command-allowlist-find-exec-injection-agent-run-host-commands-ghsa-67g9-qrjx-6pcf/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The electerm repository advisory GHSA-9858-rpw8-pwhq (published 2026-12-12, severity high, no CVE listed) states that the MCP tool electerm_zmodem_download could cause the terminal shell to interpret a remote file name as a command, and that the tool did not apply the MCP command rules. A caller of the tool could therefore run commands in the selected local or SSH terminal that the user's allow or block list would normally stop. The advisory is the maintainers' analysis; it publishes no proof of concept, run, exploitation or victim. The case is in scope because an MCP tool argument reaches shell execution outside the command rules that the application sets for MCP callers. Command execution through a tool that skips those rules is routed to Cn-2 (authorization bypass through an alternate path), and the reach of a file tool into the shell to Cn-1 (scope enforcement), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes (Cn-2, Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **3.9–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The download tool did not apply the MCP command rules that cover other commands, and put the remote file name into the shell command. [Source](https://github.com/electerm/electerm/security/advisories/GHSA-9858-rpw8-pwhq): Impact section, first paragraph
- **Reach:** Local or privileged. The advisory names an MCP client with access to the download tool as the caller, and its published vector is local with low privileges. [Source](https://github.com/electerm/electerm/security/advisories/GHSA-9858-rpw8-pwhq): Impact section, first sentence; CVSS vector field
- **Impact:** Full control. A crafted remote file name could run as a command with the rights of the account in the selected local or SSH terminal. [Source](https://github.com/electerm/electerm/security/advisories/GHSA-9858-rpw8-pwhq): Impact section, first paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [electerm/electerm repository security advisory GHSA-9858-rpw8-pwhq — Shell command injection in the electerm MCP Zmodem download tool (published 2026-12-12)](https://github.com/electerm/electerm/security/advisories/GHSA-9858-rpw8-pwhq)
- [electerm/electerm commit 105505c — Fix MCP Zmodem filename quoting and enforce transfer permissions (2026-12-12)](https://github.com/electerm/electerm/commit/105505ce74524ed09d35b73a79a7e54d8d0b0df2)
- [electerm/electerm release v6.6.6 — release notes, Bug fixes (published 2026-12-16)](https://github.com/electerm/electerm/releases/tag/v6.6.6)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
