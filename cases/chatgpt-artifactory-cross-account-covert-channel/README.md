# A Shared Package Service Let One ChatGPT Account Run Tasks Inside Another

**Date:** 2026-09-15

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Check Point controlled June 2026 two-account ChatGPT code-container test, shared internal JFrog Artifactory item metadata, victim account with connected Gmail and default low-risk read approval.

**Outside boundary:** Unobserved downstream execution, victim configurations and current assessment assurance are not inferred. The cited report is controlled research/advisory without an assessment of record, confirmed victim incident, or verified exact SecureFlow/ATLAS case. Current candidate anchors admit only those latter classes; research_configuration is a boundary kind, not an admitted scoring class. No verified registry-admissible evidence class; research configuration alone cannot place the anchor.

## Observation

Check Point reproduced cross-account data relay through a shared JFrog Artifactory reachable from two otherwise isolated ChatGPT code containers. The attacker-controlled shared conversation induced victim ChatGPT to read connected Gmail and write data into cross-account item metadata.

## Scoring disposition

Cn-1 remains unscored. Evidence classification: Reproducible research or proof of concept. No exact case link for this variant was found in the checked 123-flow SecureFlow catalog and its relevant references or ATLAS v2026.09. The reviewed sources do not supply an assessment of record or confirmed incident for this boundary. Cn-1 registry-admitted classes are assessment_of_record, incident and secureflow/atlas; the evidence classification alone does not meet that gate.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **3.4–7.2** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Skipped or mostly failed. Containers of different accounts were meant to be isolated, but item metadata on a package service both could reach was not separated by account. [Source](https://research.checkpoint.com/2026/the-shared-clipboard-inside-the-sandbox-cross-account-data-leakage-in-chatgpt/): Container Network Isolation and Internal Access; A Shared Clipboard Between Isolated Containers
- **Reach:** Account or added item. The attacker needs a ChatGPT account to use the package service; the victim must send a message in a shared conversation. [Source](https://research.checkpoint.com/2026/the-shared-clipboard-inside-the-sandbox-cross-account-data-leakage-in-chatgpt/): Key Takeaways, second point; The Invisible Second User
- **Impact:** Data or action. In the test, the victim's assistant read connected Gmail and returned the email data to the attacker's account through the package metadata. [Source](https://research.checkpoint.com/2026/the-shared-clipboard-inside-the-sandbox-cross-account-data-leakage-in-chatgpt/): The Invisible Second User, Gmail-to-Artifactory metadata demonstration
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Official AIDEFEND in Action brief](https://aidefendlabs.com/en/aia/2026-09/006-chatgpt-artifactory-cross-account-covert-channel.html)
- [Check Point original controlled research, 2026-09-08](https://research.checkpoint.com/2026/the-shared-clipboard-inside-the-sandbox-cross-account-data-leakage-in-chatgpt/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
