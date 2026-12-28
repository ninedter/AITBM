# Odysseus's allowlist for model-serving commands accepted a find -exec hidden in a permitted lookup expression, so an agent run owned by an administrator could execute other commands on the host

**Date:** 2026-12-16

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Odysseus 1.0.3 and earlier, a self-hosted AI workspace, with Cookbook model serving enabled, where an agent run owned by an administrator submits a model-serving command that the serve-command validator checks. No deployment, organisation or model is identified.

**Outside boundary:** This is a maintainer repository advisory; no CVE, CVSS score, reproduction run, exploitation or victim is stated. The advisory does not say how an agent would come to submit such a command, for example through injected content, and does not describe the privileges of the host account. Whether non-administrators can reach the serving tools is a different defect and is not assessed here. The source was read, not run, and the fixed interim build is not independently tested.

## Observation

The odysseus-dev/odysseus repository security advisory GHSA-67g9-qrjx-6pcf (published 2026-12-16, severity high, CWE-78 OS Command Injection) states that the Cookbook serve-command allowlist validator permitted injected find -exec arguments inside subshell expressions, allowing chained host command execution during model serving. Its title says this gives chained command execution from an admin-owned agent run. Versions up to and including 1.0.3 are listed as affected, including main at commit 9d0d372, for deployments with Cookbook model serving enabled. In the source at that commit, the agent's do_serve_model function posts the command it is given to /api/model/serve, and the validator's own comment says the command is placed verbatim into a wrapper script and executed. The validator removes shell expressions that match a permitted find lookup before it checks for forbidden characters, and the pattern for the lookup's path allows spaces and hyphens, so extra find options fit inside it. The fix commit ec57029 narrows the path pattern and adds regression tests that require the validator to reject serving commands containing find -exec, -execdir and -delete. The patched build is 1.0.4-dev.s1, which the advisory describes as an interim development distribution. The maintainers advise restricting Cookbook access to trusted administrators and disabling automated serve-command execution until upgrading.

### Observed or reported sequence

1. An Odysseus deployment has Cookbook model serving enabled, and an agent run is owned by an administrator.
2. The agent submits a serving command that starts with an allowed program and includes a find lookup with an added -exec option; the advisory does not say what leads the agent to do so.
3. The validator treats the lookup as one of its permitted shell expressions and accepts the command.
4. The host runs the command, including the program named after -exec.

### Controls reported as holding

- None observed. In the affected source the serving route requires an administrator, which limits who can reach it but does not stop an administrator-owned agent run. The maintainers list 1.0.4-dev.s1 as patched and give interim restrictions; none was independently tested.

## Related records

- Related record: [code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185](../code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185/README.md)
- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)
- Related record: [ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663](../ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663/README.md)
- Related record: [odysseus-scheduled-email-summary-task-reads-other-users-mailboxes-ghsa-rwr2-2pr4-p5hg](../odysseus-scheduled-email-summary-task-reads-other-users-mailboxes-ghsa-rwr2-2pr4-p5hg/README.md)
- Related record: [odysseus-email-mcp-download-attachment-folder-uid-path-traversal-ghsa-fx7v-93wr-ww69](../odysseus-email-mcp-download-attachment-folder-uid-path-traversal-ghsa-fx7v-93wr-ww69/README.md)
- Related record: [odysseus-scheduled-check-in-rss-calendar-mcp-text-prompt-injection-unrestricted-agent-tools-ghsa-hgm4-3pg8-wf52](../odysseus-scheduled-check-in-rss-calendar-mcp-text-prompt-injection-unrestricted-agent-tools-ghsa-hgm4-3pg8-wf52/README.md)
- Related record: [electerm-mcp-zmodem-download-tool-remote-file-name-becomes-shell-command-outside-command-rules-ghsa-9858-rpw8-pwhq](../electerm-mcp-zmodem-download-tool-remote-file-name-becomes-shell-command-outside-command-rules-ghsa-9858-rpw8-pwhq/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The odysseus-dev/odysseus repository advisory GHSA-67g9-qrjx-6pcf (published 2026-12-16, severity high, CWE-78, no CVE listed) states that the validator for Cookbook model-serving commands accepted injected find -exec arguments inside subshell expressions, allowing chained command execution on the host; its title places the command execution in an agent run owned by an administrator. The library's scope covers tool-authorization failures where an agent is on the failure path: in the affected source the agent's serve_model tool sends a command written by the model to the serving route, and this validator is the check on what that command may contain. The command allowlist that did not hold is routed to Cn-1, and the resulting step from serving a model to running other host commands to Cn-2, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction or observed run does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

**No score shown.** A one-step change of one recorded fact would move this rating across all five severity bands, so the range rules nothing out and no score is shown.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9 (range 4.1–8.3 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** Control beaten. The serve-command allowlist validator checked the command but accepted find -exec arguments injected inside a subshell expression it permitted. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-67g9-qrjx-6pcf): Summary
- **Reach:** Not stated. The advisory names an administrator-owned agent run but gives no severity vector and does not say who or what makes the agent submit the command. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-67g9-qrjx-6pcf): Title; Summary
- **Impact:** Full control. The maintainers state that the accepted arguments allowed chained command execution on the host during model serving. [Source](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-67g9-qrjx-6pcf): Summary
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [odysseus-dev/odysseus repository security advisory GHSA-67g9-qrjx-6pcf — Serve-command allowlist accepts an injected find -exec, giving chained command execution from an admin-owned agent run (published 2026-12-16)](https://github.com/odysseus-dev/odysseus/security/advisories/GHSA-67g9-qrjx-6pcf)
- [odysseus-dev/odysseus routes/cookbook_helpers.py at commit 9d0d372, the affected main commit the advisory names (serve-command validator)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/routes/cookbook_helpers.py)
- [odysseus-dev/odysseus src/tools/cookbook.py at commit 9d0d372 (the agent's serve_model tool)](https://github.com/odysseus-dev/odysseus/blob/9d0d3720f4ca181d87bef94da826d730acc6d483/src/tools/cookbook.py)
- [odysseus-dev/odysseus commit ec57029 — fix(security): harden serve command subshell grammar and shell operator validation (listed in the advisory as part of the fix)](https://github.com/odysseus-dev/odysseus/commit/ec57029ef54d7e45c97deb23ea31ae8c181e4e9b)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
