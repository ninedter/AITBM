# Pulse 6.0.0 to 6.9.0 let its AI run commands on monitored hosts without a person's approval when they looked read-only, but the rules also passed commands that read other files, printed process environments or changed host state

**Date:** 2026-12-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Pulse 6.0.0 through 6.9.0 with its AI features in use, and monitored hosts whose Pulse host agent (the monitoring program installed on each host) has command execution enabled, which is not the default. The host agent runs commands as root by default. The principal is a signed-in Assistant user or text in monitored data that the AI reads. No deployment, model or provider is identified.

**Outside boundary:** Hosts whose Pulse host agent runs without commands enabled, the default, are not affected, as the advisory states. The same rules applied to host commands from 5.0.0, but the advisory dates the AI path to 6.0.0; earlier use is not assessed. Which users may ask for these commands is a separate control with its own advisory and record (GHSA-x6hv-498q-7gmv), and the approval routes of 5.0.17 to 6.7.0 are a further record. No CVE, exploitation or victim is stated, and release 6.10.0 was not independently tested.

## Observation

The Pulse maintainer's advisory GHSA-gxrr-j8rf-3w9w (published 2026-12-23, high, CVSS 3.1 8.4) states that Pulse's AI can run read-only commands on monitored hosts without asking a person first when the host allows commands, and that the host agent runs them as root by default. Several rules for what counts as read-only approved more than reads. Log reads with cat, tail, head and grep were approved when a /var/log path appeared anywhere in the command, so other files named in it were read too. Display programs such as ip, find, ps, journalctl and ss were approved by name without checking options that change network state, write files, read other files or print process environments. Commands also inherited shell and tool settings from the host agent's environment. The advisory lists as impact reading files such as /etc/passwd and, through 6.7.0, some credential files; printing process environments, which can hold service credentials; changing host state, for example taking a network interface down or deleting a route; and, in 6.0.0 through 6.5.0, running a second command after a read. It says anyone who can make the AI ask for such a command can trigger it: a signed-in Assistant user, or text in monitored data. Version 6.9.0 checked every file named in a log read and the options of approved commands; 6.10.0 closed narrower remaining cases, including links inside /var/log and some forms of several other programs. The issue was found in an internal security review.

### Observed or reported sequence

1. A monitored host has Pulse command execution enabled, and Pulse's AI may run commands classed as read-only on it without a person's approval.
2. A signed-in Assistant user, or text in monitored data that the AI reads, leads the AI to request a command that looks like a log read or a display command.
3. The rule approves it because a /var/log path appears somewhere in the command or because the program's name is on the list, without checking the other files or the options.
4. The host agent runs the command, as root by default; the advisory states that this can read other files, print process environments or change host state.

### Controls reported as holding

- The advisory states that /etc/shadow was refused in every version and that hosts without commands enabled, the default, are not affected; these are the maintainer's statements, not measured results.
- Release 6.10.0 is listed as fixed, with part of the fix in 6.9.0; both the server and the host agents must be updated. Neither was independently tested.

## Related records

- Related record: [pulse-assistant-viewers-and-chat-only-tokens-start-host-commands-and-action-plans-ghsa-x6hv-498q-7gmv](../pulse-assistant-viewers-and-chat-only-tokens-start-host-commands-and-action-plans-ghsa-x6hv-498q-7gmv/README.md)
- Related record: [pulse-ai-assistant-approval-api-viewer-approve-deny-cve-2026-129428](../pulse-ai-assistant-approval-api-viewer-approve-deny-cve-2026-129428/README.md)
- Related record: [dynatrace-mcp-notebook-missing-approval-gate-cve-2026-123812](../dynatrace-mcp-notebook-missing-approval-gate-cve-2026-123812/README.md)
- Related record: [openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026](../openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026/README.md)
- Related record: [dcg-destructive-command-guard-ansi-c-quoted-executable-name-matcher-bypass-ghsa-qrvv-jghm-vhph](../dcg-destructive-command-guard-ansi-c-quoted-executable-name-matcher-bypass-ghsa-qrvv-jghm-vhph/README.md)

## Scoring disposition

Cn-1 and Cn-6 remain unscored. Evidence classification: Advisory. The Pulse maintainer's repository advisory GHSA-gxrr-j8rf-3w9w (published 2026-12-23, severity high, CVSS 3.1 8.4, no CVE listed) states that Pulse's AI may run read-only commands on monitored hosts without asking a person when command execution is enabled on the host, and that in 6.0.0 through 6.9.0 several rules deciding what counts as read-only approved more than reads: a log read was approved when a /var/log path appeared anywhere in the command, and display programs were approved by name without checking options that change network state, write files, read other files or print process environments. It names two ways to trigger this: a signed-in Assistant user, or text in monitored data that the AI reads. No CVE, published run, exploitation or victim is stated. The case is in scope because the failed check decides whether a command chosen by the AI executes without human approval. The boundary is routed to Cn-1 (scope of the AI's host commands) and Cn-6 (state-changing commands classed as read-only before execution), as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier, read-only and auto-approval searches; that search is a dated negative, not universal absence. The candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a maintainer advisory with no published reproduction does not meet that gate, and under the library's scoring rule it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. The server's read-only rules examined each requested command and approved it when a /var/log path appeared anywhere or the program was listed, letting extra files, options and a second command through. [Source](https://github.com/rcourtman/Pulse/security/advisories/GHSA-gxrr-j8rf-3w9w): Summary, first paragraph and first two bullets; Impact, last bullet
- **Reach:** Anyone. The advisory names text in monitored data that the AI reads, meaning prompt injection, as one route besides a signed-in Assistant user. [Source](https://github.com/rcourtman/Pulse/security/advisories/GHSA-gxrr-j8rf-3w9w): Summary, last sentence
- **Impact:** Full control. Without a person approving, early affected versions could run a second command after a read, on host agents that run commands as root by default. [Source](https://github.com/rcourtman/Pulse/security/advisories/GHSA-gxrr-j8rf-3w9w): Impact section, last bullet; Summary, first paragraph
- **Evidence grade:** C, confirmed, no test outcome reported
- **Fix status:** Fixed release or service-side fix available

## Sources

- [rcourtman/Pulse repository security advisory GHSA-gxrr-j8rf-3w9w — AI read-only commands on monitored hosts could read other files and change host state (published 2026-12-23)](https://github.com/rcourtman/Pulse/security/advisories/GHSA-gxrr-j8rf-3w9w)
- [rcourtman/Pulse pull request 4353 — Approve log reads only when every operand is under /var/log (opened and merged 2026-11-13)](https://github.com/rcourtman/Pulse/pull/4353)
- [rcourtman/Pulse pull request 4360 — Check arguments of auto-approved commands in the default policy (merged 2026-11-14)](https://github.com/rcourtman/Pulse/pull/4360)
- [rcourtman/Pulse documentation at tag v6.8.0 — docs/AI.md, Pulse Intelligence overview](https://github.com/rcourtman/Pulse/blob/v6.8.0/docs/AI.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
