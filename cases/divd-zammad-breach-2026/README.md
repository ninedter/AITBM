# DIVD Zammad breach with reported agent use

**Date:** 2026-09-24

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** No deployment assessed.

**Outside boundary:** AI attribution is qualified; no named model, full autonomy, or AI-system boundary is established.

## Observation

DIVD confirms its ticketing-system breach and describes agent use in the follow-on attack. In its case file as it read when last modified on November 18, 2026, DIVD states that the forensic investigation of the breach has been completed, that the attacker exploited two Zammad zero-day vulnerabilities (CVE-2026-102489 and CVE-2026-102490) and, after obtaining root privileges, used AI agents to continue the attack, citing the volume of activity and artefacts and script comments in which the agents appear to communicate with one another; it reports 990 recovered custom-written payloads and 3,259 recovered output files. On November 25, 2026 DIVD published its full disclosure, stating that the attacker used the agentic offensive framework ARTEX, together with the forensic report prepared by Merlon B.V. (version 1.5, dated November 24, 2026, TLP:CLEAR). The report concludes that the attacker likely used the open-source agentic framework ARTEX, based on the volume of 990 documented custom scripts, script comments resembling a model's reasoning, an attacker-created Zammad account artex.ops@divd.nl and ARTEX job-identifier patterns in file names; that the attacker had a foothold in the network from the perimeter breach on September 21 at 19:27:58 UTC until containment on September 22 at 23:24 UTC (the report says around 26 hours, although these two times are nearly 28 hours apart); that it reached the Zammad database, Jira, Confluence and the CSIRT mailbox but failed to move laterally further; and that 4,121 e-mail addresses, 34 phone numbers and 3 home addresses were exfiltrated. The case page, last modified November 25, 2026, remains marked Open.

## Scoring disposition

The confirmed target was DIVD’s conventional Zammad helpdesk. The victim report associates AI with attacker activity, but does not identify an assessed victim AI workload or its control outcome.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Attacker's AI. The only AI in the report is the attacker's agent framework, and the breached system is a conventional ticketing application.

## Sources

- [Original primary report — DIVD Zammad breach with reported agent use (case file published 2026-09-29; as read when last modified 2026-11-18: forensic investigation completed, Zammad zero-days CVE-2026-102489 and CVE-2026-102490, response and adversary metrics)](https://csirt.divd.nl/cases/DIVD-2026-00014/)
- [DIVD victim update](https://www.divd.nl/newsroom/articles/when-no-if/)
- [Victim update — DIVD CSIRT blog, Full disclosure, especially when it is us (2026-11-25; names the Agentic Offensive Framework ARTEX and links the report page)](https://csirt.divd.nl/2026/11/25/full-disclosure-our-hack/)
- [Forensic report — Merlon B.V. for DIVD, Project Fazant: Investigating the breach of DIVD's internal network (version 1.5, 2026-11-24, TLP:CLEAR, 209 pages)](https://csirt.divd.nl/downloads/DIVD-2026-00014/DIVD-2026-00014-forensics-report.pdf)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
