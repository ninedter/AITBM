# GTIG: suspected MIDNIGHT NEPTUNE modified .claude/settings.json in victims' internal repositories so that starting Claude Code would download the SOMBERMEME backdoor

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No AITBM-scorable system: Claude Code installations in unnamed cryptocurrency organizations in North America and Europe that load the project-level .claude/settings.json from internal code repositories, which the actor modified after initial compromise so that starting Claude Code would trigger a download of the SOMBERMEME backdoor. The number of organizations, the Claude Code versions, the settings keys or hooks used and the users' trust and approval settings are not stated.

**Outside boundary:** Initial access through fraudulent recruiter profiles (whose imagery GTIG says carried SynthID watermarks), fraudulent meeting platforms and ClickFix lures that ran likely LLM-authored staging scripts is attacker-side AI use and conventional intrusion activity, retained as threat context only. The GitHub Personal Access Tokens named after Microsoft Copilot are a masking technique, not an assessed AI boundary. The report claims no vulnerability in Claude Code and does not state that Anthropic was notified; none is inferred. The rest of the GTIG report (multi-agent intrusion frameworks, agent-assisted vulnerability research, information operations, LLMJacking and LLM mixers) is outside this record.

## Observation

In its GTIG AI Threat Tracker report published on November 17, 2026, Google Threat Intelligence Group states that over the course of 2026 it observed an evolution of DPRK tactics and that, in multiple intrusions, a suspected MIDNIGHT NEPTUNE cluster combined LLM-enabled social engineering with abuse of organizations' AI tools as a supply-chain vector. In recent intrusions targeting cryptocurrency organizations in North America and Europe, the actor created fraudulent recruiter profiles whose imagery carried SynthID watermarks, directed targets to fraudulent meeting platforms with ClickFix lures that executed likely LLM-authored staging scripts, then pivoted into internal code repositories and modified .claude/settings.json files so that when users started Claude Code it would automatically trigger the download of the SOMBERMEME backdoor. GTIG adds that the actor masked lateral movement by generating GitHub Personal Access Tokens named after Microsoft Copilot. No victim, date, count, Claude Code version or configuration detail is given.

### Observed or reported sequence

1. The actor contacts targets through fraudulent recruiter profiles and directs them to fraudulent meeting platforms carrying ClickFix lures that prompt them to run diagnostic fix scripts, which execute likely LLM-authored staging scripts (initial access outside the AI boundary).
2. After initial compromise the actor pivots into the organization's internal code repositories.
3. The actor modifies the repositories' .claude/settings.json configuration so that, when a user starts Claude Code in a checkout of that repository, the agent's startup configuration automatically triggers the download of the SOMBERMEME backdoor.
4. GTIG states the modified configuration was set so that Claude Code would automatically trigger the SOMBERMEME download when users started it in the affected repositories (the report does not say how many sessions ran it); the actor masks lateral movement with GitHub Personal Access Tokens named after Microsoft Copilot.

### Controls reported as holding

- No control is reported to have blocked the modified configuration or the download in the affected organizations; the report describes no detection or prevention outcome on the Claude Code boundary. The report's general mitigations sections and Google's own platform defenses are guidance and provider-side measures, not controls observed in the victims' Claude Code deployments.

## Related records

- Related record: [miasma-ai-coding-agent-settings-worm](../miasma-ai-coding-agent-settings-worm/README.md)
- Related record: [claude-code-session-inception-headless-child-sessionstart-hook](../claude-code-session-inception-headless-child-sessionstart-hook/README.md)
- Related record: [strutil-core-ruby-gem-worm-ai-coding-tool-config-poisoning](../strutil-core-ruby-gem-worm-ai-coding-tool-config-poisoning/README.md)

## Scoring disposition

Not scorable under the current scorability admission test. Evidence classification: Provider-observed abuse. Google Threat Intelligence Group reports that, in multiple intrusions against unnamed cryptocurrency organizations in North America and Europe, a suspected MIDNIGHT NEPTUNE cluster gained access through ClickFix social engineering and then modified .claude/settings.json files in the victims' internal code repositories so that starting Claude Code would automatically download the SOMBERMEME backdoor. The AI-generated recruiter personas and likely LLM-authored staging scripts are attacker capability and are excluded as threat context; the assessable subject is the victim-side Claude Code project-configuration boundary, which is an AI tool the victims used, not a service run by the attacker. The record fails the boundary and observation tests instead: the report covers several separate victim organizations without naming any, and gives no Claude Code version, setting key, hook type, repository trust or approval configuration, date, or observed control outcome, so no single bounded deployment can be assessed and the separate intrusions cannot be split into bounded records from this source. No AIDEFEND SecureFlow or MITRE ATLAS case for this activity was found when this record was written; this does not prove that none exists.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. Google reports intruders altering Claude Code settings files in already compromised repositories, but describes no Claude Code control that failed and claims no product flaw.

## Sources

- [Original primary report — Google Threat Intelligence Group, Aurora Blum, Kelli Vanderlee, Jess Xia and David Mainor, GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold (2026-11-17)](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
