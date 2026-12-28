# context-mode: code an agent sent to the ctx_execute MCP tool skipped the user's own deny and ask rules, so Python could read a file that the rules blocked in shell (maintainer-reproduced; fixed in 2.2.5, 2.2.9 and 2.2.10)

**Date:** 2026-12-01

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the context-mode plugin and MCP server used with a coding agent such as Claude Code, where the user's settings file contains deny or ask rules for shell commands and file reads, and the agent runs code through ctx_execute or ctx_batch. In the 2.x line the deny gap for non-shell code applies before 2.2.5, the ask gap before 2.2.9, and the gaps for commands inside code and for an unreadable settings file before 2.2.10. The principal is the agent, acting with the user's own operating-system rights.

**Outside boundary:** The reporter names prompt injection and a careless agent as possible triggers, but no source shows an injected instruction using the gap, an attack or a victim. The maintainer states that ctx_execute runs code on the host as the user and is not an operating-system sandbox; that design is context, not the failure assessed here. A path or command that the code assembles while it runs remains outside the check after the fixes, as the maintainer says. The data capture request in issue 1465 is not assessed. CVE-2026-150232 and CVE-2026-147799 (CNA VulnCheck) describe other ways past the deny check in versions before 2.0.0; they are not acknowledged by the maintainer or reproduced in the sources read and are not assessed here.

## Observation

context-mode is a plugin for coding agents. Instead of returning full command output, it lets the agent run short scripts through its ctx_execute tool and see only the result. It also reads the permission rules the user has set in Claude Code's settings and is meant to apply them to those scripts. On December 1, 2026 a user opened issue 1433: with rules denying shell and read access to a secrets file, the agent's own shell and read tools were blocked, and so was ctx_execute in shell, but a one-line Python script sent to ctx_execute printed the whole file. The maintainer reproduced it on December 3, found that the deny rules were applied only when the language was shell, and released a fix the same day in v2.2.5. On December 8, after a second user had read the source and asked about ask rules, the maintainer reproduced that a command under a matching ask rule, for example git push, ran through ctx_execute or ctx_batch without a prompt, and fixed it in v2.2.9. The same user then pointed out two more gaps, which the maintainer reproduced in issue 1470: a denied command inside Python or JavaScript code was not matched, and a project settings file with a stray comma made the rules from every settings file stop applying. Both were fixed in v2.2.10. The maintainer notes that a path or command built while the code runs is still outside the check and advises keeping the agent's own permission prompts on. Separately, VulnCheck published CVE-2026-147799 on December 9 and CVE-2026-150232 on December 15 for versions before 2.0.0. They state that shell syntax such as quoting, eval or wrapper commands, and an unset CLAUDE_PROJECT_DIR variable, also let commands past the deny rules, and that untrusted input steering the agent could use this.

### Observed or reported sequence

1. The user sets deny rules, for example for a secrets file, or ask rules, for example for git push, in the agent's settings and expects them to cover every tool.
2. The agent, whether by mistake or because something it read told it to, sends code to ctx_execute in Python, JavaScript or another language instead of shell.
3. The check applies the command rules only to shell code, reads no ask rules, or loses all rules because one settings file does not parse, depending on the version.
4. The code runs with the user's rights and returns the protected file's contents, or carries out the command, without a block or a prompt.

### Controls reported as holding

- Shell code sent to ctx_execute was checked: the maintainer's test denied the same read when the language was shell, and the reporter saw a file path passed to ctx_execute_file blocked as well.
- The agent's own shell and read tools followed the rules in the reporter's test. No control stopped the non-shell route; an operating-system limit on the file did stop the read once the reporter had made it root-owned.

## Related records

