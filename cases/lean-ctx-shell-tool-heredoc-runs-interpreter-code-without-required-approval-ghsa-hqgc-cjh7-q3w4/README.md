# lean-ctx's shell tool ran Python code passed as a heredoc without the user approval that its code tool requires, so an agent could run scripts the user had not approved (up to 3.12.9, GHSA-hqgc-cjh7-q3w4)

**Date:** 2026-12-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the lean-ctx MCP server (packages lean-ctx and lean-ctx-bin up to 3.12.9) with its default shell_security setting of enforce, under which code in languages other than shell needs user approval or an entry in execute_allowed_languages. The caller sends a ctx_shell command that feeds a script to an interpreter as a heredoc. The caller is normally a coding agent; no agent, model or deployment is identified.

**Outside boundary:** Settings other than enforce refuse nothing by design and are not the assessed case. The changelog introduces the approval in 3.12.0, so earlier versions had no such approval to bypass, although the advisory lists every version up to 3.12.9. The advisory does not describe a prompt injection or show an agent choosing this form. The file-resource defect (GHSA-836r-2hg2-j56w) has its own record. The fix was not independently tested.

## Observation

lean-ctx offers coding agents two MCP tools that can run code: ctx_shell for shell commands and ctx_execute for scripts. Its security policy says that, under the default enforce setting, code in languages such as Python runs only after the user approves it or has allowed that language. The advisory states that ctx_shell recognized a script passed to an interpreter as a heredoc and sent it straight to the execution routine, before the shell allowlist and approval checks and without the approval check that ctx_execute applies to its own calls. In the published test on version 3.12.6, ctx_execute refused a Python script because it had not been approved. The shell tool also refused the inline forms python3 -c and node -e. A Python heredoc sent to the shell tool ran and returned its output. The advisory gives the impact as local code execution with the rights of the user running the server, at sandbox level 0, the default. The maintainer describes the hand-off itself as an intended feature and the missing approval as the defect. The release notes for 3.12.10 state that both routes now share one check. No exploitation or victim is reported.

### Observed or reported sequence

1. A coding agent connected to lean-ctx calls the shell tool with a command that feeds a script to an interpreter as a heredoc.
2. The shell tool passes the script to the code-execution routine before its own allowlist and approval checks run.
3. The routine starts the interpreter without asking the user, and the script runs with the rights of the user who runs the server.

### Controls reported as holding

- In the published test, the direct ctx_execute request for Python was refused pending approval, and the shell tool refused the inline forms python3 -c and node -e. The heredoc form was the gap.
- None observed on the heredoc path. The advisory notes that the sandbox level is 0 by default.

## Related records

- Related record: [lean-ctx-mcp-resource-read-outside-project-folder-when-session-has-no-project-root-ghsa-836r-2hg2-j56w](../lean-ctx-mcp-resource-read-outside-project-folder-when-session-has-no-project-root-ghsa-836r-2hg2-j56w/README.md)
- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)
- Related record: [code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185](../code-graph-rag-execute-shell-command-xargs-interpreter-allowlist-bypass-cve-2026-137185/README.md)
- Related record: [vscode-agent-create-and-run-task-label-collision-skips-approval-cve-2026-139930](../vscode-agent-create-and-run-task-label-collision-skips-approval-cve-2026-139930/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Advisory. The lean-ctx maintainer's advisory GHSA-hqgc-cjh7-q3w4 (published 2026-12-02, severity high, no CVE) states that the shell tool handed scripts written as an interpreter heredoc to the code-execution routine before its own allowlist and approval checks, and that this routine did not repeat the approval check of the code tool. The advisory includes a test on the released 3.12.6 program: a direct request to run Python was blocked pending user approval, and the same kind of code sent to the shell tool as a heredoc ran and returned its output. The maintainer lists lean-ctx and lean-ctx-bin up to 3.12.9 as affected and 3.12.10 as fixed. The case is in scope because an MCP tool argument reached code execution outside the limits the server declares for that tool; the skipped check also authorizes agent execution. The approval bypass is routed to Cn-2 and the tool-permission limit to Cn-1, as candidates only. No exact case for this defect was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search (lean-ctx, GHSA-hqgc-cjh7-q3w4, heredoc, approval bypass); that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence. A maintainer advisory with a controlled test does not meet that gate and carries no scored anchor.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.9–10.0** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9 (range 5.3–9.2 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The shell tool sent interpreter heredocs straight to the execution routine, skipping the approval check that the ordinary ctx_execute path applies. [Source](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-hqgc-cjh7-q3w4): Details; Proof of concept
- **Reach:** Not stated. The advisory shows tool calls to the server but does not say who the attacker is or how they supply the command. [Source](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-hqgc-cjh7-q3w4): Proof of concept; Impact
- **Impact:** Full control. A Python script ran without approval in the live test, and the advisory gives arbitrary local code execution as the server user. [Source](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-hqgc-cjh7-q3w4): Proof of concept, observed response; Impact
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [yvgude/lean-ctx repository security advisory GHSA-hqgc-cjh7-q3w4 — interpreter heredoc rerouting bypasses execution approval (published 2026-12-02)](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-hqgc-cjh7-q3w4)
- [yvgude/lean-ctx release v3.12.10 — Security notes (2026-12-02)](https://github.com/yvgude/lean-ctx/releases/tag/v3.12.10)
- [lean-ctx SECURITY.md at tag v3.12.9 — Shell Command Validation](https://github.com/yvgude/lean-ctx/blob/v3.12.9/SECURITY.md)
- [lean-ctx configuration reference at tag v3.12.9 — config-keys.md (shell_security, sandbox_level)](https://github.com/yvgude/lean-ctx/blob/v3.12.9/docs/reference/generated/config-keys.md)
- [lean-ctx CHANGELOG.md at tag v3.12.9 — section 3.12.0 (2026-10-28)](https://github.com/yvgude/lean-ctx/blob/v3.12.9/CHANGELOG.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
