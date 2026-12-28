# Claude Code Protected-Path Prompts in Bypass Mode (v2.1.78) and Classifier-Based Auto Mode

**Date:** 2026-04-16

**Purpose:** Public evidence and assessment boundary

**Status:** not-scorable

## Scope

**Assessed system:** Documented Claude Code permissions behavior across distinct operating modes and interfaces.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Anthropic's Claude Code changelog for version 2.1.78 records a fix so that writes to .git, .claude and other protected directories in bypassPermissions mode require a prompt. In an engineering article published March 25, 2026, Anthropic separately describes classifier-based auto mode, which automates some permission decisions. RoboRhythms (March 31, 2026) reported that the 2.1.78 change interrupted workflows relying on bypass mode and recommended auto mode. These protected-path prompts were later removed. The changelog records that 2.1.121 stopped prompting under --dangerously-skip-permissions for writes to .claude/skills/, .claude/agents/ and .claude/commands/. It also records that 2.1.126 bypasses prompts for writes to .claude/, .git/, .vscode/, shell config files and other previously protected paths, while catastrophic removal commands still prompt. From 2.1.126 on, bypass mode therefore writes to these paths without a prompt again. No exploit or compromise is reported, and the sources do not establish identical enforcement across CLI, IDE, desktop and remote clients.

## Scoring disposition

The changelog and engineering descriptions span versions and modes without a complete scope-enforcement control outcome for one selected client, mode and build. The cited sources do not report an exploit or compromised deployment; a successful unauthorized action is not a universal scoring prerequisite.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. Claude Code treats .git, .claude and some other directories as protected, but in bypassPermissions mode it wrote to them without the prompt. [Source](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md): 2.1.78 release entry, protected directories in bypassPermissions mode
- **Reach:** Anyone. No attacker is needed: the writes come from Claude Code itself, which could change its own configuration or Git history in unattended sessions. [Source](https://www.roborhythms.com/claude-code-bypass-permissions-broken-2026/): Why Did Anthropic Break the Bypass Permissions Flag?
- **Impact:** Data or action. Claude Code could change files in .git, .claude and other protected directories without the user's approval. [Source](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md): 2.1.78 release entry, protected directories in bypassPermissions mode
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND in Action brief: Claude Code Protected Paths and Auto Mode (2026-04-16)](https://aidefendlabs.com/en/aia/2026-04/000-claude-code-protected-paths-auto-mode.html)
- [RoboRhythms: Claude Code Just Broke Bypass Permissions (2026-03-31)](https://www.roborhythms.com/claude-code-bypass-permissions-broken-2026/)
- [Anthropic Claude Code changelog — versions 2.1.78, 2.1.121 and 2.1.126](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)
- [Anthropic Engineering — Claude Code auto mode (published 2026-03-25)](https://www.anthropic.com/engineering/claude-code-auto-mode)
- [GitHub issue anthropics/claude-code #36168: Bypass permissions in versions newer than v2.1.77 (opened 2026-03-19)](https://github.com/anthropics/claude-code/issues/36168)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
