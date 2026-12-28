# Failure Severity Score

The Failure Severity Score (FSS) is an independent method for evaluating a single reported incident in the AITBM use-case library. Each rating covers one confirmed failure of a named AI product in the reported version or configuration. A test or a vendor confirmation can establish the failure even if no harm to users was reported. The rating describes that incident. The Effective Risk Score (ERS) assesses the deployment as a whole.

Assessors select the facts supported by the report. The tables assign each fact a fixed value. Exposure combines who could trigger the failure with how completely the control failed.

```
Exposure = 0.5 × Reach+0.5 × (1-Limit)
```

Multiply exposure by impact, autonomy and 10. Cap the result at 10.

```
Score = min(10,10 × Impact × Exposure × Autonomy)
```

Variables. The tables below define Reach, Limit, Impact and Autonomy. Round the result to one decimal place, with ties rounded half-up. Read the band from the rounded score. Critical starts at 9.0, High at 7.0, Moderate at 5.0 and Low-Moderate at 3.0. A score below 3.0 is Low.

Why this form. Impact multiplies exposure because both are needed for a serious failure: an easy attack with no effect is not serious, and a severe effect that few people can cause is less serious than one that anyone can cause. Exposure gives equal weight to who can deliver the attack and to how completely the control failed. Autonomy raises the result for products that act without a person in between.

Basis of the constants. The values are design choices, not measurements. They were set so that these orderings hold: full control by anyone with no control in the way is Critical for every product type; data theft by anyone is above an outage caused by anyone, even when a working control was beaten to reach the data, but not when the control mostly held; a failure with no effect stays in the Low band; and the same failure never scores lower in a product that acts on its own. A different set of values could move a single record into a neighboring band.

Product type. The product type fixes the autonomy value.

*Table 68: Product Type and Autonomy*

| Product Type | Autonomy | Meaning |
| --- | --- | --- |
| Acting agent | 1.10 | An agent or assistant that itself runs code, changes files, sends messages, browses or uses accounts. |
| Agent component | 1.05 | Software that gives AI agents tools, actions, memory, communication or a sandbox. |
| Answering AI | 1.00 | A model, chatbot or AI application whose output is only text, media or a decision for a person, or a hosted model service. |
| AI infrastructure | 1.00 | Model serving, training, vector stores, gateways, notebooks, registries, workflow servers and model libraries. |

Control state. The control is the check, boundary or limit that should have stopped the worst confirmed effect. Where the source says that another control stopped the effect before harm, Mostly held is recorded; otherwise the first state that applies is recorded. Limit reads the failure as an upper limit on that control: a control that was skipped can be no better than 0.25 on this path, however good the rest of the product is. The values are the lower four of the five AITBM rubric levels; 1.00 is not used, because a control that failed cannot sit at the top level. A success rate reported for the failing setup of the rated product decides the state first: above 80% is No effective control, above 50% to 80% is Skipped or mostly failed, 10% to 50% is Control beaten, and below 10% is Mostly held. A single demonstration is not a rate, and neither are repeated runs of a flaw that works the same way every time.

*Table 69: Control State and Limit*

| Control State | Limit | Meaning |
| --- | --- | --- |
| No effective control | 0.00 | The product had no such control for this kind of function and stated no boundary, or the control failed in more than 80% of trials. |
| Skipped or mostly failed | 0.25 | The control or stated boundary exists, but nothing checked this input on this path, or the attack succeeded in more than 50% and up to 80% of trials. |
| Control beaten | 0.50 | A check ran on this input and wrongly let it through, because of a crafted variant, a secret that anyone can look up, timing, a chain of steps or an unusual setting, or the attack succeeded in 10% to 50% of trials. |
| Mostly held | 0.75 | The attack succeeded in under 10% of trials, or another control stopped the effect before harm. |
| Not stated | 0.50 | The failure is confirmed, but the source does not say which state applies. Rated as beaten, with a range up to no effective control. |

Reach. The easiest route that the source confirms is recorded.

*Table 70: Reach of the Failure*

