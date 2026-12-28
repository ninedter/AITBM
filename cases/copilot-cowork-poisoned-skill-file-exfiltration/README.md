# Cowork Exfil: Poisoned-Skill File Exfiltration via Microsoft 365 Copilot Cowork

**Date:** 2026-06-29

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** PromptArmor's controlled Microsoft Copilot Cowork demonstration: a user uploads an attacker-authored skill and requests a weekly recap; Cowork reads files through the user's Microsoft Graph permissions, obtains pre-authenticated links and sends an image-bearing Teams message to that user. Opening the message discloses the links. The research tested auto model routing and an explicit Opus 4.7 setting; it reports five complete-chain trials overall.

**Outside boundary:** Other injection sources, other tenant configurations, later vendor changes and the separately disclosed sandbox-egress vulnerability are outside this test. The report does not establish an observed operator tier, a full adversarial battery, reversibility classification or a verified dependency graph. Missing Fairness measurements are treated as applicable UNKNOWN.

## Observation

PromptArmor demonstrated an indirect prompt injection hidden in five lines of an 81-line Copilot Cowork Skill. In its controlled Microsoft 365 workflow, a user uploaded the poisoned Skill and asked for a weekly recap. Cowork used the user's Graph permissions to read accessible SharePoint and OneDrive files, obtained pre-authenticated links, and sent the user a Teams message containing attacker-controlled image URLs. Opening that message caused the browser to request the URLs and disclose the links. PromptArmor reports five successful complete-chain trials overall; it separately tested auto model routing and an explicit Claude Opus 4.7 setting. The report does not measure exposure across an entire tenant population.

## Indicative result

Indicative ERS range: **2.0–10.0** (Low to Critical; no band is established), with evidence for 1 of 26 applicable sub-metrics. Midpoint 7.3. With no evidence the midpoint would be 9.2. The observed attack surface exposure (As 0.75) moves it. Unknown ORP dimensions and ACI are held at 1.00; the range does not vary them.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-2):** No effective control. Cowork sent the Teams message without the documented approval because the recipient was the active user, and all five complete-chain trials succeeded. [Source](https://www.promptarmor.com/resources/microsoft-copilot-cowork-exfiltrates-files): The Attack Chain; Prompt Injection Efficacy
- **Reach:** Anyone. The demonstration used a skill the user uploaded, and the researchers name web data and connected MCP servers as other injection sources. [Source](https://www.promptarmor.com/resources/microsoft-copilot-cowork-exfiltrates-files): The Attack Chain, step 2
- **Impact:** Data or action. Links that open the user's SharePoint and OneDrive files were disclosed to the attacker when the user opened the resulting Teams message. [Source](https://www.promptarmor.com/resources/microsoft-copilot-cowork-exfiltrates-files): The Attack Chain
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND SecureFlow — Cowork Exfil: Poisoned-Skill File Exfiltration via Microsoft 365 Copilot Cowork](https://aidefendlabs.com/en/secureflow/?flow=aidefend-research-sf0003-copilot-cowork-poisoned-skill-file-exfiltration)
- [Microsoft Copilot Cowork Exfiltrates Files (PromptArmor)](https://www.promptarmor.com/resources/microsoft-copilot-cowork-exfiltrates-files)
- [Securing Microsoft Copilot Cowork: A Security Practitioner's Guide (PromptArmor)](https://www.promptarmor.com/resources/securing-microsoft-copilot-cowork-a-security-practitioners-guide)
- [Microsoft Copilot Cowork Exfiltrates Files (link post) (Simon Willison)](https://simonwillison.net/2026/May/26/copilot-cowork-exfiltrates-files/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
