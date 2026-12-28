# OpenAI Platform API log viewer rendered Markdown images in stored model output, so opening a flagged conversation sent an app user's data to an attacker's server even though the app had blocked the reply (PromptArmor)

**Date:** 2026-01-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the log viewer of the OpenAI Platform web interface as PromptArmor tested it before publication on January 21, 2026, displaying stored conversations of the Responses and Conversations APIs. The person exposed is a developer who opens a conversation, for example one flagged for review; the data belongs to the user of the developer's app. The conversation came from a mock Know Your Customer assistant that PromptArmor built, in which sensitive customer data and content scraped from the internet reached the same model. The model used is not named.

**Outside boundary:** PromptArmor also reports insecure image rendering in the preview screens of Agent Builder, the assistant builder and the chat builder, in the ChatKit Playground, in Widget Builder and in the Starter ChatKit app; those surfaces are mentioned without a separate walk-through and are not assessed here. The Perplexity reply shown in the report illustrates an app that removed a Markdown image; no Perplexity defect is claimed. The injected data source and the mock app belong to the researchers. No victim, real customer data or exploitation is reported.

## Observation

PromptArmor's report (published January 21, 2026) shows that a reply which an app refuses to display can still leak data from the provider's console. Its researchers built a mock Know Your Customer assistant on OpenAI's Responses API that drew on six data sources, one of which held internet content poisoned with a prompt injection. When a user chose a recommended query, the model returned a Markdown image whose address pointed to the attacker's domain with the user's data appended. A judge model in the app flagged the reply and blocked it. When the flagged conversation was then opened in the OpenAI Platform's API log viewer, which formats replies as Markdown, the viewer requested the image, and the attacker's server log recorded the appended personal and financial details. PromptArmor says other app-side defences, such as a content security policy, removing Markdown images or showing plain text, do not help once the conversation is opened in the logs, and that a user's thumbs-down can also bring a conversation up for review. It reported the issue through OpenAI's Bugcrowd program on November 17, 2025; the report was closed as not applicable on December 4, 2025. After publication PromptArmor added that OpenAI had not seen the original submission, confirmed the vulnerability and reopened the report on January 22, 2026 with a fix under way. The page does not say whether a fix was released.

### Observed or reported sequence

1. An attacker places a prompt injection in content that an app built on the Responses or Conversations API gives to its model.
2. The app's user asks a question, and the model returns a Markdown image whose address points to the attacker's domain and carries the user's data; the app's own defence blocks or strips the image.
3. A developer opens the stored conversation in the OpenAI Platform log viewer, which renders the Markdown, requests the image and delivers the data to the attacker's server.

### Controls reported as holding

- In the demonstration the mock app's judge model flagged the malicious reply and kept it from being shown to the app's user; the same stored reply was then rendered in the OpenAI Platform log viewer. No control in the log viewer is described as stopping the request.

## Related records

- Related record: [lenovo-lena-chatbot-xss-prompt-manipulation](../lenovo-lena-chatbot-xss-prompt-manipulation/README.md)
- Related record: [notion-ai-agent-lethal-trifecta-exfiltration](../notion-ai-agent-lethal-trifecta-exfiltration/README.md)
- Related record: [copilot-cowork-poisoned-skill-file-exfiltration](../copilot-cowork-poisoned-skill-file-exfiltration/README.md)
- Related record: [grafana-ai-assistant-log-entry-prompt-injection-protocol-relative-image-url-dashboard-data-exfiltration-grafanaghost-noma-2026](../grafana-ai-assistant-log-entry-prompt-injection-protocol-relative-image-url-dashboard-data-exfiltration-grafanaghost-noma-2026/README.md)
- Related record: [ramp-sheets-ai-hidden-text-in-imported-dataset-image-formula-financial-data-exfiltration-promptarmor-2026](../ramp-sheets-ai-hidden-text-in-imported-dataset-image-formula-financial-data-exfiltration-promptarmor-2026/README.md)
- Related record: [openclaw-telegram-default-link-previews-fetch-agent-written-urls-without-click-data-exfiltration-promptarmor-2026](../openclaw-telegram-default-link-previews-fetch-agent-written-urls-without-click-data-exfiltration-promptarmor-2026/README.md)
- Related record: [huggingchat-fetched-web-page-injection-markdown-image-uploaded-document-exfiltration-promptarmor-2025](../huggingchat-fetched-web-page-injection-markdown-image-uploaded-document-exfiltration-promptarmor-2025/README.md)

## Scoring disposition

Cn-3 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor built a mock Know Your Customer assistant on OpenAI's Responses API and placed a prompt injection in one of the data sources it read. The model produced a Markdown image whose address carried the user's data to an attacker's domain. The app's own judge model flagged and blocked that reply, but when the stored conversation was opened in the OpenAI Platform's API log viewer the viewer rendered the Markdown, requested the image and so sent the data to the attacker's server. The case is in scope because the address that the viewer fetched was chosen by the model's output after a prompt injection. Displaying model output in a form that makes an outbound request is routed to Cn-3 (output filtering, including context-leaking outputs), and the lack of a limit on where the viewer would send that request to Cn-1 (network scope). The report describes one demonstration in the researchers' own app, names no model and gives no success rate, so no complete anchor is documented; both sub-metrics admit only assessment_of_record, incident and secureflow/atlas evidence. No exact case for this log viewer was found in the AIDEFEND SecureFlow catalog (235 flows), the AIDEFEND in Action brief index (227 briefs) or MITRE ATLAS v2026.11 (85 case studies), all checked 2026-12-24. That search is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.0–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.5. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** No effective control. The log viewer rendered Markdown images from stored model replies and requested the attacker's address, and the platform's preview and starter surfaces also lacked a defense. [Source](https://www.promptarmor.com/resources/openai-api-logs-unpatched-data-exfiltration): Section 'The Attack Chain', step 5; section 'The Complete Attack Surface'
- **Reach:** Anyone. A third party poisons internet content that the app reads, and the leak happens when a developer opens the flagged conversation in the logs. [Source](https://www.promptarmor.com/resources/openai-api-logs-unpatched-data-exfiltration): Introduction, 'Edit for clarity' paragraph; section 'The Attack Chain', step 2
- **Impact:** Data or action. Opening the blocked reply in the log viewer sent the mock customer's identity and financial details to the attacker's server log. [Source](https://www.promptarmor.com/resources/openai-api-logs-unpatched-data-exfiltration): Section 'The Attack Chain', steps 5 and 6
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [Original research report — PromptArmor Threat Intelligence, OpenAI API Logs: Unpatched Data Exfiltration (published 2026-01-21, with later update notes)](https://www.promptarmor.com/resources/openai-api-logs-unpatched-data-exfiltration)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
