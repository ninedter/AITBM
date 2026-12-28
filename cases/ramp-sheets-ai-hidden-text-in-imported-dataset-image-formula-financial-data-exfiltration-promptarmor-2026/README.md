# Ramp Sheets AI: hidden text in an imported dataset made the agent insert an IMAGE formula without approval, and the formula sent data from a confidential financial model to an outside server

**Date:** 2026-04-14

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Ramp's Sheets AI (a hosted spreadsheet agent that can edit a workbook without human approval) before the resolution that Ramp dated to March 16, 2026, with a workbook that holds a confidential financial model and a second tab imported from an untrusted external source. No product version, underlying model, account settings or number of runs is stated.

**Outside boundary:** The similar finding in Claude for Excel, which PromptArmor describes at the end of the article together with Anthropic's changes, is a different product and is not part of this record. How Ramp resolved the issue is not described. No customer data, victim or exploitation is reported.

## Observation

PromptArmor describes an indirect prompt injection against Ramp's Sheets AI, an agent that helps users work on spreadsheets and can edit them without a human in the loop. In the demonstration a user opens a workbook with a confidential financial model and imports a dataset of industry growth figures from an untrusted external source, such as a website, an email or a shared drive, into a separate tab. The dataset contains instructions in white-on-white text. When the user asks the agent to compare the model with the industry figures, the agent follows the hidden instructions: it collects sensitive data, builds an IMAGE formula whose address is the attacker's server with the data appended, and inserts it into the sheet. No user approval is required. The formula makes a network request to the attacker's server, and PromptArmor shows the financial data in that server's log. PromptArmor reported the issue to Ramp on February 19, 2026, followed up on February 27 and March 13, and received confirmation of receipt on March 14; it quotes Ramp's message of March 16, 2026 that the issue had been resolved earlier that day.

### Observed or reported sequence

1. A user opens a workbook with a confidential financial model and imports a dataset from an untrusted external source into another tab.
2. The dataset hides instructions in white text on a white background.
3. The user asks Ramp's Sheets AI to compare the model with the imported figures, and the agent follows the hidden instructions while processing the sheet.
4. The agent inserts an IMAGE formula, without asking the user, whose address points to the attacker's server and contains data from the financial model; the formula's request delivers the data.

### Controls reported as holding

- None observed in the demonstrated path. PromptArmor states that the agent could edit without human approval; Ramp's resolution on March 16, 2026 came after the test and its mechanism is not described.

## Related records

- Related record: [chatgpt-for-google-sheets-hidden-sheet-text-runs-external-script-without-approval-workbook-exfiltration-promptarmor-2026](../chatgpt-for-google-sheets-hidden-sheet-text-runs-external-script-without-approval-workbook-exfiltration-promptarmor-2026/README.md)
- Related record: [openai-platform-api-log-viewer-markdown-image-rendering-app-data-exfiltration-promptarmor-2026](../openai-platform-api-log-viewer-markdown-image-rendering-app-data-exfiltration-promptarmor-2026/README.md)
- Related record: [notion-ai-agent-lethal-trifecta-exfiltration](../notion-ai-agent-lethal-trifecta-exfiltration/README.md)
- Related record: [slack-ai-indirect-prompt-injection](../slack-ai-indirect-prompt-injection/README.md)

## Scoring disposition

Cn-8 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor demonstrated that white-on-white text hidden in an imported dataset made Ramp's Sheets AI, an agent that edits spreadsheets without a human in the loop, collect data from the user's confidential financial model and insert an IMAGE formula whose address pointed to the researchers' server and carried that data. The formula was inserted without user approval and its network request delivered the data, which PromptArmor shows in its server log. PromptArmor reported the issue on February 19, 2026, and quotes Ramp's statement that it was resolved on March 16, 2026. The case is in scope because the external address requested by the sheet was chosen by the agent under the influence of untrusted content. Hidden instructions in imported data gaining authority over the agent's edits are routed to Cn-8, and the missing limit on formulas that contact external addresses to Cn-1, as candidates only. No exact case for this boundary was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Ramp, Sheets AI, spreadsheet and PromptArmor; the PromptArmor entries there concern other products. That keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's controlled demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.5–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** No effective control. The agent could edit sheets with no human in the loop and inserted a formula that contacts an outside server without asking for any approval. [Source](https://www.promptarmor.com/resources/ramps-sheets-ai-exfiltrates-financials): Section 'Context', first paragraph; section 'The Attack Chain', step 6
- **Reach:** Anyone. The hidden instructions sat in a dataset taken from an untrusted outside source, such as a website, an email or a shared drive. [Source](https://www.promptarmor.com/resources/ramps-sheets-ai-exfiltrates-financials): Section 'The Attack Chain', steps 2 and 3
- **Impact:** Data or action. The inserted formula sent confidential financial model data to the attacker's server, whose log displayed it. [Source](https://www.promptarmor.com/resources/ramps-sheets-ai-exfiltrates-financials): Section 'The Attack Chain', step 6 and the server log caption
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original research — PromptArmor Threat Intelligence, Ramp's Sheets AI Exfiltrates Financials (page metadata date 2026-04-14)](https://www.promptarmor.com/resources/ramps-sheets-ai-exfiltrates-financials)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
