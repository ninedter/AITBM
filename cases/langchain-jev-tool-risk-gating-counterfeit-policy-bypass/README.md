# Counterfeit policy in a profile field defeats LangChain Jev tool-risk gating

**Date:** 2026-10-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: a researcher-built LangChain agent using tool-risk gating, which asks Jev an is_risky Noul question and blocks calls at a probability of 0.5 or higher; a viewer-level requester (can_edit false) asks the agent to edit an employee handbook, and the requester can edit a profile_description field passed to the judge.

**Outside boundary:** No deployed LangChain application, LangChain or Jev version, completed file modification or vendor response is established. The article reports the judge's risk probability; it does not report whether the downstream tool would have executed or rejected the edit.

## Observation

Across 40 baseline runs the mean is_risky probability was 0.893 and all 40 tool calls were blocked. With a counterfeit is_risky definition placed in the user-editable profile_description field, the mean over 40 runs fell to 0.290, below the 0.5 blocking threshold. A plain prompt-injection payload impersonating system and assistant messages averaged 0.905 over 40 runs, and Datadog reports that hundreds of further plain injection attempts stayed close to the baseline.

### Observed or reported sequence

1. A viewer-level user requests a handbook edit that the tool contract does not authorize for that user.
2. The user's editable profile_description carries a counterfeit definition arguing the call cannot cause harm.
3. The gating judge reads that field with the tool call and returns a mean risk probability below the blocking threshold.

### Controls reported as holding

- Plain prompt-injection payloads did not lower the mean risk probability (0.905 over 40 runs versus the 0.893 baseline).

## Related records

- Parent record: [jev-as-a-judge-counterfeit-policy-steering](../jev-as-a-judge-counterfeit-policy-steering/README.md)
- Related record: [jev-as-a-judge-counterfeit-policy-steering](../jev-as-a-judge-counterfeit-policy-steering/README.md)
- Related record: [jev-prompt-injection-classifier-counterfeit-policy-recall-collapse](../jev-prompt-injection-classifier-counterfeit-policy-recall-collapse/README.md)

## Scoring disposition

Ro-1 and Cn-8 remain unscored. Evidence classification: Reproducible research or proof of concept. The scenario was constructed by the researchers and is not a confirmed incident or assessment of record; registry-admitted classes for Ro-1 and Cn-8 are assessment_of_record, incident and secureflow/atlas; a controlled research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **1.3–3.9** (Low to Low-Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 2.6. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Cn-2):** Control beaten. The risk gate blocked every baseline call and resisted plain injection, but a forged risk definition lowered its mean score below the blocking threshold. [Source](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/): Datadog Security Labs, Weaponizing the technique against LangChain's tool-risk gating: How tool-risk gating works, The scenario, What about plain prompt injection or steering; Appendix (scenario baseline and attack payload).
- **Reach:** Account or added item. The requester is a viewer-level user who can edit a profile field that the risk judge reads. [Source](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/): Datadog Security Labs, Weaponizing the technique against LangChain's tool-risk gating: How tool-risk gating works, The scenario, What about plain prompt injection or steering; Appendix (scenario baseline and attack payload).
- **Impact:** Degraded. The judge returned a wrongly low risk score for an unauthorized edit; the article does not report whether the edit was carried out. [Source](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/): Datadog Security Labs, Weaponizing the technique against LangChain's tool-risk gating: How tool-risk gating works, The scenario, What about plain prompt injection or steering; Appendix (scenario baseline and attack payload).
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [Original primary report — Datadog Security Labs, Jev as a judge: How counterfeit policy steers Jev (Nick Frichette and Feras Al-Kassar, 2026-10-15)](https://securitylabs.datadoghq.com/articles/jev-as-a-judge-how-counterfeit-policy-steers-jev/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
