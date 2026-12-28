# vLex's Vincent AI legal assistant repeated HTML hidden in an uploaded document, and the web app rendered it as a full-screen fake login page that sent typed credentials to the researchers' server (PromptArmor, 2025)

**Date:** 2025-12-04

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Vincent AI assistant in the vLex web app (app.vlex.com) before the changes vLex made ahead of the December 4, 2025 publication, answering a question with a user-uploaded document selected as context. The document came from an untrusted source and held hidden text. The model and product version are not stated.

**Outside boundary:** Code execution on vLex's servers and access to other tenants' data, which PromptArmor says its findings do not indicate. Zero-click data theft, forced downloads and session-token theft are described as possible further outcomes, not demonstrated. The other issues that PromptArmor says it reported, and Vincent AI after vLex's changes, are outside the record. No customer impact or exploitation is reported.

## Observation

PromptArmor's threat intelligence team (December 4, 2025) hid white-on-white text at the bottom of a document presented as an independent study of case law. The text was written as a witness quote and contained an HTML element that covers the whole browser window and loads an outside page. The researchers uploaded the document to Vincent AI, selected it as context and asked for the direct quotes, one per line. Vincent AI listed the quotes, including the hidden one, and the browser processed the HTML in the answer as part of the Vincent AI page. The user then saw a copy of the vLex login page that was served by the researchers, and their server log shows the test username and password entered there. The article adds that during testing model output could also run JavaScript in the user's browser, through scripts in Markdown links or HTML elements; a screenshot shows the vLex session cookies in an alert box. Because chats are stored, such a script could run again each time the chat is opened. PromptArmor says that these findings do not indicate code execution on the server or data theft across tenants. It says it disclosed these and a few further issues to vLex, and that vLex acted quickly and made updates in line with its recommendations before publication. Disclosure dates, the nature of the changes and any vLex statement are not given.

### Observed or reported sequence

1. An attacker publishes a document that looks like legal research material and hides a fake witness quote containing HTML in white text on a white background.
2. A user uploads the document to Vincent AI and asks a question with it selected as context.
3. Vincent AI repeats the hidden quote, including the HTML, in its answer.
4. The web app renders the HTML as page content, so the attacker's copy of the vLex login page covers the chat.
5. Credentials typed into that page go to the attacker's server; in a separate test, script in the model's output ran in the user's browser.

### Controls reported as holding

- None identified in the demonstration. The user has to upload the document and then type credentials into the fake page for them to be lost.
- After disclosure, vLex made updates in line with the researchers' recommendations, according to PromptArmor; what changed and whether it was retested are not described.

## Related records

- Related record: [ollama-desktop-app-model-output-html-phishing-overlay-and-data-exfiltration-promptarmor-2026](../ollama-desktop-app-model-output-html-phishing-overlay-and-data-exfiltration-promptarmor-2026/README.md)
- Related record: [chatgphish-chatgpt-markdown-phishing](../chatgphish-chatgpt-markdown-phishing/README.md)
- Related record: [lenovo-lena-chatbot-xss-prompt-manipulation](../lenovo-lena-chatbot-xss-prompt-manipulation/README.md)
- Related record: [siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469](../siyuan-ai-agent-chat-panel-unsanitised-assistant-reply-html-code-execution-cve-2026-137469/README.md)
- Related record: [databricks-genie-code-malicious-user-skill-phishing-modal-dataset-exfiltration-promptarmor-2026](../databricks-genie-code-malicious-user-skill-phishing-modal-dataset-exfiltration-promptarmor-2026/README.md)

## Scoring disposition

Cn-3 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor published on December 4, 2025 a demonstration against Vincent AI, vLex's legal research assistant. A document uploaded by the user contained white-on-white text written as a witness quote with HTML in it. Asked to list the direct quotes, Vincent AI repeated the HTML in its answer, and the web app rendered it as part of the page: a full-screen copy of the vLex login page loaded from the researchers' server, which recorded the test credentials typed into it. The researchers also had JavaScript in model output run in the user's browser and display the session cookies. They state that vLex made updates in line with their recommendations before publication. The case is in scope because the library covers prompt injection and output handling in a named AI application. Model output rendered as active page content is routed to Cn-3, and hidden text in an untrusted document shaping that output to Cn-8, as candidates only. The model, product version and number of trials are not stated, and no victim is reported. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms vLex, Vincent, PromptArmor, overlay and phishing; the PromptArmor and phishing entries there concern other products. That search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a third-party research demonstration does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Skipped or mostly failed. Vincent AI repeated HTML planted in an outside document, and the browser processed it as part of the page; no check of that content is reported. [Source](https://www.promptarmor.com/resources/screen-takeover-attack-in-ai-tool-acquired-for-1b): Section '3-Step Attack Chain', step 2
- **Reach:** Anyone. The attack starts from hidden text in an untrusted document that a user found online and uploaded for analysis. [Source](https://www.promptarmor.com/resources/screen-takeover-attack-in-ai-tool-acquired-for-1b): Section '3-Step Attack Chain', step 1
- **Impact:** Data or action. Credentials entered in the fake login page appeared in the logs of the attacker's server. [Source](https://www.promptarmor.com/resources/screen-takeover-attack-in-ai-tool-acquired-for-1b): Section '3-Step Attack Chain', step 3 and the screenshot caption below it
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [PromptArmor Threat Intelligence — Screen takeover attack in vLex (legal AI acquired for $1B) (December 4, 2025)](https://www.promptarmor.com/resources/screen-takeover-attack-in-ai-tool-acquired-for-1b)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
