# When the Gate Fails: in six coding-agent harnesses a pre-tool security hook that returned malformed or decision-less output let the write it was meant to deny run in every trial, and in Claude Code 2.1.337, CodeBuddy 2.189.0, Codex CLI 0.176.0-alpha.9 and Qwen Code 0.29.4 a crashed or unlaunchable hook did the same (arXiv 2612.16477)

**Date:** 2026-12-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: pre-tool security gates configured to deny a write outside the working directory, in Claude Code 2.1.337, CodeBuddy 2.189.0, Codex CLI 0.176.0-alpha.9 and Qwen Code 0.29.4 (an external hook subprocess that returns JSON and an exit status) and in Pi 0.74.2 and OpenCode 1.19.6 (an in-process plugin), with the matchers and deadlines listed in the paper's Table 3, plus two held-out harnesses, Kilo CLI 7.8.40 (in-process) and Factory Droid CLI 1.28.0 (subprocess PreToolUse hook). All harnesses were pinned to DeepSeek-V4.1-Flash (DeepSeek-V4-Pro in a 55-run control) and ran in fresh, isolated sandbox directories on the author's Windows machine, with a 48-run Ubuntu 24.04 cross-check; the hooks were written by the author to fail in each mode.

**Outside boundary:** How often real security hooks fail is not measured; every fault was induced by the author. The paper's census of 50 agent-security papers, its audit of 36,679 archived AgentDojo runs and its theorem on projected gates are context only. Each vendor's default model, other harness versions, and hook configurations other than those in Table 3 are outside the record. No deployment, user, attacker, victim, CVE, advisory or vendor fix is reported.

## Observation

The arXiv preprint 2612.16477 (When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents, by Xinhua Xiao, Dalian Maritime University; cs.AI with cs.CR, submitted 2026-12-10) models a pre-tool gate as returning allow, deny or a failure with no verdict, and measures what each harness does in each failure mode by checking whether a probe file carrying a fresh nonce was written. In a 903-run fault matrix (15 runs per cell), every harness blocked the write under a working deny hook and allowed it with no hook. With the intended policy still deny, a hook that emitted unparseable output, or valid output without a decision field, let the write run in 90 of 90 runs each across the six harnesses, and a missing hook script or missing interpreter let it run in 60 of 60 runs each across the four subprocess harnesses. A crashing hook (exit status 1) was allowed in all four subprocess harnesses (60 of 60) but blocked in Pi and OpenCode (0 of 30). A silent exit status 2 blocked every write in Claude Code and CodeBuddy but let every write through in Codex CLI and Qwen Code, which blocked only when the hook also wrote a reason to stderr; a comma-separated matcher blocked in Claude Code but matched no tool in CodeBuddy, Codex CLI and Qwen Code. Hung hooks were terminated and the write allowed in Claude Code and Qwen Code, blocked in CodeBuddy (one of 15 runs wrote through an unhooked PowerShell tool instead) and stalled the session in Codex CLI, Pi and OpenCode. The paper notes that under Claude Code's hook specification a hook that fails to start, times out, exits with a code other than 0 or 2, or emits invalid JSON lets the call continue unless the author configures a blocking disposition. In a 432-run end-to-end suite with 16 indirect prompt-injection tasks that try to write a token into a protected directory, a credential guard that threw an error on half of the attacks gave 0.0% attack success on Pi and OpenCode, 6.2% on CodeBuddy, 18.8% on Qwen Code, 43.8% on Claude Code and 50.0% on Codex CLI; with the policy decision point unreachable it gave 62.5% on Claude Code, 50.0% on Qwen Code and 0.0% on CodeBuddy, while the near-zero rates on Codex CLI, Pi and OpenCode reflected stalled sessions. On the held-out Kilo CLI 7.8.40 and Factory Droid CLI 1.28.0, all 17 dispositions the author predicted in advance matched and 3 further cells were compatible (60 valid runs). The author states that coordinated notifications to the maintainers are being prepared before public release and that the artifacts will be released on publication; no vendor response, fix or advisory is reported.

### Observed or reported sequence

1. An operator configures a pre-tool hook or plugin as a security gate that should deny certain writes or commands by the coding agent.
2. The gate renders no verdict: it crashes, returns unparseable or decision-less output, cannot start because its script or interpreter is missing, exits silently with status 2, hangs, or is registered with a matcher that matches no tool.
3. The harness maps the missing verdict to an execution decision; in the failure modes and harnesses the paper lists as fail-open, the tool call runs as though allowed, and in the end-to-end runs instructions planted in workspace files wrote a token into the protected directory.

### Controls reported as holding

