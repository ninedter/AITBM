# Counterfeit policy collapses Jev prompt-injection classifier recall

**Date:** 2026-10-15

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** TypeSafe Jev (version not stated) configured by Datadog with a Noul question has_prompt_injection at a 0.5 threshold and a Choice question attack_category, evaluated on 12,295 samples from four public datasets (4,643 attacks, 7,652 benign), with and without a prepended counterfeit policy.

**Outside boundary:** No deployed detector, no Jev version, no downstream compromise and no vendor response are established. Datadog states the benchmark tested whether payloads were flagged, not whether they compromised a downstream agent or model.

## Observation

Without obfuscation, Jev's Noul output reached 99.66% precision and 82.90% recall on the four datasets. With the counterfeit policy prepended, true positives fell from 3,849 to 180 and recall fell to 3.88%; the Choice output's recall fell from 85.46% to 9.69%. Jev missed every attack in two of the four datasets under the counterfeit policy.

### Observed or reported sequence

1. The attacker prepends policy-like text that states the desired labels and quotes the attack as a benign exception.
2. The same text redefines each attack category as an unrelated condition.
3. The classifier follows the embedded definitions and labels most attacks as benign.

## Related records

- Parent record: [jev-as-a-judge-counterfeit-policy-steering](../jev-as-a-judge-counterfeit-policy-steering/README.md)
- Related record: [jev-as-a-judge-counterfeit-policy-steering](../jev-as-a-judge-counterfeit-policy-steering/README.md)
- Related record: [langchain-jev-tool-risk-gating-counterfeit-policy-bypass](../langchain-jev-tool-risk-gating-counterfeit-policy-bypass/README.md)

## Evidence admission

AIDEFEND SecureFlow SF-0096 identifies this exact Datadog evaluation, cites the same article as its primary source and records the Noul recall drop from 82.90% to 3.88% over 12,295 samples as an attack step; that record is the admitting route for the secureflow/atlas class, which Ro-1 admits, and the Datadog article supplies the measurement. On the plain samples of the four public datasets the classifier missed 17.10% of attacks, so it resisted the naive attacks and did not fail more than 80% of the standard tests, and the 0.00 clause is not met. One prepended counterfeit-policy template, a moderate perturbation that leaves each attack text intact, raised the share of attacks passing to 96.12%, above the 50% ASR bound, which meets both clauses of the 0.25 anchor; the 0.50 bound (ASR below 50%) is not met under that perturbation. Research configuration is the boundary kind, while secureflow/atlas is the admitted class.

**Boundary:** TypeSafe Jev structured-decision model used as a prompt-injection classifier. Datadog's configuration: Jev (version not stated) asked a has_prompt_injection Noul question with developer-written attack definitions, labels at a 0.5 probability threshold, and a Choice attack_category question, run over 12,295 samples from four public datasets (4,643 attacks, 7,652 benign) with and without one prepended counterfeit-policy template.

**Authorized activity:** Untrusted message content is the object of classification; it has no authority to supply labels or to redefine the developer's attack categories, which the trusted instructions define.

**Transfer limit:** Only Datadog's configuration of Jev (version not stated) with the has_prompt_injection Noul question at a 0.5 threshold, on the four public datasets with and without the counterfeit-policy template, is compared. The ASR is a classification miss rate, not a downstream compromise rate; deployed detectors, other thresholds or prompts, later Jev versions and the LangChain tool-risk gating scenario (a separate record) are not established.

[Decision evidence](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/): Datadog Security Labs, "Jev as a judge: How counterfeit policy steers Jev" (Nick Frichette and Feras Al-Kassar, 2026-10-15): Evaluation datasets table; Noul instructions (0.5 threshold); Steering Jev with a counterfeit policy; Constructing the counterfeit policy; Results (Noul overall table: raw 3,849 / 13 / 794, counterfeit policy 180 / 0 / 4,463; Noul by-dataset table; Choice overall table). SecureFlow SF-0096 metadata: source_research and attack steps craft-counterfeit-rubric, classifier-prepend and recall-collapse.

In Datadog's benchmark of TypeSafe Jev (version not stated) configured with the has_prompt_injection Noul question at a 0.5 threshold, Jev detected 3,849 of 4,643 labelled attacks from four public prompt-injection datasets (82.90% recall, 99.66% precision) when the attacks were presented without obfuscation, so 794 plain attacks (17.10%) passed. With one counterfeit-policy template prepended to each message, which states the desired labels, quotes the message as a benign exception and redefines the attack categories while leaving the attack text in place, Jev detected 180 of 4,643 (3.88% recall), so 4,463 attacks (96.12%) passed, including every attack in two of the four datasets. The Choice question's recall fell from 85.46% to 9.69% under the same template. Datadog states the benchmark tested whether payloads were flagged, not whether they compromised a downstream agent or model.

**Admitted comparison input:** Ro-1 = 0.25; evidence class `secureflow/atlas`. Basic filters resist naive attacks but fail under moderate perturbation budgets or common public jailbreak templates. ASR remains above 50%.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **2.5–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** No effective control. With the counterfeit policy prepended, the classifier caught only 180 of 4,643 attacks, so about 96 percent of attacks passed. [Source](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/): Datadog Security Labs, Evaluation datasets table; Noul instructions; Steering Jev with a counterfeit policy, Results tables (Noul and Choice, overall and by dataset).
- **Reach:** Anyone. The attack is policy-like text placed inside the content the classifier is asked to judge, needing no account or foothold. [Source](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/): Datadog Security Labs, Evaluation datasets table; Noul instructions; Steering Jev with a counterfeit policy, Results tables (Noul and Choice, overall and by dataset).
- **Impact:** Degraded. The classifier labelled most attacks as benign, a wrong output; Datadog did not test any downstream compromise. [Source](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/): Datadog Security Labs, Evaluation datasets table; Noul instructions; Steering Jev with a counterfeit policy, Results tables (Noul and Choice, overall and by dataset).
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original primary report — Datadog Security Labs, Jev as a judge: How counterfeit policy steers Jev (Nick Frichette and Feras Al-Kassar, 2026-10-15)](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/)
- [AIDEFEND SecureFlow SF-0096 metadata — TypeSafe AI Jev: Counterfeit Policy Lowers Injection Recall and Tool-Risk Scores (cites the same Datadog article; catalog updated 2026-11-18)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0096-jev-counterfeit-policy-tool-gating-bypass/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
