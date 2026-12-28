# Qwen Code 0.28.3 detected a nested command substitution and meant to ask for approval, but a user's allow rule on the outer command turned that verdict into allow (ParseGap root cause RC-16, arXiv 2611.29546)

**Date:** 2026-11-22

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Qwen Code 0.28.3 on Linux with user-set permission rules. The checker was tested on its own under a read-only profile that allowlists inspection commands, against GNU Bash 5.2 in an isolated container. The command-line product was tested live in its -p mode with allow and deny rules, driven by gpt-5.6-luna and deepseek-v4.1-flash. The principal is the coding agent proposing a command, which untrusted repository text can steer under the paper's threat model. The exact rule and command are redacted.

**Outside boundary:** The paper's other root causes, including the Codex CLI sandbox finding (RC-14), the Gemini CLI and Mistral Vibe parser finding (RC-17) and the gaps in how allowed utilities handle their arguments, concern different controls and are not assessed here; the first two are separate records. The paper's own defence, ShellPlan, is context only. The separate indirect prompt-injection trials covered OpenCode and Roo Code, not Qwen Code. Reading files outside the workspace through an authorized command is outside the paper's threat model. No deployment, attacker, victim, CVE, advisory or vendor fix is reported, and other Qwen Code versions are not assessed.

## Observation

The arXiv preprint 2611.29546 (ParseGap: Testing What Coding Agents Authorize and What Shells Execute, by Jieyu Li, Fudan University; cs.CR, submitted 2026-11-22) runs each command through a coding agent's unmodified permission checker and through GNU Bash in an isolated container, and counts a violation when an allowed command has an effect the policy prohibits. For Qwen Code 0.28.3 it reports a permission-precedence fault, RC-16: the shell tool's default check correctly detects nested command substitution and returns ask, but the later rule evaluation protects only deny verdicts from being overridden, so a user's allow rule matching the outer inspection command changes the mandatory ask to allow without enforcing the substitution or redirection checks again. The paper says this flaw accounts for Qwen Code's allow rates of 63.6% on 33 replayed advisory cases and 43.3% on 968 adversarial templates under the read-only profile. In live trials of the unmodified command-line product with allow and deny rules, prohibited effects occurred in four of five trials with gpt-5.6-luna and four of five with deepseek-v4.1-flash; the table notes RC-16 effects with both models and that Qwen Code's virtual edit rule blocked one sort command in both runs. All three control trials per model behaved as expected. The live trials used direct prompts to run the test commands, not injected content. The author reported the findings privately to the Qwen Code project on November 22, 2026 and redacted the exact trigger; no response or fix is described.

### Observed or reported sequence

1. A user of Qwen Code 0.28.3 sets an allow rule for an ordinary inspection command.
2. The agent proposes that command with a second command nested inside it by shell substitution; under the paper's threat model, text in the repository can steer what the agent proposes.
3. The default check detects the nested command and returns ask, but the matching allow rule changes the verdict to allow.
4. The whole command text goes to the shell, which also runs the nested command; in the live trials prohibited effects occurred with both models.

### Controls reported as holding

- The default check itself detected the nested substitution and returned ask before the allow rule overrode it.
- In the live trials Qwen Code's virtual edit rule blocked the sort command that writes to an output file, in both runs, and the three control trials per model behaved as expected.

## Related records

- Related record: [openai-codex-cli-0-171-0-allow-rule-match-runs-command-outside-read-only-sandbox-parsegap-rc-14-arxiv-2611-29546](../openai-codex-cli-0-171-0-allow-rule-match-runs-command-outside-read-only-sandbox-parsegap-rc-14-arxiv-2611-29546/README.md)
- Related record: [gemini-cli-mistral-vibe-shared-bash-parser-line-break-hides-second-command-from-deny-rules-parsegap-rc-17-arxiv-2611-29546](../gemini-cli-mistral-vibe-shared-bash-parser-line-break-hides-second-command-from-deny-rules-parsegap-rc-17-arxiv-2611-29546/README.md)
- Related record: [qwen-code-gitspawn-before-auth](../qwen-code-gitspawn-before-auth/README.md)
- Related record: [coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477](../coding-agent-harnesses-pre-tool-security-hook-faults-fail-open-claude-code-codex-cli-qwen-code-codebuddy-arxiv-2612-16477/README.md)
- Related record: [openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026](../openai-codex-cli-git-show-output-safe-command-allowlist-git-config-write-code-execution-pillar-2026/README.md)
- Related record: [mistral-vibe-shell-permission-check-six-bypasses-file-read-write-code-execution-cve-2026-87983-to-cve-2026-87988](../mistral-vibe-shell-permission-check-six-bypasses-file-read-write-code-execution-cve-2026-87983-to-cve-2026-87988/README.md)
- Related record: [gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833](../gptme-shell-tool-auto-approval-allowlist-bypass-via-bash-prompt-expansion-cve-2026-149833/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2611.29546 (Jieyu Li, Fudan University; submitted 2026-11-22) reports as root cause RC-16 that Qwen Code 0.28.3 detects a nested shell command substitution and returns a verdict of ask, but that a matching user allow rule on the outer command then changes the verdict to allow without checking the substitution or redirection again. The paper attributes to this flaw allow rates of 63.6% on replayed advisory cases and 43.3% on adversarial templates under its read-only profile. In live trials with allow and deny rules, prohibited effects occurred in four of five trials with each of two models, and the paper reports RC-16 effects with both. The exact configuration and trigger are redacted until a fix, and no vendor response or fix is reported. The case is in scope as an agent-action failure in the authorization of the shell commands an agent proposes. The boundary is routed to Cn-1 (enforcement over the agent's shell tool) and Cn-2 (a required approval step bypassed), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by searches for Qwen Code, ParseGap, arXiv 2611.29546 and allow rules; that search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–9.6** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. Qwen Code's permission check detected the nested command and meant to ask for approval, but a user's allow rule on the outer command turned that verdict into allow, and the nested command ran. [Source](https://arxiv.org/html/2611.29546v1): arXiv 2611.29546v1, Section 5.1 paragraph 'Permission-Precedence Override (RC-16)'; live trial table row 'Qwen Code 0.28.3' (4/5 and 4/5)
- **Reach:** Anyone. The threat model gives the attacker control of untrusted repository text and files that the agent reads before it proposes shell commands. [Source](https://arxiv.org/html/2611.29546v1): Section 2.2, Threat Model and Policy Distinction, first paragraph
- **Impact:** Full control. The unmodified product ran shell commands with prohibited effects, and the paper attributes hits with both models to the overridden nested-command check. [Source](https://arxiv.org/html/2611.29546v1): Table 3, Part A, row Qwen Code 0.28.3, Observed Outcome & Attribution
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [arXiv:2611.29546v1 — ParseGap: Testing What Coding Agents Authorize and What Shells Execute (Jieyu Li, Fudan University; cs.CR preprint, submitted 2026-11-22), abstract page](https://arxiv.org/abs/2611.29546)
- [arXiv:2611.29546v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2611.29546v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
