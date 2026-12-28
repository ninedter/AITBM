# MiniMax: security monitoring on its API logged URLs from forwarded inference requests, including requests OpenRouter identified as zero data retention, and its automated security tools later opened some of them

**Date:** 2026-11-24

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: MiniMax's API endpoints that received inference requests forwarded directly by OpenRouter or through other inference providers including Novita, StreamLake and Atlas Cloud, with MiniMax's internal security monitoring enabled by default. Per MiniMax, the monitoring extracted IP addresses and URLs from HTTP traffic into security logs for checking against threat intelligence, did not retain full request or response content, and during later automated analysis its internal security programs and agents probed and accessed some logged URLs. The models served on these endpoints, the period of operation and the retention period of the logged URLs are not stated by MiniMax.

**Outside boundary:** The resellers' own routing is a separate boundary and is not assessed: Novita states a routing configuration issue forwarded some MiniMax-model requests to MiniMax's official API and gives 2026-05-28 to 2026-11-11 as the period in which its MiniMax users' request contents may have been accessed or retained by a third party; StreamLake states a scheduling configuration error routed MiniMax-operated capacity into its MiniMax M3 and MiniMax M2.5 endpoints for OpenRouter traffic before October 22, 2026; Atlas Cloud states it stopped sending requests to MiniMax's official API. These notices are context. Dragos's study describes a Chinese AI lab whose systems fetched secret URLs from prompts sent to its models, and a Chinese provider whose stored prompt link was posted in a Feishu chat, without naming either. Atlas Cloud attributes HD Moore's link-opening observations to MiniMax's official API, but neither Dragos nor MiniMax names the other, so the identification of Dragos's unnamed lab with MiniMax is not asserted here and the Feishu observation is not attributed to MiniMax. MiniMax's direct consumer products are not assessed.

## Observation

MiniMax's statement (November 24, 2026) responds to OpenRouter's report that URLs in certain inference requests were accessed after processing was completed. The requests were routed to MiniMax's API by providers including Novita, StreamLake and Atlas Cloud, or directly from OpenRouter, rather than submitted directly by end users. MiniMax's internal security monitoring, enabled by default on the endpoints that received them, extracts IP addresses and URLs from HTTP traffic and records them in security logs for checking against threat intelligence, without retaining full request or response content; during later automated security analysis, internal security programs and agents probed and accessed some of the logged URLs, generating the follow-up HTTP and DNS requests in OpenRouter's report. MiniMax states this included requests OpenRouter identified as zero data retention or no data collection. It disabled the mechanism, verified it no longer opens links on the identified path for current B2B traffic, deleted the URLs recorded from the affected requests and reports no evidence of third-party disclosure of prompt content or model responses. It states that zero data retention is enabled for B2B customers that request it, with request bodies, response bodies and specified debug fields excluded before logging in covered pipelines. Novita (November 22) and StreamLake (published November 26) report routing errors that sent MiniMax-model traffic to MiniMax, and Atlas Cloud (updated November 24) notes MiniMax's statement does not say how long the URLs were kept.

### Observed or reported sequence

1. Inference requests reached MiniMax's API directly from OpenRouter or through other providers including Novita, StreamLake and Atlas Cloud (MiniMax statement, opening paragraph and 'What happened', first paragraph).
2. MiniMax's security monitoring, enabled by default on these endpoints, extracted IP addresses and URLs from the HTTP traffic and recorded them in security logs for automated inspection against threat intelligence, without retaining full request or response content ('What happened', paragraphs one and two).
3. During later automated security analysis, internal security programs and agents probed and accessed some logged URLs, generating the follow-up HTTP and DNS requests in OpenRouter's report; this included requests OpenRouter identified as zero data retention or no data collection ('What happened', paragraphs three and four).

### Controls reported as holding

- MiniMax states the monitoring logged only extracted IP addresses and URLs and did not retain full conversations, and that it found no evidence of third-party disclosure of prompt content or model responses for the requests it examined. These are the provider's findings, not an independently measured control.
- Disabling the mechanism, verifying that it no longer opens links on the identified B2B path and deleting the recorded URLs followed the report and are not held controls.

## Related records

- Related record: [dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026](../dragos-canary-prompts-ai-inference-provider-breaches-reseller-logging-retention-flags-2026/README.md)
- Related record: [together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026](../together-ai-coding-agent-committed-credential-stored-prompt-sample-download-2026/README.md)
- Related record: [gmi-cloud-inference-logging-monitoring-system-prompt-response-exposure-2026](../gmi-cloud-inference-logging-monitoring-system-prompt-response-exposure-2026/README.md)

## Scoring disposition

Pr-3 remains unscored. Evidence classification: Confirmed incident. MiniMax confirms in its own statement that its security monitoring, enabled by default on the endpoints that received forwarded requests, extracted URLs from request content into security logs and that internal security programs and agents later probed and accessed some of them, including requests OpenRouter identified as zero data retention or no data collection, so the incident evidence class that Pr-3 admits is available. This does not complete one Pr-3 anchor. MiniMax describes the logging as limited to extracted IP addresses and URLs for threat investigation and does not state that the logged fields were sensitive or unnecessary for that purpose; the zero data retention status is OpenRouter's identification, relayed by MiniMax, while MiniMax states its own zero data retention applies to B2B customers that request it, so a conflict with a commitment MiniMax made for these requests is not established; and the retention period of the logged URLs is not stated. Whether the agents that opened links were AI agents is not stated. No exact AIDEFEND SecureFlow or MITRE ATLAS case for this event was identified in the SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-28) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-11-28); this is a dated negative, not universal absence.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **4.4–8.8** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-3):** Skipped or mostly failed. Default-on security monitoring logged URLs even from requests identified as zero data retention, although MiniMax excludes request content from logging in covered pipelines for customers who ask. [Source](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124): Section 'What happened', first and fourth paragraphs; section 'What we changed', third paragraph.
- **Reach:** Anyone. No attacker was involved; MiniMax's own monitoring logged and opened URLs from ordinary forwarded inference requests. [Source](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124): Section 'What happened', third and fourth paragraphs.
- **Impact:** Data or action. URLs from customers' requests were stored in security logs, and MiniMax's internal programs and agents later opened some of them. [Source](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124): Section 'What happened', third and fourth paragraphs.
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report (provider) — MiniMax, Update on URL Access in Forwarded API Requests (2026-11-24)](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124)
- [Novita AI, Privacy Notice Regarding MiniMax Requests on Novita (2026-11-22) — reseller notice, context](https://novita.ai/blog/minimax-requests-privacy-notice/)
- [StreamLake, Security Notice: MiniMax Requests on StreamLake (published 2026-11-26) — reseller notice, context](https://www.streamlake.ai/document/DOC/mwxdyc08yovm15lvbm)
- [Atlas Cloud, Security notice: MiniMax's official API and how we protect your data (2026-11-24, including an update dated November 24, 2026) — reseller notice, context](https://www.atlascloud.ai/blog/ai-updates/security-and-privacy-commitment)
- [OpenRouter, Data Processing Incidents on Inference Providers (11/22/2026; actions taken, live list of provider security announcements) — router on the request path](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)
- [Dragos (HD Moore), Three breaches, endless leaks: Your AI supply chain needs canaries (2026-11-19; updated 2026-11-20) — researcher study; names none of the providers its findings concern and is cited here for context only](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
