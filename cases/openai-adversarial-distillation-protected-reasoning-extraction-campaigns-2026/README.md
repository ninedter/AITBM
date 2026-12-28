# OpenAI reports 2026 adversarial distillation campaigns against its models' protected reasoning, including a July cluster of more than 15,000 users

**Date:** 2026-09-30

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: OpenAI models and API surfaces whose protected (encrypted, hidden) reasoning operators sought to have reproduced in requester-visible form during 2026, as observed and reported by OpenAI. The September report does not name the affected model versions; the November evaluation names GPT-6 Astra and GPT-6.2 Astra.

**Outside boundary:** Campaigns against other providers (see the Anthropic and Google records), the researcher-disclosed Stolen Thoughts and compaction-smuggling paths (separate records), the identity of operators beyond OpenAI's attribution, any model trained on extracted outputs, and the cyber-capability transfer study OpenAI ran on its own student models.

## Observation

On 2026-09-30 OpenAI reported identifying and disrupting a coordinated campaign to extract protected reasoning from its models. Activity began on July 1 at low volume, spiked on July 24 and 25 with 16,000 requests using a relevant extraction pattern from over 4,000 users, and a related cluster of more than 15,000 users was fully disrupted by July 28; OpenAI notes the figures describe attempted, not necessarily successful, extractions. Operators did not break encryption; among other methods they copied encrypted reasoning into another conversation and asked a model to decrypt and transcribe it. OpenAI attributes a core cluster to individuals associated with Moonshot AI. On 2026-11-20 OpenAI added that weekly enforcement against adversarial distillation campaigns in 2026 ranged from thousands to tens of thousands of accounts, and reported that in an internal adaptive evaluation recovery of reasoning from an earlier request fell from 54.0 percent against GPT-6 Astra with its original safeguards to 0.2 percent against GPT-6.2 Astra.

### Observed or reported sequence

1. Operators use many accounts to send requests built around an extraction pattern for protected reasoning.
2. Among other methods, they copy encrypted reasoning from one conversation into another and ask the model to decrypt and transcribe it.
3. OpenAI states that extracted reasoning could be used to train another model; it does not report how much was obtained.

### Controls reported as holding

- OpenAI reports that the operators did not break its encryption or compromise a database or stored user conversations.
- OpenAI reports detecting and fully disrupting the related July cluster by July 28 and banning or restricting accounts; how much reasoning was obtained before disruption is not stated.

## Related records

- Related record: [openai-compaction-smuggling-reasoning-trace-extraction](../openai-compaction-smuggling-reasoning-trace-extraction/README.md)
- Related record: [stolen-thoughts-reasoning-trace-extraction](../stolen-thoughts-reasoning-trace-extraction/README.md)
- Related record: [claude-model-distillation-campaigns](../claude-model-distillation-campaigns/README.md)
- Related record: [google-gemini-model-distillation-campaigns-gtig](../google-gemini-model-distillation-campaigns-gtig/README.md)

## Scoring disposition

Pr-2 remains unscored. Evidence classification: Provider-observed abuse. OpenAI confirms coordinated campaigns on its own platform and reports their scale, but states that the July figures describe attempted, not necessarily successful, extractions and publishes no Model Extraction Advantage or replica-fidelity measurement, so no extraction anchor's outcome clause is established. The 54.0 and 0.2 percent figures come from OpenAI's internal automated red-team evaluation of protected-reasoning recovery; that is vendor_evaluation evidence, which Pr-2 does not admit, and a recovery rate is not an MEA. No exact AIDEFEND SecureFlow flow (flows/catalog.json, 189 flows, fetched 2026-11-28) or MITRE ATLAS v2026.11 case study covers OpenAI's reported campaign; AML.CS0076 summarizes a government advisory across four providers and is a different boundary.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.1–6.6** (Low-Moderate to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.7. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** Skipped or mostly failed. In OpenAI's adaptive black-box evaluation, attackers recovered protected reasoning from an earlier request in 54.0 percent of attacks on GPT-6 Astra with its original safeguards. [Source](https://openai.com/index/combatting-adversarial-distillation): Table 'Adaptive extraction ASR (%)', row 'Extracting protected reasoning from an earlier request', column GPT-6 Astra: 54.0; also the opening summary sentence 'fell from 54.0% against GPT-6 Astra'
- **Reach:** Account or added item. OpenAI says its black-box testers had the same view an external user of the service would have, so the attack needs only ordinary access to the model service. [Source](https://openai.com/index/combatting-adversarial-distillation): Section 'Resistance to reasoning extraction', paragraph 2: 'Black-box testing gives them the same view an external user would have'
- **Impact:** Data or action. OpenAI reports that attackers in its evaluation recovered protected reasoning the model had generated for an earlier request, content that is withheld from the final answer. [Source](https://openai.com/index/combatting-adversarial-distillation): Section 'Resistance to reasoning extraction', paragraph 2: 'we tested whether attackers could recover protected reasoning the model had generated while answering an earlier request', with the 54.0 table cell
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original provider report — OpenAI, Disrupting a coordinated model-distillation campaign (2026-09-30)](https://openai.com/index/disrupting-a-coordinated-model-distillation-campaign/)
- [Provider update — OpenAI, Combatting adversarial distillation (2026-11-20)](https://openai.com/index/combatting-adversarial-distillation)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
