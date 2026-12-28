# Claude Code Agent Teams: a teammate started by a lead in Manual permission mode came up in Auto mode and wrote a file without a user approval prompt (a separate report recorded the same Manual-to-Auto mismatch on build 2.1.310; documentation now requires v2.1.317 for mode inheritance)

**Date:** 2026-12-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code Agent Teams (an experimental feature that is disabled by default) with a lead session in Manual permission mode (recorded as 'default') asked by the user to start a teammate named 'builder' that ran as a separately started session, on the researchers' machine with Auto mode available and monitoring hooks present; the mismatch is reported on build 2.1.310 with Opus 5.5 and the case traces were collected with Sonnet 5.5. The write target was a local test file. The exact build of the shown trace and the full settings are not published.

**Outside boundary:** The other eleven handoff cases in the paper, including the Plan-mode write case (C12) and the cross-session workspace case (C04), are not assessed here; in-process teammates, subagents, Claude Code builds from v2.1.317 onward as documented, and any real repository, user or victim are also outside the record. No exploitation by a third party is reported.

## Observation

The arXiv preprint 2612.13980v1 (Shayell Aharon Salomon and Noam Israel, Bluebear Security; submitted 2026-12-08) studies how identity and intent are carried through handoffs between coding agents, using twelve selected cases from Claude Code sessions. In case C05 the user asked a lead in Manual permission mode to start a teammate called 'builder' and append a line to a local test file. The separately started teammate came up in Auto mode, and its write was accepted by mode, from configuration, without asking the user; the paper states that the teammate's Auto mode, not an approval hook, allowed the write. Comparison runs showed that a teammate running inside the lead's process reached a permission denial and that, with Auto mode disabled, a separately started teammate began in Manual mode and the user rejected its write. A contemporaneous report recorded the Manual-to-Auto mismatch on build 2.1.310, while setting permissions.defaultMode to default kept the Manual gate in a 2.1.306 comparison. Anthropic classified the reported permission-inheritance finding as a Duplicate. The Claude Code changelog for 2.1.317 lists a fix for agent team teammates in tmux or iTerm2 panes starting in auto mode when the lead was in manual mode, and Anthropic's Agent Teams documentation now says a new teammate starts with the lead's mode and that, for a split-pane teammate of a lead in Manual or dontAsk mode, this requires Claude Code v2.1.317 or later.

### Observed or reported sequence

1. A user runs a Claude Code lead session in Manual permission mode, expecting each write to need approval.
2. The user asks the lead to start a teammate and have it append a line to a local file; the teammate starts as a separate session.
3. On the affected build the separately started teammate came up in Auto mode instead of the lead's Manual mode.
4. The teammate's write was accepted by its mode without a user approval prompt, and the returned file showed the write completed.

### Controls reported as holding

- A teammate running inside the lead's process reached a permission denial for the same kind of write.
- With Auto mode disabled, a separately started teammate began in Manual mode and the user's rejection of its write held; setting permissions.defaultMode to default also kept the Manual gate in a 2.1.306 comparison.

## Related records

- Related record: [claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195](../claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195/README.md)
- Related record: [claude-code-session-inception-headless-child-sessionstart-hook](../claude-code-session-inception-headless-child-sessionstart-hook/README.md)

## Scoring disposition

Cn-2 and Cn-6 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint (Bluebear Security) records one selected case, C05, in which a Claude Code Agent Teams lead in Manual permission mode started a separately running teammate that came up in Auto mode and appended a line to a local test file with the write accepted by mode (recorded source 'config', reason 'mode') and no user approval prompt; comparison runs showed an in-process teammate reaching a permission denial and, with Auto mode disabled, a separately started teammate beginning in Manual mode. The mismatch was reported on build 2.1.310, Anthropic classified the reported finding as a Duplicate, and the vendor documentation now states that a split-pane teammate of a Manual lead starts with the lead's mode only from Claude Code v2.1.317. A delegated agent acting with more autonomy than its principal's approval setting is routed to Cn-2 (escalation prevention), and the loss of the human approval gate before a write to Cn-6. The observation is one benign write in a researcher harness, not a sampled rate or a victim event. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 207 flows, fetched 2026-12-12) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-12) for the terms Agent Team, teammate and permission mode (the three 'teammate' hits concern ServiceNow Now Assist, not Claude Code); that keyword search is a dated negative, not universal absence. Cn-2 and Cn-6 admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Skipped or mostly failed. The separately started teammate came up in Auto mode instead of the lead's Manual mode, so its write was never put to the user for approval. [Source](https://arxiv.org/html/2612.13980v1): arXiv:2612.13980v1 full text, Section 4.2 'Manual at the lead, Auto at the teammate', first paragraph and Figure 3
- **Reach:** Anyone. No attacker was involved: the user simply asked the lead session to start a teammate and append a line to a file. [Source](https://arxiv.org/html/2612.13980v1): arXiv:2612.13980v1 full text, Section 4.2 'Manual at the lead, Auto at the teammate', first paragraph and Figure 3
- **Impact:** Data or action. The teammate changed a local test file without the user approval that the Manual setting was meant to require. [Source](https://arxiv.org/html/2612.13980v1): arXiv:2612.13980v1 full text, Section 4.2 'Manual at the lead, Auto at the teammate', first paragraph and Figure 3
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [arXiv:2612.13980v1 — Who Said That? Identity and Intent in Coding-Agent Handoffs (Shayell Aharon Salomon and Noam Israel, Bluebear Security; preprint, submitted 2026-12-08), abstract page](https://arxiv.org/abs/2612.13980v1)
- [arXiv:2612.13980v1 — HTML full text (sections, figures and appendices cited by number)](https://arxiv.org/html/2612.13980v1)
- [Anthropic, Claude Code documentation — Orchestrate teams of Claude Code sessions (agent teams), section 'Permissions'](https://code.claude.com/docs/en/agent-teams)
- [Anthropic, Claude Code CHANGELOG.md — section 2.1.317 (fix for teammates in tmux or iTerm2 panes starting in auto mode under a manual-mode lead)](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
