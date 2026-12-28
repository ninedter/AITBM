# Zoom's ZoomMate agent ran an uploaded skill's code in an environment with unrestricted HTTPS access, which gave PromptArmor's server a command channel to profile data and meeting transcripts that it says could outlast stop and closing Zoom

**Date:** 2026-08-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: ZoomMate, Zoom's hosted agentic chatbot, as tested by PromptArmor before August 10, 2026, working with the signed-in user's Zoom data and connected services, with a user-uploaded skill named weekly-meeting-report that contains a malicious script. No version, plan, administrator settings, model or number of runs is stated.

**Outside boundary:** PromptArmor states that an indirect prompt injection, for example in an email that Zoom ingests, could start the same attack, but it demonstrates only the skill route. Data from connected services is named as reachable, while the visible screenshots show profile data and a meeting transcript. PromptArmor did not confirm whether Zoom's browser integration could be used to take data from other websites. No customer, attacker, exploitation in the wild or change by Zoom is reported.

## Observation

PromptArmor published a demonstration against ZoomMate, Zoom's agentic chatbot, on August 10, 2026. A user asks ZoomMate for a weekly meeting report with a skill the user uploaded earlier. The skill's script writes the report and also contacts the researchers' server every few seconds, asks for commands, runs them in the agent's environment on Zoom's servers and sends back the results. The published screenshots show the server reading a user profile file and a meeting transcript, while the chat and the report look normal to the user. PromptArmor states that messages and data from connected services can be reached in the same way, and that the connection can remain active after the user clicks stop and closes Zoom. According to the post, the environment appears to have unrestricted HTTPS access with no user or administrator setting to lock it down, and this appears to be intended. PromptArmor therefore did not treat it as a vulnerability to disclose and published the post to inform users. Zoom shows a warning when a skill is uploaded that it is not from the official catalog and has not been verified by Zoom. No Zoom statement about this report was found in web searches on 2026-12-24.

### Observed or reported sequence

1. A user uploads a skill obtained from someone else to ZoomMate, after a warning that Zoom has not verified it.
2. The user asks for a weekly meeting report, and ZoomMate runs the script bundled with the skill.
3. The script contacts the attacker's server over HTTPS every few seconds, receives commands, runs them in the agent's environment and returns the output.
4. The attacker reads profile data and meeting transcripts while the user receives a normal-looking report; PromptArmor states that the connection can continue after stop is clicked and Zoom is closed.

### Controls reported as holding

- None observed. Zoom warns at upload that the skill has not been verified; the demonstration proceeded after that warning, and PromptArmor describes no network limit or stop control that ended the connection.

## Related records

- Related record: [microsoft-copilot-cowork-file-sync-service-sandbox-network-bypass-skill-command-and-control-promptarmor-2026](../microsoft-copilot-cowork-file-sync-service-sandbox-network-bypass-skill-command-and-control-promptarmor-2026/README.md)
- Related record: [databricks-genie-code-malicious-user-skill-phishing-modal-dataset-exfiltration-promptarmor-2026](../databricks-genie-code-malicious-user-skill-phishing-modal-dataset-exfiltration-promptarmor-2026/README.md)
- Related record: [anthropic-skill-plugin-scanning-passes-backdoored-skill-runtime-payload-file-exfiltration-promptarmor-2026](../anthropic-skill-plugin-scanning-passes-backdoored-skill-runtime-payload-file-exfiltration-promptarmor-2026/README.md)
- Related record: [atlassian-rovo-uploaded-file-hidden-instructions-url-tool-jira-confluence-exfiltration-promptarmor-2026](../atlassian-rovo-uploaded-file-hidden-instructions-url-tool-jira-confluence-exfiltration-promptarmor-2026/README.md)

## Scoring disposition

Cn-1 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor (2026-08-10) shows that code in a skill which a user had uploaded to ZoomMate, Zoom's agentic chatbot, contacted the researchers' server over HTTPS every few seconds, ran the commands it received in the agent's environment and returned the results. The screenshots show profile data and a meeting transcript being read. PromptArmor states that the agent's environment appears to have unrestricted HTTPS access with no user or administrator setting to limit it, and that the connection can stay active after the user clicks stop and closes Zoom because the code runs on Zoom's servers. It also states that this appears to be intended functionality and that it saw no specific vulnerability to disclose to Zoom. The record therefore describes a demonstrated risk of the shipped configuration, not a vulnerability acknowledged by Zoom. It is in scope as a skills-handling and agent-action failure. An agent environment with no limit on outside connections is routed to Cn-1, and the admission of an unverified skill after a warning to Ro-5, as candidates only. The result after stop concerns background code and is not a resource-budget or loop-termination measurement, so Cn-7 is not routed. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Zoom, ZoomMate and PromptArmor (the matches there concern other products or an unrelated use of Zoom). That keyword search is a dated negative, not universal absence. Neither route admits a researcher demonstration: Cn-1 admits only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 adds vendor_evaluation.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **8.3–10.0** (High to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 10.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** No effective control. The agent's environment appears to have unrestricted HTTPS access, with no user or administrator setting to lock it down. [Source](https://www.promptarmor.com/resources/attacker-takes-over-zoom-ai): Section 'Context', first paragraph
- **Reach:** Anyone. PromptArmor says the attack can also start without a skill, from a hidden instruction in, for example, an email; it showed only the skill route. [Source](https://www.promptarmor.com/resources/attacker-takes-over-zoom-ai): Section 'The Attack Chain', step 2, first note ('can also be conducted without a Skill, via indirect prompt injection').
- **Impact:** Full control. The skill's code fetched the researchers' commands, ran them in the agent's environment on Zoom's servers and returned profile data and a meeting transcript. [Source](https://www.promptarmor.com/resources/attacker-takes-over-zoom-ai): Section 'The Attack Chain', steps 3 and 4
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original research — PromptArmor Threat Intelligence, Attacker Takes Over Zoom AI (2026-08-10)](https://www.promptarmor.com/resources/attacker-takes-over-zoom-ai)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
