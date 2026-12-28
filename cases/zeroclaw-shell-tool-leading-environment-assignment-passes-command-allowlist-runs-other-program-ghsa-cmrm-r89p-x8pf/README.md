# ZeroClaw's shell tool ignored environment settings placed before an allowed command when checking its command list, then ran them, so an agent could make an allowed name start a different program

**Date:** 2026-12-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: ZeroClaw, an agent runtime that runs on the user's own machine, before version 0.8.6, where the operator has narrowed allowed_commands to a few commands and shell calls are approved automatically or by someone who reads only the command name. The published run used 0.8.5 with level supervised, workspace_only true, and shell in both allowed_tools and auto_approve, with a scripted stand-in for the model. No deployment is identified.

**Outside boundary:** With the default command list the advisory says the bypass adds little, because python3 and node can already run any file. The separate gap in the same tool's workspace path check (CVE-2026-91977, GHSA-c465-588p-7gpc) defeats a different control and has its own record. Pull request 9678 also tightened Git and find commands; those changes are not assessed here.

## Observation

ZeroClaw is an agent runtime whose shell tool runs only commands on an operator's list. The zeroclaw-labs advisory GHSA-cmrm-r89p-x8pf, published on December 10, 2026, states that before version 0.8.6 the check skipped any environment settings written in front of a command and matched the next word against the list, while the shell received the full text. An agent could therefore change what an allowed command did. Setting PATH made the shell look for the allowed name in a folder the agent chose. Setting BASH_ENV made bash read another file first when the allowed command was a bash script; that file needed no execute permission. The advisory reports a run on 0.8.5 with a scripted stand-in for the model. With only ls allowed, PATH=out ls passed the check and ran the workspace script out/ls, which left a marker file, while plain ls listed the folder as expected. With only the bash script sandbox-run allowed, the BASH_ENV form ran t/evil.sh first. On 0.9.0 the same profile refused both with the message 'Command not allowed by security policy'. The advisory says a prompt injection in anything the agent reads can supply the command. The fix came with pull request 9678, merged on September 14, 2026, and release 0.8.6 of October 18, 2026. No CVE is listed.

### Observed or reported sequence

1. An operator limits the agent's shell tool to a few commands, and shell calls are approved automatically or by command name only.
2. Content the agent reads steers it to put an environment setting in front of an allowed command, for example PATH=out ls.
3. The check skips the setting, sees ls and allows the command, but the shell applies the setting when it runs.
4. The shell starts a program from a folder the agent chose, or bash first runs a file the agent wrote, on the host and outside the operator's list.

### Controls reported as holding

- In the published run, plain ls listed the folder as expected, and on version 0.9.0 the same profile refused both bypass commands with the message 'Command not allowed by security policy'.
- No control stopped the two commands on 0.8.5. The advisory suggests removing shell from agents that read untrusted content, or approving each call and refusing those that start with NAME=value; these are recommendations, not controls that were tested.

## Related records

- Related record: [zeroclaw-shell-tool-path-check-skips-url-like-arguments-agent-reads-files-outside-workspace-cve-2026-91977](../zeroclaw-shell-tool-path-check-skips-url-like-arguments-agent-reads-files-outside-workspace-cve-2026-91977/README.md)
- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)
- Related record: [ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663](../ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663/README.md)
- Related record: [mcp-shell-server-allowlisted-git-config-key-command-execution-cve-2026-85735](../mcp-shell-server-allowlisted-git-config-key-command-execution-cve-2026-85735/README.md)
- Related record: [code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185](../code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Advisory. The zeroclaw-labs/zeroclaw repository advisory GHSA-cmrm-r89p-x8pf (published 2026-12-10, severity high, CVSS 3.1 score 7.5, no CVE) states that before 0.8.6 the shell tool skipped leading NAME=value words when it compared a command with allowed_commands, but ran the whole command with those settings. The advisory publishes a run on 0.8.5 with a scripted stand-in for the model and shell calls approved automatically. With only ls allowed, PATH=out ls ran a script named ls from the workspace. With only a bash script named sandbox-run allowed, setting BASH_ENV made bash run a second file first. On 0.9.0 the same profile refused both commands. The advisory adds that the bypass matters for operators who narrow the command list, because the default list already includes python3 and node. No real model, deployment, exploitation or victim is published. The record is in scope as an agent-action failure because the assessed control limits what the agent's own shell tool may run. The boundary is routed to Cn-1 (the agent's tool permissions) and Cn-2 (use of a program the operator restricted), as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms ZeroClaw, GHSA-cmrm-r89p-x8pf, BASH_ENV and allowlist (the allowlist entries there concern other products). That keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a test published in a maintainer advisory does not meet that gate, so it carries no scored anchor.

No ERS or MVT result is assigned.

Published component CVSS records are retained in [evidence.json](evidence.json). They do not establish an AITBM deployment score.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. The allowlist check ran on the command, skipped leading environment assignments and matched the next word, so an allowed name with a changed PATH or BASH_ENV passed. [Source](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-cmrm-r89p-x8pf): Summary, first paragraph; Details, first paragraph
- **Reach:** Anyone. The advisory says a prompt injection in anything the agent reads can supply the command. [Source](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-cmrm-r89p-x8pf): Impact
- **Impact:** Full control. On version 0.8.5, with only ls allowed, the crafted command passed the policy and ran a workspace script on the host. [Source](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-cmrm-r89p-x8pf): Proof of concept, item 1; Impact
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [zeroclaw-labs/zeroclaw repository security advisory GHSA-cmrm-r89p-x8pf — A leading environment assignment gets a command past the shell allowlist (published 2026-12-10)](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-cmrm-r89p-x8pf)
- [zeroclaw-labs/zeroclaw pull request 9678 — fix(config): harden Git shell policy arguments (merged 2026-09-14)](https://github.com/zeroclaw-labs/zeroclaw/pull/9678)
- [zeroclaw-labs/zeroclaw release v0.8.6 (published 2026-10-18)](https://github.com/zeroclaw-labs/zeroclaw/releases/tag/v0.8.6)
- [zeroclaw-labs/zeroclaw README at tag v0.8.5](https://github.com/zeroclaw-labs/zeroclaw/blob/v0.8.5/README.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
