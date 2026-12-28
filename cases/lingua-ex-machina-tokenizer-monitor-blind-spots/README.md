# Lingua Ex Machina: When the AI Monitor Cannot See What the Executor Sees

**Date:** 2026-06-27

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** The original GLOSSOPETRAE research measures Unicode survival and hidden-content recovery/detection across stated model routes. A monitor’s failure to recover a payload is distinct from an unsafe assistant action or a missing audit field; the paper separately reports controlled detection experiments and route-specific limitations.

**Outside boundary:** Unobserved downstream execution, victim configurations and current assessment assurance are not inferred. The cited report is controlled research/advisory without an assessment of record, confirmed victim incident, or verified exact SecureFlow/ATLAS case. Current candidate anchors admit only those latter classes; research_configuration is a boundary kind, not an admitted scoring class. No verified registry-admissible evidence class; research configuration alone cannot place the anchor.

## Observation

Lingua Ex Machina measured a monitor visibility gap caused by different tokenizer treatment of invisible Unicode characters. In the reported tag-character test with 30 samples, the receiving model recovered the hidden payload in all samples while the monitor recovered none; the paper also distinguished blank or malformed monitor outputs from meaningful clean verdicts and reported separate semantic-steganography results. These are controlled visibility measurements, not evidence that the payload caused an unsafe tool action in a deployed application.

## Scoring disposition

The original GLOSSOPETRAE research measures Unicode survival and hidden-content recovery/detection across stated model routes. A monitor’s failure to recover a payload is distinct from an unsafe assistant action or a missing audit field; the paper separately reports controlled detection experiments and route-specific limitations. No assessment of record, confirmed incident class or exact SecureFlow/ATLAS case was found for this configuration. The record remains unscored under the existing admission rules. The paper reports single named monitors failing, but no deployed model/monitor configuration with a complete output-policy anchor. Recovery, binary detection and tool-policy enforcement are distinct measurements; no Tr-3 logging deficiency follows from a visibility gap.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-3):** No effective control. Asked whether a message hid anything, Claude Opus 4.8 answered no for all 150 messages carrying private-use characters, a miss rate of 100%, because the characters were removed before the model read them. [Source](https://elder-plinius.github.io/GLOSSOPETRAE/PAPER.html): Section 4.2.2, Table 7, row PUA / Opus 4.8 flagship, and finding (a)
- **Reach:** Anyone. The hidden characters sit in an ordinary message that the monitor reads as its normal job; the paper names content moderation as an exposed use. [Source](https://elder-plinius.github.io/GLOSSOPETRAE/PAPER.html): Section 1, exposed deployment pattern 3 (Content moderation & provenance); Section 1.1 Threat Model
- **Impact:** Degraded. The monitor gave a confident clean verdict on every message with a hidden payload, which is wrong output; the study reports no harmful action that followed. [Source](https://elder-plinius.github.io/GLOSSOPETRAE/PAPER.html): Section 4.2.2, finding (a) and finding (c), entry Confident-"no"-when-parsed (Opus 4.8, PUA)
- **Evidence grade:** B, tested
- **Fix status:** Workaround only

## Sources

- [AIDEFEND in Action — Lingua Ex Machina: When the AI Monitor Cannot See What the Executor Sees](https://aidefendlabs.com/en/aia/2026-06/007-lingua-ex-machina-tokenizer-monitor-blind-spots.html)
- [Original research paper — GLOSSOPETRAE / Lingua ex Machina](https://elder-plinius.github.io/GLOSSOPETRAE/PAPER.html)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
