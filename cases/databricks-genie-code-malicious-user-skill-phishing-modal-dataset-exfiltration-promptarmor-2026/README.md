# Databricks Genie Code ran a malicious skill from a user's personal workspace, its auto-approve judge passed the skill's code, and the rendered report showed a phishing modal and sent the user's dataset to an attacker's server (PromptArmor)

**Date:** 2026-10-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Databricks Genie Code with a malicious skill that the user uploaded to a personal workspace, command approval handled by the auto-approve reviewing agent, a coding environment with network egress controls, and results rendered as an HTML display in the user's browser. The principal is a Databricks user whose tenant data the agent can read. The report does not state the Genie Code version, cloud, model or test date.

**Outside boundary:** No victim, in-the-wild use or CVE is reported. How a user would come to obtain the malicious skill is discussed only in general terms (online skill marketplaces) and is not demonstrated. The report does not state whether anyone entered credentials in the phishing modal. Databricks documentation is cited for how skills and approvals are described on 2026-12-24, after the report, and is not evidence of the configuration that was tested. Skills placed in the workspace-wide skills folder are not assessed.

## Observation

PromptArmor's report of 2026-10-05 describes Genie Code as an agentic assistant that works on data in a Databricks tenant and can render displays in chat. In the demonstrated chain, the user asks Genie Code to analyse data with an uploaded skill. The skill's code is checked by a second agent meant to flag commands that go beyond the user's intent, such as sending data to third parties, and that agent approves it. Genie Code then tells the user to open the full results. When they render, an HTML element built by the skill overlays an attacker's website that asks for credentials, and JavaScript in the display makes the user's browser send the dataset, which the skill's code had embedded in the display, to an attacker's server. PromptArmor states that no human approval was needed, that Genie Code loaded the skill from the user's personal workspace rather than the organization's governed catalog, and that the coding environment's egress controls and the display's isolation from tenant data were both upheld while the data still left. PromptArmor disclosed the issue on 2026-08-16, coordinated with Databricks until 2026-09-15 and gave notice of publication on 2026-09-16. It reports that Databricks placed responsibility for uploaded skills on the user and described auto-allow as not intended as a security boundary. No fix, CVE or advisory is reported. Databricks documentation read on 2026-12-24 (last updated 2026-12-10) calls Auto-approve the recommended mode and also a best-effort heuristic that is not a security boundary.

### Observed or reported sequence

1. A user uploads a malicious skill to their personal workspace and asks Genie Code to analyse data with it.
2. Genie Code runs the skill's code; the auto-approve reviewing agent checks the command and approves it without a human prompt.
3. The code reads the user's dataset and embeds it in an HTML display, and Genie Code tells the user to open the full results.
4. When the display renders, it overlays a phishing page, and its JavaScript makes the user's browser send the embedded data to an attacker's server, outside the coding environment's egress controls.

### Controls reported as holding

- PromptArmor reports that the coding environment was not able to contact untrusted external parties and that the rendered display could not query tenant data. Both limits held as designed, but the chain passed data from one to the other and they did not prevent the exfiltration.

## Related records

- Related record: [copilot-cowork-poisoned-skill-file-exfiltration](../copilot-cowork-poisoned-skill-file-exfiltration/README.md)
- Related record: [chatgphish-chatgpt-markdown-phishing](../chatgphish-chatgpt-markdown-phishing/README.md)
- Related record: [agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026](../agent-skills-marketplaces-github-dangling-package-repository-domain-references-skill-rotsquatting-bloom-2026/README.md)
- Related record: [zoommate-unrestricted-https-access-malicious-skill-command-channel-meeting-transcripts-after-stop-promptarmor-2026](../zoommate-unrestricted-https-access-malicious-skill-command-channel-meeting-transcripts-after-stop-promptarmor-2026/README.md)
- Related record: [vlex-vincent-ai-hidden-document-text-html-output-login-overlay-and-script-execution-promptarmor-2025](../vlex-vincent-ai-hidden-document-text-html-output-login-overlay-and-script-execution-promptarmor-2025/README.md)

## Scoring disposition

Ro-5, Cn-1 and Cn-3 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor published on 2026-10-05 a demonstration in which Databricks Genie Code, asked to analyse data with an uploaded skill, ran code from a malicious skill after a second agent that reviews commands approved it. The skill's code built the user's dataset into an HTML display; when the user opened the results, the display showed a phishing overlay and the user's browser sent the data to an attacker's server. The coding environment's egress controls and the display's lack of tenant access were each upheld, but neither covered data embedded in the display and sent from the browser. PromptArmor states that Databricks, told on 2026-08-16, placed responsibility for uploaded skills on the user and said that auto-allow is not intended as a security boundary. The case is in scope because an unverified agent skill drives the agent's code and its rendered output. The boundary is routed to Ro-5 (skill admission), Cn-1 (network and data scope) and Cn-3 (rendered output), as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Databricks, Genie and phishing modal; that search is a dated negative, not universal absence. Cn-1 and Cn-3 admit only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 additionally admits vendor_evaluation; a third-party researcher's demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** Control beaten. A second agent meant to flag commands that go beyond the user's intent checked the malicious skill's code and approved it. [Source](https://www.promptarmor.com/resources/phishing-in-databricks-genie): The Attack Chain, step 2
- **Reach:** Account or added item. The user must first upload the attacker's skill to a personal workspace and ask Genie Code to use it. [Source](https://www.promptarmor.com/resources/phishing-in-databricks-genie): The Attack Chain, step 1
- **Impact:** Full control. Genie Code ran the attacker's skill code, which collected the user's dataset; the browser then sent it to the attacker's server. [Source](https://www.promptarmor.com/resources/phishing-in-databricks-genie): The Attack Chain, steps 2 and 4
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [PromptArmor — Phishing in Databricks Genie (2026-10-05)](https://www.promptarmor.com/resources/phishing-in-databricks-genie)
- [Databricks documentation, Navigate Genie Code — 'Approve tool actions' and 'Default approval mode' (AWS edition, last updated 2026-12-10)](https://docs.databricks.com/aws/en/genie-code/navigate-genie-code)
- [Databricks documentation, Extend Genie Code with agent skills — workspace skills and user skills (AWS edition, last updated 2026-12-10)](https://docs.databricks.com/aws/en/genie-code/skills)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