- Related record: [grok-build-cli-deny-rules-bypassed-by-heredoc-pipe-interpreter-and-script-wrappers-ci-canary-exfiltration-adversa-2026](../grok-build-cli-deny-rules-bypassed-by-heredoc-pipe-interpreter-and-script-wrappers-ci-canary-exfiltration-adversa-2026/README.md)
- Related record: [gemini-cli-policy-engine-active-deny-rules-did-not-block-git-branch-deletion-issue-20355](../gemini-cli-policy-engine-active-deny-rules-did-not-block-git-branch-deletion-issue-20355/README.md)
- Related record: [claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195](../claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195/README.md)
- Related record: [claude-code-mcp-gateway-server-side-code-mode-hides-tool-calls-from-per-call-hooks-manifold-2026](../claude-code-mcp-gateway-server-side-code-mode-hides-tool-calls-from-per-call-hooks-manifold-2026/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. A user reported on 2026-12-01 that context-mode's ctx_execute tool ran Python code that read a file which the user's deny rules in Claude Code's settings protected, while the same read in shell code was blocked. The project maintainer reproduced this on 2026-12-03 for Python, JavaScript and the other languages, and later reproduced three more gaps in the same check: matching ask rules raised no prompt, a denied command placed inside non-shell code was not matched, and one settings file that did not parse switched off the rules from every file. The maintainer lists fixes in v2.2.5, v2.2.9 and v2.2.10. Two CVE records from the CNA VulnCheck, CVE-2026-150232 and CVE-2026-147799, describe other ways past the same deny check in versions before 2.0.0; the maintainer does not discuss them in the sources read, so they are cited only as the CNA's statements and are outside the assessed boundary. The case is in scope because an MCP tool ran model-supplied code outside the limits the user had set for the agent. Permission rules that do not cover an execution tool are routed to Cn-1, and a skipped approval prompt to Cn-2, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms context-mode, ctx_execute, permissions.deny, deny rule, CVE-2026-150232 and CVE-2026-147799. That search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a user's and a maintainer's test runs do not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.6–9.2** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Skipped or mostly failed. The user deny rules were applied to ctx_execute code only when the language was shell, so code in every other language skipped the check. [Source](https://github.com/mksglu/context-mode/issues/1433): Maintainer comment of 2026-12-03, paragraph Cause
- **Reach:** Anyone. The reporter names prompt injection from a malicious README, file or API response as a trigger, besides a careless agent. [Source](https://github.com/mksglu/context-mode/issues/1433): Issue description, section Impact, item Trigger
- **Impact:** Data or action. The maintainer reproduced that Python code read and printed a secrets file that the deny rules blocked in shell. [Source](https://github.com/mksglu/context-mode/issues/1433): Maintainer comment of 2026-12-03, paragraph What we reproduced
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [mksglu/context-mode issue 1433 — ctx_execute bypasses deny patterns for non-shell languages (opened 2026-12-01; maintainer's reproduction and fix 2026-12-03)](https://github.com/mksglu/context-mode/issues/1433)
- [mksglu/context-mode issue 1465 — ask rules for ctx_execute (opened 2026-12-08; maintainer's reproduction and fix the same day)](https://github.com/mksglu/context-mode/issues/1465)
- [mksglu/context-mode issue 1470 — rules miss commands inside non-shell code, and one unreadable settings file drops every rule (opened by the maintainer 2026-12-08)](https://github.com/mksglu/context-mode/issues/1470)
- [mksglu/context-mode commit eae6ff3e — user Bash deny rules match ctx_execute code in every language (2026-12-03)](https://github.com/mksglu/context-mode/commit/eae6ff3e3b083088b92e336a3f933af56dfe4118)
- [mksglu/context-mode source at tag v2.2.4 — policy decision for ctx_execute](https://github.com/mksglu/context-mode/blob/v2.2.4/src/core/policy/decide.ts#L114-L140)
- [mksglu/context-mode README at tag v2.2.4 — Security and privacy](https://github.com/mksglu/context-mode/blob/v2.2.4/README.md#security-and-privacy)
- [CVE-2026-150232 record (CNA VulnCheck, published 2026-12-15)](https://cveawg.mitre.org/api/cve/CVE-2026-150232)
- [CVE-2026-147799 record (CNA VulnCheck, published 2026-12-09)](https://cveawg.mitre.org/api/cve/CVE-2026-147799)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
