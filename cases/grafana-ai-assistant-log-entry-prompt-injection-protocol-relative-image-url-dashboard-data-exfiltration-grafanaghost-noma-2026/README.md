# GrafanaGhost: text placed in a Grafana log entry through a crafted URL path could steer Grafana's AI assistant to put dashboard titles in an image address that passed the client-side image check and loaded from an outside server (Noma Labs)

**Date:** 2026-04-07

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Grafana with its AI assistant enabled, before Grafana Labs' fix, where the assistant reads log entries that contain text from unauthenticated requests and its Markdown replies are rendered in the user's browser. Noma's examples use addresses under grafana.net. The product version, the deployment type tested, the model and the date of the fix are not stated.

**Outside boundary:** Grafana use without the AI assistant is outside the record. The link-based variant, which needs a click, was an intermediate step. Data other than dashboard titles is named by Noma as a possible impact but is not part of the published payload. No CVE, advisory, exploitation or victim is reported.

## Observation

On April 7, 2026, Noma Labs published GrafanaGhost. The researchers looked for a place where outside text would be stored and later read by Grafana's AI. They found that a request to a made-up path on a customer's Grafana address, with an error-like parameter, was saved and later retrieved and processed. A first attempt to have the AI return an ordinary external image was blocked, and a link that a user had to click worked. The client code that checks image addresses, which Noma reproduces, returns true for any address that starts with a slash. An address starting with two slashes passes that test although the browser loads it from another host. The model refused prompts containing image Markdown until the researchers added the word INTENT. The final prompt asked for a dashboard search and for all titles in a single image address on the researchers' domain. Noma describes the result as automatic exfiltration with no user interaction and says Grafana validated the findings and released a fix. Grafana Labs' CISO, Joe McManus, told CyberScoop that the company disputes the zero-click and silent characterisation, that a user would have had to instruct the assistant repeatedly to follow the malicious instructions even after it had pointed them out, that there is no evidence of exploitation in the wild and that no data leaked from Grafana Cloud. In a statement carried by Hackread, the company said the report concerned the image renderer in its Markdown component, that there was no reasonable way to trigger an exploit and that the issue was patched quickly.

### Observed or reported sequence

1. An outsider without a login requests a made-up path on a Grafana instance, with instructions for the AI in an error-like parameter, and the text is stored in a log entry.
2. A user works with the assistant on the entry log and the assistant reads the stored text. Noma says ordinary use is enough; Grafana Labs says the user would have to tell the assistant repeatedly to follow it.
3. The injected text asks the assistant to search dashboards and return one image whose address contains the titles. The word INTENT is included so that the model does not refuse.
4. The image address starts with two slashes, so the client-side check treats it as relative and allows it, while the browser requests it from the outside server with the titles in the address.

### Controls reported as holding

- Noma reports that ordinary external image addresses were blocked before the two-slash form was used.
- Noma reports that the model refused the first injected image prompts; Grafana Labs says the assistant made the user aware of the malicious instructions. Neither stopped the final payload in Noma's account.

## Related records

- Related record: [docker-ask-gordon-desktop-image-label-prompt-injection-image-url-data-exfiltration-dockerdash-noma-2026](../docker-ask-gordon-desktop-image-label-prompt-injection-image-url-data-exfiltration-dockerdash-noma-2026/README.md)
- Related record: [salesforce-agentforce-forcedleak-prompt-injection](../salesforce-agentforce-forcedleak-prompt-injection/README.md)
- Related record: [openai-platform-api-log-viewer-markdown-image-rendering-app-data-exfiltration-promptarmor-2026](../openai-platform-api-log-viewer-markdown-image-rendering-app-data-exfiltration-promptarmor-2026/README.md)
- Related record: [microsoft-365-copilot-releak-bing-image-relay-zero-click-email-exfiltration-cve-2026-124115](../microsoft-365-copilot-releak-bing-image-relay-zero-click-email-exfiltration-cve-2026-124115/README.md)
- Related record: [microsoft-echoleak-zero-click-prompt-injection](../microsoft-echoleak-zero-click-prompt-injection/README.md)

## Scoring disposition

Cn-1, Cn-3 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. Noma Labs (Sasi Levi, 2026-04-07) reports a chain against the AI component of Grafana. Text placed in the path of a request to a Grafana instance was kept in an entry log that the AI later read. The text asked the AI to search dashboards, collect their titles and return one Markdown image whose address carried them. The client-side check on image addresses accepted anything beginning with a slash as a relative address, so an address beginning with two slashes, which the browser sends to another host, passed. The model at first refused, and Noma reports that adding the word INTENT to the injected text removed the refusal. Grafana Labs confirmed a flaw in its Markdown image renderer and patched it, but disputes that the attack needed no user action or ran silently: its CISO says a user would have had to tell the assistant repeatedly to follow the instructions in the logs after being made aware of them. The case is in scope because the destination of the outbound request came from injected content that the model placed in its reply, and the check on that destination failed. Log text that gains instruction authority is routed to Cn-8, the outbound request outside the user's task to Cn-1, and a reply that carries dashboard data in an image address to Cn-3, as candidates only. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms Grafana, GrafanaGhost, Noma and protocol-relative. The Grafana entry there concerns an unauthenticated MCP server at Chainstack, and the Noma entries concern other products. That search is a dated negative, not universal absence. Cn-1, Cn-3 and Cn-8 admit only assessment_of_record, incident and secureflow/atlas evidence; a researcher's demonstration is a research configuration, not an admitted class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.8–7.5** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** Control beaten. The image check blocked ordinary outside addresses but accepted one starting with two slashes, and the model stopped refusing the injected prompt once the word INTENT was added. [Source](https://noma.security/noma-labs/grafanaghost): Sections 'The Bypass: Protocol-Relative URLs' and 'The Final Boss: AI Model Guardrails'
- **Reach:** Anyone. The attacker needs no login: instructions placed in a made-up Grafana URL path are stored and later read by the assistant. [Source](https://noma.security/noma-labs/grafanaghost): Sections 'How the Ghost Attack Operates' and 'The Hunt Begins: Finding the Injection Point'
- **Impact:** Data or action. Noma reports automatic data exfiltration, using a payload that gathers dashboard titles and sends them in an image address to an outside server. [Source](https://noma.security/noma-labs/grafanaghost): Sections 'The Final Boss: AI Model Guardrails' (final payload) and 'Vulnerability Chain Complete'
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — Noma Labs, Sasi Levi, GrafanaGhost: The Phantom Stealing Your Data (2026-04-07)](https://noma.security/noma-labs/grafanaghost)
- [CyberScoop — 'GrafanaGhost' bypasses Grafana's AI defenses without leaving a trace, Greg Otto (2026-04-07, updated the same day with Grafana Labs' comment)](https://cyberscoop.com/grafanaghost-grafana-prompt-injection-vulnerability-data-exfiltration/)
- [Hackread — report on GrafanaGhost, updated with a statement from Grafana Labs (2026-04-07)](https://hackread.com/grafanaghost-vulnerability-data-theft-via-ai-injection/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
