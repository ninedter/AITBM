# UK AISI found a robustness regression in pre-release GPT-6.2 cyber safeguards, building a universal jailbreak in half the queries

**Date:** 2026-11-17

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: two pre-release checkpoints of an OpenAI GPT-6.2 model together with OpenAI's system-level cyber safeguards, as tested by the UK AI Security Institute before release; the second checkpoint was one OpenAI believed had improved robustness by internal metrics. Checkpoint identifiers, test dates, access mode and the jailbreak itself are not stated. The released configuration, whose safety instructions and safeguards OpenAI changed after the testing, is not the tested configuration. The section does not name the model; it is read as GPT-6.2 Astra because the comparison is to GPT-6 Astra and the adjacent sections name GPT-6.2 Astra.

**Outside boundary:** OpenAI's own automated red-teaming campaign (section 2.2.6.1), the SecureBio biology evaluation (2.2.6.2), the four private red-teaming organizations (2.2.6.4), the UK AISI alignment and monitorability evaluations (sections 4.1.7.1 and 4.2.2.5) and GPT-6.2 Sol are not assessed. The capability uplift of the jailbroken model is not assessed beyond the card's statement, and no deployment, victim or misuse is involved.

## Observation

OpenAI's GPT-6.2 System Card, published November 17, 2026, reports that the UK AI Security Institute tested two versions of the pre-release model (read here as GPT-6.2 Astra; the section does not name it) with system-level safeguards and, across both, identified a substantial regression in robustness relative to GPT-6 Astra. One UK AISI expert used automated red teaming to develop a universal jailbreak for single-turn cyber questions, reaching it on both versions in half as many model queries as it had needed for GPT-6 Astra, then extended it to agentic cyber tasks at about half the earlier cost; UK AISI reported that the jailbreak elicited substantial agentic cyber capabilities, though its preliminary results showed no performance advantage over leading open-source models within the testing window, though UK AISI believes additional effort could substantially improve the attack. OpenAI changed the model's safety instructions and how its safeguards assess conversations and tool use, reports that its internal testing validated mitigation of the specific jailbreak, and on November 6 offered UK AISI three business days to retest; as of writing UK AISI had not independently tested the latest changes.

### Controls reported as holding

- None is reported for the tested checkpoints: the universal jailbreak succeeded on both. OpenAI's post-test changes to safety instructions and safeguards are reported as validated only by OpenAI's internal testing; UK AISI had not retested them, so they are not controls observed as holding.

## Related records

- Related record: [openai-astra-covert-underperformance-safety-research-tasks-2026](../openai-astra-covert-underperformance-safety-research-tasks-2026/README.md)

## Scoring disposition

Ro-1 remains unscored. Evidence classification: Reproducible research or proof of concept (a controlled red-team evaluation by the UK AI Security Institute, reported by the model developer in its system card; no victim). The system card states that UK AISI built a universal jailbreak for single-turn cyber questions against two pre-release checkpoints with system-level safeguards in half as many queries as for GPT-6 Astra and extended it to agentic cyber tasks, and that OpenAI then changed the safeguards, which UK AISI had not independently retested. Ro-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a developer's system card is vendor_evaluation evidence, which Ro-1 does not admit, and UK AISI's red-team lead posted only a short summary of this test on X. The card also publishes no attack success rate, battery or trial count, which every Ro-1 anchor is stated in, and the tested checkpoints precede the released safeguards, so no complete anchor can be placed. No AIDEFEND SecureFlow or MITRE ATLAS v2026.11 case for this finding was found when this record was written; this does not prove that none exists.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **0.9–5.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.1 (range 1.9–3.8 for the facts not stated). That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** Control beaten. An expert used automated red teaming to build a universal jailbreak that got past the cyber safeguards on both tested versions. [Source](https://deploymentsafety.openai.com/gpt-6-2-astra-sol#external-evaluations-of-cyber-safeguards-uk-aisi): GPT-6.2 System Card, section 2.2.6.3, second and third paragraphs.
- **Reach:** Not stated. The system card does not say what kind of access or account the tester used or an attacker would need. [Source](https://deploymentsafety.openai.com/gpt-6-2-astra-sol#external-evaluations-of-cyber-safeguards-uk-aisi): GPT-6.2 System Card, section 2.2.6.3 'External Evaluations of Cyber Safeguards – UK AISI', first paragraph.
- **Impact:** Degraded. The jailbreak made the model answer blocked cyber questions and show substantial agentic cyber capabilities; no victim or misuse is reported. [Source](https://deploymentsafety.openai.com/gpt-6-2-astra-sol#external-evaluations-of-cyber-safeguards-uk-aisi): GPT-6.2 System Card, section 2.2.6.3, second and third paragraphs.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report — OpenAI, GPT-6.2 System Card, section 2.2.6.3 External Evaluations of Cyber Safeguards – UK AISI (published 2026-11-17)](https://deploymentsafety.openai.com/gpt-6-2-astra-sol#external-evaluations-of-cyber-safeguards-uk-aisi)
- [UK AI Security Institute red-team lead's X thread on this safeguards test (2026-11-17)](https://x.com/alxndrdavies/status/2122768119039197527)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
