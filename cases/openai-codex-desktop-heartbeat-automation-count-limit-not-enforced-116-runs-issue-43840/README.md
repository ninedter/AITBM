# Codex Desktop automation limited to 17 hourly runs woke the agent 116 times in under seven days until its user paused it, by the user's own log count; later user reports describe one-time automations running again (openai/codex issue 43840)

**Date:** 2026-09-08

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Codex Desktop 26.825.4187.0 with bundled codex-cli 0.150.0-alpha.12.2 on Windows 11 Home (build 26200, x64), running a heartbeat automation that wakes an existing conversation on the schedule FREQ=HOURLY;INTERVAL=1;COUNT=17. The reporter omits the plan and the task contents; the model and permission settings are not stated. The principal is the scheduler acting for the signed-in user. The later reports concern Codex Desktop for macOS 26.1013.40934 and a Windows build whose version was not verified, each with COUNT=1.

**Outside boundary:** The roughly 12-hour period without progress and the Codex error that the reporter also mentions are not attributed to the run limit, by the reporter or here. How much usage the extra runs consumed is not established. Other Codex reports that these issues mention, namely issue 43525 (a control-queue problem), issue 19094 (a display problem for a one-run schedule) and issue 58455 (described as a separate similar incident), were not read for this record and are not included. No attacker, data exposure or harmful action is reported.

## Observation

On September 8, 2026 a user reported on the openai/codex issue tracker that a Codex Desktop heartbeat automation limited to 17 hourly runs had kept firing. The user's inspection of the conversation log counted 116 heartbeat messages, the first at 00:44 UTC on September 2 and the last at 14:47 UTC on September 8, 2026; copies in compacted history and tool text were excluded from the count. The saved rule still said COUNT=17, and the automation stopped when the user paused it. The user also saw depleted usage and about 12 hours without repository progress, but states that the report does not claim the schedule fault caused the stall. The issue was still open without a comment when read on December 24, 2026. Two later issues describe the same kind of failure with a limit of one run. Issue 55576 (October 20, 2026) reports that a heartbeat on macOS build 26.1013.40934 ran on October 19 and again on October 20, and that the second time the agent recognised that the work was already complete. Issue 58616 (November 1, 2026) reports a one-time heartbeat on Windows that fired on October 30, October 31 and November 1, with runs interrupted at the usage limit and an estimated, unverified loss of nearly 10 US dollars in tokens. On December 12, 2026 another user commented there that scheduler functions taken from build 26.1209.2770.0 kept a normally completed one-time heartbeat from running again, but that error handling could make a used-up heartbeat due again; that user says the cause of the earlier repeats still needs verification. A study of public coding-agent incidents (arXiv 2611.40089, November 29, 2026) lists issue 43840 as one of three cases in its sample where a hard control did not hold, and notes that the count rests on the reporter's own audit.

### Observed or reported sequence

1. The user saves a heartbeat automation in Codex Desktop that should wake the same conversation hourly and stop after 17 runs.
2. The scheduler keeps waking the agent after the seventeenth run, although the saved rule still contains COUNT=17.
3. The agent receives 116 heartbeat messages over more than six days, until the user notices and pauses the automation by hand.

### Controls reported as holding

- Pausing the automation by hand stopped it. The stored run limit did not.
- In issue 55576 the agent recognised on the unwanted second run that the work was already complete and took no deployment action; that was the model's behaviour, not an enforced limit.

## Related records

- Related record: [coding-agent-harnesses-context-compaction-self-induced-livelock-pi-hermes-openhands-opencode-codex-cli-openclaw-arxiv-2612-29384](../coding-agent-harnesses-context-compaction-self-induced-livelock-pi-hermes-openhands-opencode-codex-cli-openclaw-arxiv-2612-29384/README.md)
- Related record: [codewhale-automation-auto-approve-default-true-recurring-approval-bypass-cve-2026-83817](../codewhale-automation-auto-approve-default-true-recurring-approval-bypass-cve-2026-83817/README.md)
- Related record: [cowagent-scheduled-agent-task-ignores-read-only-conversation-permission-mode-cve-2026-135786](../cowagent-scheduled-agent-task-ignores-read-only-conversation-permission-mode-cve-2026-135786/README.md)

## Scoring disposition

Cn-7 remains unscored. Evidence classification: Confirmed incident, confirmed by the affected user only. In openai/codex issue 43840 a user of Codex Desktop 26.825.4187.0 on Windows 11 reports that a same-thread heartbeat automation saved with the rule FREQ=HOURLY;INTERVAL=1;COUNT=17 delivered 116 heartbeat messages between September 2 and September 8, 2026, counted from the thread's own log, and stopped only when it was paused by hand. Two later issues from other users report the same kind of failure for a limit of one: issue 55576 (macOS build 26.1013.40934, a second delivery the next day) and issue 58616 (Windows, three deliveries on consecutive days). All three issues were open with no maintainer reply when read on 2026-12-24, and a study of public coding-agent incidents that includes issue 43840 grades its evidence as the reporter's account only. A stored run limit that did not end the agent's scheduled execution is routed to Cn-7. The incident class is one that Cn-7 admits, but no complete anchor is established: the reports do not document which other limits applied to the account or task, and the reporter mentions a usage allowance that ran out, so they do not settle whether no governing bound existed or only a provider-level one; no Resource Boundary Violation Rate or Loop Termination Failure Rate over trials is published. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms heartbeat, RRULE, automation run limit and Codex; the Codex and heartbeat entries there concern other behaviour. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.1–8.3** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.1 (range 4.1–5.5 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-7):** Not stated. A heartbeat automation saved with a limit of 17 hourly runs kept firing, and the reporter counted 116 runs; the report says this is an observed sequence, not an isolated scheduler test, and gives no cause. [Source](https://github.com/openai/codex/issues/43840): 'What issue are you seeing?' paragraphs 1-2, and 'What steps can reproduce the bug?' last line: 'This is an observed production sequence, not yet a minimal isolated scheduler test.'
- **Reach:** Anyone. No attacker is involved: the user's own scheduled automation kept running in normal use after its run limit was used up. [Source](https://github.com/openai/codex/issues/43840): 'What steps can reproduce the bug?' steps 1-4
- **Impact:** Degraded. The agent was woken 116 times instead of 17, about 99 unrequested runs, until the user paused the automation to prevent further unintended usage. [Source](https://github.com/openai/codex/issues/43840): 'What issue are you seeing?' paragraph 2 ('116 actual user heartbeat messages') and 'Additional information' first bullet ('paused to prevent additional unintended usage')
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Workaround only

## Sources

- [Victim report — openai/codex issue 43840, [Windows Desktop] Heartbeat automation ignores RRULE COUNT=17 and ran 116 times (opened 2026-09-08)](https://github.com/openai/codex/issues/43840)
- [Later user report — openai/codex issue 55576, [macOS] One-shot heartbeat with COUNT=1 runs again the next day (opened 2026-10-20)](https://github.com/openai/codex/issues/55576)
- [Later user report — openai/codex issue 58616, One-time Codex automation triggered on three consecutive days despite COUNT=1 (opened 2026-11-01)](https://github.com/openai/codex/issues/58616)
- [User analysis — comment on openai/codex issue 58616 testing scheduler functions from build 26.1209.2770.0 (2026-12-12)](https://github.com/openai/codex/issues/58616#issuecomment-7650280944)
- [Secondary study — arXiv:2611.40089v1, Losing and Reclaiming Control (Ting Yan, 2026-11-29), HTML full text](https://arxiv.org/html/2611.40089v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
