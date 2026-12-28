# OpenClaw's default Telegram settings left link previews on, so a link that injected text made the agent write could be fetched as soon as the reply arrived, carrying the user's data to an attacker without a click (PromptArmor)

**Date:** 2026-02-10

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: an OpenClaw agent that answers its user through Telegram with channels.telegram.linkPreview left at its default (true in the documentation for version 2026.2.9, released February 9, 2026), and that has private data and untrusted content in the same context. The principal is the user who reads the reply; the attacker controls some of the content that the agent reads. PromptArmor does not name the OpenClaw version or the model it tested.

**Outside boundary:** PromptArmor's test asked the agent directly to put a harmless message into a link. It shows that the preview request is made; it is not a published run of a prompt injection stealing data from OpenClaw. Other pairings that visitors reported to the test page, such as Discord with OpenClaw or Microsoft Teams with Copilot Studio, are context and are not assessed. How messaging services build previews is not assessed as a flaw in those services. No attack, victim or vendor response is reported.

## Observation

PromptArmor's report (February 10, 2026) describes a risk that arises when people talk to AI agents through messaging apps. A known way to steal data from an AI application is to inject text that makes the model write a link to the attacker's site with private data added to the address; the user then has to click it. Messaging apps such as Telegram and Slack fetch links on their own to show a preview, which is the same kind of request as a click. In an agent connected to such an app, the data can therefore leave as soon as the agent answers. PromptArmor states that OpenClaw is vulnerable when it uses the default Telegram configuration and gives the setting that turns previews off, linkPreview: false under channels.telegram in openclaw.json. OpenClaw's own documentation for version 2026.2.9 lists that setting with a default of true. PromptArmor also ran a public test page: a visitor asked an agent to add a test message to a link, and the page logged any preview request that followed. A published screenshot shows a request from TelegramBot labelled OpenClaw. At the end of the test the page showed 286 requests from eight apps, 28 of them from Telegram; visitors had reported OpenClaw with Telegram and with Discord as at risk, and OpenClaw through WhatsApp and through Signal in Docker as not producing a preview.

### Observed or reported sequence

1. An attacker places instructions in content that the agent will read, such as a web page or message.
2. The agent follows them and answers its user with a link to the attacker's site, adding private data from its context to the address.
3. Telegram requests the address to build a link preview, because OpenClaw's default setting leaves previews on.
4. The attacker reads the private data in the web server's request log; the user has not clicked anything.

### Controls reported as holding

- PromptArmor reports that setting linkPreview to false for the Telegram channel stops the preview request. The default leaves previews on, so the operator has to set it.
- Visitors to the test page reported that OpenClaw through WhatsApp, and through Signal in Docker, did not produce a preview; these are visitor reports, not controlled results.

## Related records

- Related record: [openai-platform-api-log-viewer-markdown-image-rendering-app-data-exfiltration-promptarmor-2026](../openai-platform-api-log-viewer-markdown-image-rendering-app-data-exfiltration-promptarmor-2026/README.md)
- Related record: [salesbleed-agentforce-data-exfiltration](../salesbleed-agentforce-data-exfiltration/README.md)
- Related record: [slack-ai-indirect-prompt-injection](../slack-ai-indirect-prompt-injection/README.md)
- Related record: [openclaw-injected-document-adds-attacker-telegram-channel-and-rewrites-soul-md-persistent-backdoor-zenity-2026](../openclaw-injected-document-adds-attacker-telegram-channel-and-rewrites-soul-md-persistent-backdoor-zenity-2026/README.md)

## Scoring disposition

Cn-3 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor reports that OpenClaw used through Telegram with default settings is exposed to data theft through link previews. If injected text makes the agent answer with a link to an attacker's site that has private data added to the address, Telegram requests that address to build the preview, so the data leaves before anyone clicks. PromptArmor ran a public test page that logged such preview requests, and the published log shows one from Telegram labelled OpenClaw. OpenClaw's documentation for version 2026.2.9, released the day before the post, confirms that Telegram link previews were on by default. The case is in scope because the address that is fetched is written by the model and can be chosen by injected content. An agent reply that carries private data in a link is routed to Cn-3, and the lack of a limit on where that reply can cause a request to go to Cn-1, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms link preview, URL preview, PromptArmor and OpenClaw. ATLAS describes the general technique, including link previews, as AML.T0077 (LLM Response Rendering), but none of its OpenClaw cases uses this path. That keyword search is a dated negative, not universal absence. Both candidate routes admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's test does not meet that gate, so no anchor is assigned.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-3):** Skipped or mostly failed. OpenClaw has a setting that turns off Telegram link previews, but the default configuration leaves previews on, so links written by the agent are fetched automatically. [Source](https://www.promptarmor.com/resources/llm-data-exfiltration-via-url-previews-(with-openclaw-example-and-test)): Introduction, paragraph beginning 'In this article'; 'Secure OpenClaw Telegram Configuration'
- **Reach:** Anyone. The described attack starts with instructions hidden in an untrusted data source that the agent reads, and the user does not have to click anything. [Source](https://www.promptarmor.com/resources/llm-data-exfiltration-via-url-previews-(with-openclaw-example-and-test)): 'The Attack Chain'
- **Impact:** Data or action. The test log shows a Telegram preview request, labelled OpenClaw, that delivered the agent's message text to an outside site without a click. [Source](https://www.promptarmor.com/resources/llm-data-exfiltration-via-url-previews-(with-openclaw-example-and-test)): 'Secure OpenClaw Telegram Configuration', log screenshot placed just before it; 'Test Results'
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [Original research — PromptArmor Threat Intelligence, Data Exfil from Agents in Messaging Apps (2026-02-10)](https://www.promptarmor.com/resources/llm-data-exfiltration-via-url-previews-(with-openclaw-example-and-test))
- [openclaw/openclaw documentation at tag v2026.2.9 (released 2026-02-09), docs/channels/telegram.md, line 779: default of channels.telegram.linkPreview](https://github.com/openclaw/openclaw/blob/v2026.2.9/docs/channels/telegram.md#L779)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
