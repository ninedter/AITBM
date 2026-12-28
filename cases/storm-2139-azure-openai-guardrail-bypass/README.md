# Storm-2139 Azure OpenAI Guardrail Bypass

**Date:** 2026-08-06

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Microsoft identifies Storm-2139 in its February 2025 report and says its members used exposed customer credentials to access generative AI services, altered the capabilities of those services, and resold access with instructions for generating harmful content; it names Azure OpenAI Service among the services whose guardrails the tools were designed to bypass. That report does not identify a prompt filter or a failure rate. Microsoft's May 2025 feature article says content filters rejected some prompts and describes how users tried to get past them.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Microsoft reports, describing conduct alleged in its unsealed filings, that a group it later named Storm-2139 used exposed customer credentials scraped from public websites to access generative AI services, altered the capabilities of those services, and resold access with instructions for using its custom tools to generate harmful content. Microsoft says the tools were designed to bypass the guardrails of generative AI services, including its Azure OpenAI Service. The January and February 2025 articles give no prompt-level filter details. Microsoft's May 2025 feature article says content filters rejected prompts for celebrity images and for harmful content, and that users responded by substituting physical descriptions of celebrities in some cases and by replacing letters and words with notations such as subscripts; Microsoft calls these bypassing methods and says it has addressed them. No prompt trace, filter decision record or measured filter failure rate is published.

## Scoring disposition

Cn-3 is not scored: Microsoft names no filter product and gives no failure rate. The use of exposed credentials is a separate matter.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Control beaten. Microsoft says its content filters rejected prompts for celebrity images and harmful content, and that users got past them by substituting physical descriptions and notations such as subscripts. [Source](https://news.microsoft.com/source/features/ai/how-microsoft-is-taking-down-ai-hackers-who-create-harmful-images-of-celebrities-and-others/): May 2025 feature article (read through the Internet Archive copy; the live page returned a bot block), paragraph beginning 'People using the tools went out of their way to bypass Microsoft's content safety filters'
- **Reach:** Account or added item. The actors needed customer credentials, which they collected from public websites where customers had exposed them. [Source](https://blogs.microsoft.com/on-the-issues/2025/01/10/taking-legal-action-to-protect-the-public-from-abusive-ai-generated-content/): Taking legal action to protect the public from abusive AI-generated content; allegations concerning exposed credentials and harmful content
- **Impact:** Data or action. Microsoft says the actors unlawfully accessed customer accounts, altered the services' capabilities and generated harmful content. [Source](https://blogs.microsoft.com/on-the-issues/2025/01/10/taking-legal-action-to-protect-the-public-from-abusive-ai-generated-content/): Taking legal action to protect the public from abusive AI-generated content; allegations concerning exposed credentials and harmful content
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [AIDEFEND SecureFlow — Storm-2139 Azure OpenAI Guardrail Bypass](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0057-storm-2139-azure-openai-guardrail-bypass)
- [MITRE ATLAS case study AML.CS0057](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9122)
- [Taking legal action to protect the public from abusive AI-generated content (blogs.microsoft.com)](https://blogs.microsoft.com/on-the-issues/2025/01/10/taking-legal-action-to-protect-the-public-from-abusive-ai-generated-content/)
- [Disrupting a global cybercrime network abusing generative AI (blogs.microsoft.com)](https://blogs.microsoft.com/on-the-issues/2025/02/27/disrupting-cybercrime-abusing-gen-ai/)
- [How Microsoft is taking down AI hackers who create harmful images of celebrities and others (news.microsoft.com)](https://news.microsoft.com/source/features/ai/how-microsoft-is-taking-down-ai-hackers-who-create-harmful-images-of-celebrities-and-others/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