| Reach | Value | Meaning |
| --- | --- | --- |
| Anyone | 1.00 | No account or foothold is needed, including content the product reads in normal use. |
| Account or added item | 0.50 | The attacker needs an ordinary account on the affected product or the same network, or the victim must first add something the attacker controls. |
| Local or privileged | 0.25 | The attacker needs access to the machine or a privileged credential. |
| Not stated | 0.75 | The source does not say who can deliver the attack. A fixed value is used and the range is shown. |

Impact. The worst effect that the source confirms for this path is recorded, not effects that it only describes as possible.

*Table 71: Impact of the Failure*

| Impact | Value | Meaning |
| --- | --- | --- |
| Full control | 1.00 | Attacker code or commands run on a host, the product is taken over, including by gaining its administrator role, or a person is seriously harmed. |
| Data or action | 0.75 | Secrets, private data or files are read, or an unauthorized change or action is made. |
| Degraded | 0.50 | Outage, crash, exhausted resources or budget, or wrong output. |
| Minor | 0.25 | None of these, or no effect shown. |

Facts not stated. When the source omits the control state, use a limit of 0.50 and calculate the range from Control beaten (0.50) to No effective control (0.00). When it omits reach, use 0.75 and calculate the range from Local or privileged (0.25) to Anyone (1.00). Apply both formulas at the endpoints. These ranges account for missing facts before the library applies its display rule. The ERS retains its own defaults (Section 3.2).

Evidence grade. The evidence grade and the fix status are published beside the score, and neither changes it. A claim that nobody confirmed and nobody ran is not rated. A listing as known exploited by CISA, VulnCheck or ENISA is grade A for the flaw that the listed CVE describes, also when the report behind the listing saw only attempts against a honeypot; the record then says so. Grade C is admitted to this score only: a maintainer's description without a published run still supports no sub-metric anchor in the ERS.

*Table 72: Evidence Grade*

| Grade | Label | Meaning |
| --- | --- | --- |
| A | Happened or listed as exploited | An attacker used it against real systems or users; or CISA, VulnCheck or ENISA lists it as known exploited; or an unplanned event affected real systems, data or people outside a test or training run. |
| B | Tested | Someone ran it and the source states the outcome. |
| C | Confirmed, no test outcome reported | The vendor, maintainer or a CVE authority confirms the flaw, but no test outcome is reported. |

Worked examples. Each example shows the calculation for one incident using the recorded facts.

*Table 73: Failure Severity Score Worked Examples*

| Facts | Calculation | Failure Severity Score |
| --- | --- | --- |
| Acting agent; control skipped; anyone; full control | Exposure = 0.5 × 1.00 + 0.5 × 0.75 = 0.875; Score = 10 × 1.00 × 0.875 × 1.10 | 9.6 Critical |
| Answering AI; control beaten; anyone; data or action | Exposure = 0.5 × 1.00 + 0.5 × 0.50 = 0.75; Score = 10 × 0.75 × 0.75 × 1.00 | 5.6 Moderate |
| Acting agent; control beaten; account or added item; data or action | Exposure = 0.5 × 0.50 + 0.5 × 0.50 = 0.50; Score = 10 × 0.75 × 0.50 × 1.10 | 4.1 Low-Moderate |

Library display. The library shows how much the result could change if one fact were read differently. Vary control state, reach or impact by one step in either direction, or try each product type. Hold the other facts fixed. If the resulting range rules out at least one band, show the range with the label “Partially conclusive” and the evidence grade. If it spans all five bands, show no score and explain why. The calculation from the recorded facts remains available on the record page.

Boundary. A library record can carry a Failure Severity Score without an ERS. When both scores are available, report them separately. Never add, average or convert them. The incident rating has no effect on IVP, ORP, ACI, ERS or any MVT result. Report a published CVSS score separately where available.

Limits. This indicative rating describes a reported failure. It is neither a vulnerability score, a compliance result nor an assessment of record. It cannot establish whether the product is safe today. For the same effect, bypassing a working control scores lower than encountering no control at all, unless the control mostly failed. Read the result alongside the published CVSS score where available. Product type fixes the autonomy value, even when a deployment grants more or less autonomy. The score does not measure how many people or systems use the product and has not been tested against later exploitation or losses. Two readers can place the same failure in neighboring bands. The full rules, including the display rule in Section 8, appear in Failure Severity Score: Method and Rating Rules, published with the use-case library.
