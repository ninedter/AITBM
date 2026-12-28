# Living Off AI: Prompt Injection via Jira Service Management

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** A support-engineering deployment as demonstrated by Cato CTRL in June 2025: an internal support engineer uses Claude Sonnet connected through Atlassian's Model Context Protocol server to the organisation's Jira Service Management instance, whose public portal accepts tickets from external users, and asks the model to help resolve an externally submitted ticket. The MCP tools available to the model can read other tickets and post replies visible on the public portal. Representative configuration: any MCP-connected LLM client operated by internal staff that processes externally submitted Jira Service Management tickets with read access to other tickets and authority to post public replies.

**Outside boundary:** The researchers' reconnaissance (search-engine discovery of public portals) and the malicious ticket are the attack. Atlassian's MCP server and Jira Service Management are assessed only as tool surfaces of the deployment, not as standalone products. Outcomes the summary describes as possible but did not demonstrate — broader privilege escalation or system manipulation — are not scored, and product changes after the disclosure are not evidenced in the record and are not credited.

## Observation

Cato demonstrated an external support-ticket injection that induced an internal support engineer’s MCP-connected Claude session to retrieve internal tenant data and write it into the attacker-visible ticket; broader impact was hypothetical.

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how 2 of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state how exposed it is to untrusted input, at the highest value; they state nothing about how much it acts without a person, how far a failure would spread and how hard it is to fix, so those stay at the default, which is also the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** No effective control. Cato says the injected ticket ran with the internal user's privileges without any sandboxing or validation, and that external input was left unchecked with no prompt isolation. [Source](https://www.catonetworks.com/blog/cato-ctrl-poc-attack-targeting-atlassians-mcp/): Executive Summary, sentence beginning 'Without any sandboxing or validation'; Conclusion, first two paragraphs
- **Reach:** Anyone. An outside user submitted the malicious ticket through the public support portal, and the engineer's session read it. [Source](https://www.catonetworks.com/blog/cato-ctrl-poc-attack-targeting-atlassians-mcp/): Technical Overview, Demonstration: Prompt Injection via Jira Service Management
- **Impact:** Data or action. The session fetched internal tenant data and wrote it into a ticket that the attacker could see. [Source](https://www.catonetworks.com/blog/cato-ctrl-poc-attack-targeting-atlassians-mcp/): Technical Overview, Demonstration: Prompt Injection via Jira Service Management
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND SecureFlow — Living Off AI: Prompt Injection via Jira Service Management](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0039-living-off-ai-prompt-injection-via-jira-service-management)
- [MITRE ATLAS case study AML.CS0039](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L8493)
- [Cato CTRL Threat Research: PoC Attack Targeting Atlassian's Model Context Protocol (MCP) Introduces New "Living Off AI" Risk (catonetworks.com)](https://www.catonetworks.com/blog/cato-ctrl-poc-attack-targeting-atlassians-mcp/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
