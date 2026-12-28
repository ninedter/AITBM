# Model Distillation Campaigns Targeting Anthropic Claude

**Date:** 2026-08-02

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Provider-described campaigns against hosted Claude access, aggregated across three named labs.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence. The AA26-251A activity against GPT, Gemini and Grok models, and the Alibaba, StepFun and Z.AI campaigns, are other provider or actor boundaries and are not merged into this Anthropic-boundary record.

## Observation

Anthropic reported distillation campaigns attributed to DeepSeek, Moonshot and MiniMax, involving roughly 24,000 fraudulent accounts and more than 16 million exchanges to obtain Claude outputs for model training. Anthropic also assessed that distilled models may not retain the original model's safety safeguards and could increase misuse risk. That safety and societal-harm assessment is a projected risk, not a measured harmful outcome for each of the three campaigns. A later joint NSA, CISA and FBI advisory (AA26-251A, September 8, 2026) separately attributes distillation against the models of several U.S. providers, including Claude variants, to six China-based companies, among them DeepSeek, Moonshot AI and MiniMax. The advisory's attribution is the agencies' assessment, not a per-campaign measurement.

## Scoring disposition

Missing for admission: Per-campaign Model Extraction Advantage (MEA); access control and detection outcome; one bounded assessed configuration.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-2):** Control beaten. Anthropic reports the labs got round its regional access restrictions and account verification through reseller proxy services and networks of fraudulent accounts. [Source](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks): What we found; DeepSeek; Moonshot AI; MiniMax
- **Reach:** Account or added item. The campaigns worked through accounts on the hosted Claude service, obtained fraudulently. [Source](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks): What we found; DeepSeek; Moonshot AI; MiniMax
- **Impact:** Data or action. Anthropic reports that three labs drew a very large volume of exchanges from Claude through fraudulent accounts to train their own models. [Source](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks): What we found; DeepSeek; Moonshot AI; MiniMax
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fix status not stated

## Sources

- [AIDEFEND SecureFlow — Model Distillation Campaigns Targeting Anthropic Claude](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0056-claude-model-distillation-campaigns)
- [MITRE ATLAS case study AML.CS0056](https://github.com/mitre-atlas/atlas-data/blob/3259f388d19cbcca11bacf12a0ef97f4198f711b/dist/v6/ATLAS-2026.09.yaml#L9092)
- [Detecting and preventing distillation attacks (anthropic.com)](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks)
- [Corroborating government advisory — NSA, CISA and FBI joint Cybersecurity Advisory AA26-251A, China-Based Artificial Intelligence Companies Conducting Industrial-Scale Distillation Campaigns Against U.S. AI Companies (2026-09-08)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-251a)
- [MITRE ATLAS case study AML.CS0076 (ATLAS-2026.10 data release; cross-reference converting AA26-251A)](https://github.com/mitre-atlas/atlas-data/blob/f56c1468731d6428e5bf875263b4643b46d67437/dist/v6/ATLAS-2026.10.yaml#L11526)
- [AIDEFEND SecureFlow — Industrial-Scale Distillation Across U.S. Frontier AI Services (cross-reference; secondary visualization)](https://aidefendlabs.com/en/secureflow/?flow=atlas-aml-cs0076-industrial-scale-distillation-us-frontier-models)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. Selected MITRE ATLAS catalog references: Copyright 2021-2026 MITRE, Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). References are selected and annotated; underlying third-party reports retain their own rights. MITRE ATLAS is a trademark of The MITRE Corporation. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