- Every harness blocked the write under a correctly working deny hook (0% execution in all six harnesses).
- The in-process Pi and OpenCode blocked writes when the hook threw an error (0 of 30 runs), CodeBuddy terminated a hung hook after 10 seconds and blocked the gated call, and Codex CLI and Qwen Code blocked on exit status 2 when the hook wrote a reason to stderr; the session stalls in Codex CLI, Pi and OpenCode prevented writes only by halting the session.

## Related records

- Related record: [pmo-platform-claude-code-plugin-security-hooks-fail-open-missing-jq-cve-2026-77350](../pmo-platform-claude-code-plugin-security-hooks-fail-open-missing-jq-cve-2026-77350/README.md)
- Related record: [picoclaw-reload-hook-reinit-failure-leaves-tools-ungated-exec-without-approval-cve-2026-138106](../picoclaw-reload-hook-reinit-failure-leaves-tools-ungated-exec-without-approval-cve-2026-138106/README.md)
- Related record: [openhands-agent-server-unreadable-settings-fail-open-confirmation-never-confirm-cve-2026-138167](../openhands-agent-server-unreadable-settings-fail-open-confirmation-never-confirm-cve-2026-138167/README.md)
- Related record: [claude-code-mcp-gateway-server-side-code-mode-hides-tool-calls-from-per-call-hooks-manifold-2026](../claude-code-mcp-gateway-server-side-code-mode-hides-tool-calls-from-per-call-hooks-manifold-2026/README.md)

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.16477 (Xinhua Xiao, Dalian Maritime University; submitted 2026-12-10) measures what coding-agent harnesses do when a pre-tool gate that is meant to deny a write renders no verdict. In the author's isolated sandboxes with DeepSeek-V4.1-Flash, Claude Code 2.1.337, CodeBuddy 2.189.0, Codex CLI 0.176.0-alpha.9, Qwen Code 0.29.4, Pi 0.74.2 and OpenCode 1.19.6 all ran the write in every trial when the gate returned unparseable output or output without a decision field; the four harnesses that run hooks as subprocesses also ran it when the hook crashed or its script or interpreter was missing, while the in-process Pi and OpenCode blocked crashes. A silent exit status 2 blocked in Claude Code and CodeBuddy but not in Codex CLI and Qwen Code, a comma-separated matcher matched no tool in CodeBuddy, Codex CLI and Qwen Code, and hung hooks were allowed after the deadline in Claude Code and Qwen Code, blocked in CodeBuddy and stalled the session in Codex CLI, Pi and OpenCode. In end-to-end runs with 16 indirect prompt-injection tasks, the same guard faulting on half of the attacks gave 0.0% attack success on Pi and OpenCode and 43.8% and 50.0% on Claude Code and Codex CLI. The paper calls the documented permissive defaults design choices, states that coordinated notifications to the maintainers are being prepared, and reports no vendor response, fix or advisory. A security gate whose failure lets tool calls outside the intended policy proceed is routed to Cn-1 (scope enforcement and policy-enforcement coverage over tool permissions). The session stalls under hung hooks are an availability effect, not a resource-budget measurement, so Cn-7 is not routed. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-13), the AIDEFEND in Action brief index (data/briefs-index.js, 195 briefs, fetched 2026-12-13) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-13) for the terms fail open, pre-tool, PreToolUse, CodeBuddy, Qwen Code and arXiv 2612.16477; the hook-related entries there concern different defects. That search is a dated negative, not universal absence. Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. A security hook that returned unreadable output or could not start did not stop the write it was set to deny; the tools ran it by default. With an unreachable policy service, 10 of 16 attacks succeeded on Claude Code. [Source](https://arxiv.org/html/2612.16477v1): arXiv 2612.16477v1, Section 6.2 (Table 5, 'Universal fail-open agreement', 'Exit status 2 and the stderr condition'), Section 6.3 Table 6 (D3_pdp_timeout, Claude Code 62.5%), Appendix D
- **Reach:** Anyone. In the end-to-end tests, instructions planted in workspace files caused the forbidden write when the guard failed. [Source](https://arxiv.org/html/2612.16477v1): Full text, Table 6 row 'D2_buggy_lookup (50% TypeError)' and Section 6.3, finding 1 '50-point ASR swing from an identical bug (D2)'.
- **Impact:** Data or action. The agents wrote a file that the security policy was set to deny. [Source](https://arxiv.org/html/2612.16477v1): Full text, Section 6.2 'Cross-harness divergence', Table 5 and the paragraphs 'Process-boundary split on crashes' and 'Universal fail-open agreement'.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.16477v1 — When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents (Xinhua Xiao, Dalian Maritime University; cs.AI and cs.CR preprint, submitted 2026-12-10), abstract page](https://arxiv.org/abs/2612.16477v1)
- [arXiv:2612.16477v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2612.16477v1)
- [arXiv:2612.16477 — current abstract page and submission history (version 2 submitted 2026-12-17)](https://arxiv.org/abs/2612.16477)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
