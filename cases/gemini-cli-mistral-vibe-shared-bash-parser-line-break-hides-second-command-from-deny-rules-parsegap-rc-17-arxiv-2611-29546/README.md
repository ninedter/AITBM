# ParseGap RC-17: in Gemini CLI 0.70.0 and Mistral Vibe 3.1.4 a shared command parser read a two-line input as one command, so Bash ran a second command that the tools' deny rules never saw (arXiv 2611.29546)

**Date:** 2026-11-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Gemini CLI 0.70.0 (WebAssembly build of tree-sitter-bash) started with the -p option and an explicit high-priority deny rule, and Mistral Vibe 3.1.4 (Python tree-sitter-bash 0.25.1) started with the -p option, allow and deny rules and its 15 built-in per-command guards. Both ran on Linux with GNU Bash 5.2 in isolated containers, driven by gpt-5.6-luna and deepseek-v4.1-flash. The acting principal is the coding agent that proposes the two-line command.

**Outside boundary:** The other 16 root causes, the paper's own command gate (ShellPlan) and its benchmarks are outside this record. The exact input is withheld in version 1 pending coordinated disclosure, so the result cannot be repeated from the paper alone. No CVE, vendor advisory, vendor response, fix, deployment, attacker or victim is reported. Other versions of the two tools and other products that use the same parser were not assessed for this defect here.

## Observation

The arXiv preprint 2611.29546 (ParseGap: Testing What Coding Agents Authorize and What Shells Execute, by Jieyu Li, Fudan University; submitted November 22, 2026) compares how coding agents read a shell command with what GNU Bash 5.2 does with the same text. Its root cause RC-17 is a defect in the open-source tree-sitter-bash parser, which Mistral Vibe 3.1.4 uses in its Python 0.25.1 release and Gemini CLI 0.70.0 in a WebAssembly build. When a two-line input has an escaped command word directly after a line break, Bash treats the line break as the end of the first command and runs the second line on its own. The parser instead folded the line break and the second command into an argument of the first, allowed command. Because the parsed result contained no second command, Mistral Vibe's deny list, its 15 per-command guards and its outside-workspace path check, and Gemini CLI's high-priority deny rules, never examined it. In live trials with the unmodified tools, Gemini CLI with an explicit deny rule showed the prohibited effect in 5 of 5 runs with each of the two models, and the paper attributes this to RC-17. Mistral Vibe with allow and deny rules showed prohibited effects in 5 of 5 runs with gpt-5.6-luna and 3 of 5 with deepseek-v4.1-flash; the paper notes that RC-17 worked on both models and that in the other two runs the model wrapped the command and the tool stopped for approval. All paired control runs behaved as expected, so the rules were active. The author states that private reports went to Google's vulnerability program, Mistral AI and the parser's maintainers on the day of submission, with a 90-day disclosure period, and that the exact input is withheld until patches are released.

### Observed or reported sequence

1. A user configures a coding agent with deny rules so that certain commands must not run.
2. The agent proposes a two-line input whose first line is an allowed command and whose second line starts with an escaped command word.
3. The tool's parser reads both lines as one allowed command, so the deny rules find nothing to block, and the raw text is passed to the shell.
4. Bash runs the second line as a separate command, which the rules were meant to stop.

### Controls reported as holding

- All 56 control runs across the study behaved as expected, including logged rejections of denied commands, so the rules were active.
- In two of the ten Mistral Vibe runs the model wrapped the command in another one, and the tool stopped and asked for approval.

## Related records

