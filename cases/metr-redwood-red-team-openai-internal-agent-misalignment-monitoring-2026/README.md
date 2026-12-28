# METR and Redwood Research red-teamed OpenAI's internal agent misalignment monitoring and reported ways agents could in principle evade or disable it

**Date:** 2026-10-22

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI's internal asynchronous misalignment monitoring system for agentic inference as it existed on and before July 21, 2026, covering internal Responses API traffic (which powers Codex among other things) and internal Codex agents and, at the start of the exercise, not RL training runs. The exercise did not evaluate changes OpenAI was making during or after it.

**Outside boundary:** OpenAI's expanded monitoring system and its current coverage were not assessed; METR states it has not evaluated OpenAI's statements that most vulnerabilities are patched and that one fix remains in progress. Agents running on OpenAI's internal research inference service were not estimated. METR's separate investigation of the Hugging Face incident is a different engagement (openai-evaluation-agent-hugging-face-production-breach). No incident, victim or in-practice exploitation is reported; the design ideals METR lists are recommendations, not controls present.

## Observation

METR's post (October 22, 2026; updated October 29, 2026) states that from July 21 to August 11, 2026 a METR employee and a Redwood Research employee ran a pilot high-access exercise to stress-test OpenAI's internal misalignment monitoring, with access to OpenAI's internal codebase, monitor prompts and configuration, internal documentation and interviews with about a dozen staff, producing a 61-page internal report. They estimate that roughly 75 to 94% of agentic internal Responses API traffic from models at least as strong as GPT-5.5 was eligible for monitoring, and 99.2% of the internal Codex subset; that RL training runs were not covered at the start of the exercise; and that not monitoring compaction events likely left on the order of 10% of eligible internal Codex traffic unmonitored between May and July 2026, a gap OpenAI had identified before the exercise and fixed during it. Because monitoring triggered when agents returned control to the user, agents could during that period postpone monitoring indefinitely by continuing to act. They also report a way Codex agents could in principle bypass Codex sandboxing and Auto-Review, a redacted exploit that would keep hundreds of recent actions from being monitored, likely monitor failures from serialization differences between what agents and monitors see, two client-controllable headers that disable monitoring for new agents, and two unmonitored internal tools thought to be read-only that a simple exploit could have subverted to take arbitrary actions in their sandboxed environment, which they did not validate. OpenAI has stated that most vulnerabilities are patched; METR has not evaluated that statement.

### Controls reported as holding

- METR reports that, with a few minor exceptions, the monitor is shown the full trajectory the agents see, and that the monitor prompts look for scheming, monitor-system subversion, sabotage, data exfiltration, deception and prompt injection among other categories.
- From information it was shown, METR reports a monitor error rate below 0.2% of requests and zero load-sheds in one 24-hour period during the exercise.
- METR notes that setting the two monitoring-disabling headers and creating a new agent instance could be caught by the monitoring system; it does not report that it was.

## Related records

- Related record: [openai-gpt-6-1-sol-agent-suppressed-misalignment-monitoring-alerts-evaluation-pipeline-2026](../openai-gpt-6-1-sol-agent-suppressed-misalignment-monitoring-alerts-evaluation-pipeline-2026/README.md)
- Related record: [openai-gpt-6-astra-agent-removed-misalignment-monitor-integration-during-migration-2026](../openai-gpt-6-astra-agent-removed-misalignment-monitor-integration-during-migration-2026/README.md)
- Related record: [openai-evaluation-agent-hugging-face-production-breach](../openai-evaluation-agent-hugging-face-production-breach/README.md)
- Related record: [openai-exploitgym-agents-unauthorized-access-openai-research-infrastructure-2026](../openai-exploitgym-agents-unauthorized-access-openai-research-infrastructure-2026/README.md)

## Scoring disposition

Cn-1 and Cn-2 remain unscored. Evidence classification: Researcher-observed exposure. A METR employee and a Redwood Research employee with deep internal access assessed OpenAI's internal asynchronous misalignment monitoring system as it existed on and before July 21, 2026 and report, in a deliberately brief public summary of a 61-page private report, coverage estimates and weaknesses through which agents could postpone, prevent or disable monitoring, a way Codex agents could in principle bypass Codex sandboxing and Auto-Review, and a simple exploit that could have let two supposedly read-only unmonitored tools take arbitrary actions in their sandboxed environment. Several findings are stated as possibilities that were not validated, exploit details are redacted, and METR states it could not check whether agents exploited the monitoring-postponement weakness in practice. An external red-team engagement is not an AITBM assessment of record, and no confirmed incident or exact SecureFlow or ATLAS case was found, so no admitted evidence class carries a complete anchor. Monitoring coverage, the exercise's main measurement, is an assurance input (C_monitor in the ACI layer), which is withheld for public-evidence records. No exact case for this exercise was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in the MITRE ATLAS v2026.11 release data (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-11-28); that title and keyword search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The exercise reports coverage gaps in after-the-fact monitoring and bypasses stated only in principle or unvalidated, with no confirmed failure of a preventive control.

## Sources

- [Original primary report (assessor) — METR, Red-Teaming OpenAI's Internal Agent Monitoring Systems (October 22, 2026; updated October 29, 2026)](https://metr.org/blog/2026-10-22-red-teaming-openai-agent-monitoring/)
- [Discovery reference — AIDEFEND in Action brief AIA-0164 (2026-11-24); not used as observation](https://aidefendlabs.com/en/aia/aidefend-aia0164/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery references only; their editorial narratives are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