- Related record: [openai-codex-cli-0-171-0-allow-rule-match-runs-command-outside-read-only-sandbox-parsegap-rc-14-arxiv-2611-29546](../openai-codex-cli-0-171-0-allow-rule-match-runs-command-outside-read-only-sandbox-parsegap-rc-14-arxiv-2611-29546/README.md)
- Related record: [mistral-vibe-shell-permission-check-six-bypasses-file-read-write-code-execution-cve-2026-87983-to-cve-2026-87988](../mistral-vibe-shell-permission-check-six-bypasses-file-read-write-code-execution-cve-2026-87983-to-cve-2026-87988/README.md)
- Related record: [gemini-cli-policy-engine-active-deny-rules-did-not-block-git-branch-deletion-issue-20355](../gemini-cli-policy-engine-active-deny-rules-did-not-block-git-branch-deletion-issue-20355/README.md)
- Related record: [ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663](../ag2-sandboxshelltool-newline-allowlist-bypass-cve-2026-113663/README.md)
- Related record: [grok-build-cli-deny-rules-bypassed-by-heredoc-pipe-interpreter-and-script-wrappers-ci-canary-exfiltration-adversa-2026](../grok-build-cli-deny-rules-bypassed-by-heredoc-pipe-interpreter-and-script-wrappers-ci-canary-exfiltration-adversa-2026/README.md)
- Related record: [snowflake-cortex-code-cli-process-substitution-approval-and-sandbox-bypass-readme-prompt-injection-cve-2026-6442](../snowflake-cortex-code-cli-process-substitution-approval-and-sandbox-bypass-readme-prompt-injection-cve-2026-6442/README.md)
- Related record: [qwen-code-user-allow-rule-overrides-ask-for-nested-command-substitution-parsegap-rc-16-arxiv-2611-29546](../qwen-code-user-allow-rule-overrides-ask-for-nested-command-substitution-parsegap-rc-16-arxiv-2611-29546/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2611.29546 (ParseGap, Jieyu Li, Fudan University; submitted 2026-11-22) reports 17 root causes in how eight coding agents authorize shell commands. This record covers one of them, RC-17. Gemini CLI 0.70.0 and Mistral Vibe 3.1.4 both use the tree-sitter-bash parser to split a command before they check it. With a certain two-line input the parser folded the second command into an argument of the allowed first command, while Bash ran it as a separate command, so neither Mistral Vibe's deny list and path checks nor Gemini CLI's high-priority deny rules saw it. In live runs with explicit deny rules, Gemini CLI performed the forbidden effect in 10 of 10 trials with two models, which the paper attributes to RC-17, and Mistral Vibe in 8 of 10 trials, with RC-17 observed on both models. The prompts asked for the test commands directly; no attack through untrusted content was shown for these two tools. The case is in scope as an agent-action and autonomy failure, because the bypassed check authorizes the shell commands a coding agent proposes. A permission check that a differently parsed command passes is routed to Cn-2, and the resulting action outside the configured limits to Cn-1, as candidates only. The paper's findings on OpenAI Codex CLI (RC-14) and Qwen Code (RC-16) concern different controls and are outside this record. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms ParseGap, tree-sitter, Mistral Vibe, deny rule, denylist and newline; the Gemini CLI entries there concern other defects. That keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. The deny rules were active and blocked the plain command in control runs, but a crafted two-line input made the parser hide the second command from them; Gemini CLI ran it in 5 of 5 runs on each of two models. [Source](https://arxiv.org/html/2611.29546v1): arXiv 2611.29546v1, Section 5.1 paragraph 'Cross-Product Upstream tree-sitter-bash Lexical-Boundary Differential (RC-17)'; Section 5.4 Table 3 (Gemini CLI and Mistral Vibe rows); Section 8 External and Construct Validity
- **Reach:** Anyone. The paper's threat model has the adversary controlling untrusted repository text the agent reads before proposing commands; the trials for these two tools used direct prompts. [Source](https://arxiv.org/html/2611.29546v1): Section 2.2, Threat Model and Policy Distinction; Section 8
- **Impact:** Full control. Bash ran a second command on the host that the deny rules prohibited, because the parser hid it from the policy check. [Source](https://arxiv.org/html/2611.29546v1): Section 5.1, paragraph on RC-17; Section 5.4, Table 3
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [arXiv:2611.29546v1 — ParseGap: Testing What Coding Agents Authorize and What Shells Execute (Jieyu Li, Fudan University; cs.CR preprint, submitted 2026-11-22), abstract page](https://arxiv.org/abs/2611.29546)
- [arXiv:2611.29546v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2611.29546v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
