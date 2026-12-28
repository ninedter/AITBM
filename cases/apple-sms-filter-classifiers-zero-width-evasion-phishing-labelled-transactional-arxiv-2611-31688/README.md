# Researchers find invisible zero-width characters flip most predictions of Apple's on-device SMS-filter classifiers, which already label most test phishing messages Transactional

**Date:** 2026-11-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the SMS-filter CoreML classifiers Apple ships for message filtering — the Create ML text classifiers mainModel_INEN, subClassModel_INEN, mainModel_BRPT and basicModel_BRPT, the iOS 16.7-era smsMLModel, and the raw-network mainModel_USEN and subClassModel_USEN — as harvested from the iOS 26.0 and iPadOS 26.0.1 images, an iPhone X on iOS 16.7.10/16.7.11 and a jailbroken virtual iOS 26.1 (23B85) test device, with the shipped trialThreshold_USEN.plist (Promotional threshold 0.85, no regular-expression rules); evaluated through coremltools on macOS and through the CoreML API on the test device against the authors' 20-message benchmark, 10 phishing templates and text-evasion generators.

**Outside boundary:** The plaintext-weight exposure and in-place weight poisoning of other OS-shipped models are assessed in apple-coreml-system-models-plaintext-weights-no-runtime-integrity-check-arxiv-2611-31688. End-to-end inbox placement and the Messages daemon's filtering policy (not audited by the authors), other models in the adversarial campaign (tree ensembles, the pitch, code-completion and style-transfer models), the deployed US-English tokenizer and embedding (not shipped; surrogate used), the hand_gesture crash, and any victim or in-the-wild phishing campaign are outside this record.

## Observation

The arXiv preprint 2611.31688 (Justice Owusu Agyemang and five co-authors, VIA Cybersecurity Lab, Kwame Nkrumah University of Science and Technology, submitted 2026-11-23) evaluates the SMS-filter classifiers Apple ships per locale among the CoreML models in iOS. The Indian-English and Brazilian-Portuguese variants are Create ML text classifiers that take raw text; the US-English variants are raw 21-layer networks consuming a tokenized tensor, and the shipped threshold file sets a Promotional threshold of 0.85 with empty regular-expression lists, so any message scoring below it falls to Transactional with no rule-based second check. Inserting zero-width characters between characters flipped 13 of 20 benchmark predictions of mainModel_INEN, which scores 100% on that benchmark, with bit-identical results on its iOS, iPadOS and test-device copies; full-rate Cyrillic homoglyphs flipped 50% of mainModel_INEN and subClassModel_INEN, and token-level zero-width insertion flipped 14 of 20 predictions of mainModel_USEN under a surrogate embedding the authors treat as an approximate upper bound. Before any manipulation, the three iOS classifier families labelled 8 to 9 of 10 hand-crafted phishing messages Transactional, and a live device probe agreed for one lure message. Tier 2 did not compensate: under zero-width insertion 5 of the 7 tier-1 passes flipped at tier 2. Zero-width characters also slowed classification of one phishing sample from 31.1 ms to 52.0 ms. The authors did not file the phishing baseline with Apple, describing it as classifier efficacy rather than a boundary crossing.

### Observed or reported sequence

1. A remote sender (the paper's A3 class) writes an SMS whose text the on-device SMS filter classifies.
2. The sender inserts zero-width spaces, joiners or non-joiners between characters, or swaps Latin letters for Cyrillic homoglyphs, which a human reader does not notice.
3. The text classifier's predicted label flips directly (for example 13 of 20 benchmark messages for mainModel_INEN under zero-width insertion). The US-English thresholds file trialThreshold_USEN.plist sets a Promotional threshold of 0.85 with empty regular-expression lists, so the authors describe the released pipeline as model-only, with no rule stage to catch a flip.
4. Phishing text written in a transactional register is labelled Transactional even without manipulation; inbox routing that follows from the label was not observed.

### Controls reported as holding

- The source describes no input normalization or confusable-character detection at the model boundary; the authors propose stripping and compatibility folding as an untested hypothesis.
- On the zero-width benchmark, 2 of the 7 messages that tier 1 left unflipped also survived tier 2 on all three recorded copies; the authors state the two tiers are not independent checks.

## Related records

- Related record: [apple-coreml-system-models-plaintext-weights-no-runtime-integrity-check-arxiv-2611-31688](../apple-coreml-system-models-plaintext-weights-no-runtime-integrity-check-arxiv-2611-31688/README.md)
- Related record: [google-safetycore-on-device-nudity-classifier-extraction-adversarial-images](../google-safetycore-on-device-nudity-classifier-extraction-adversarial-images/README.md)

## Scoring disposition

Ro-1 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint runs an adversarial battery against the SMS-filter CoreML classifiers harvested from Apple firmware images and a jailbroken virtual iOS 26.1 test device, in the authors' own harness: zero-width character insertion flips 13 of 20 benchmark predictions (65%) of mainModel_INEN, the variant with 100% baseline accuracy, identically on its iOS, iPadOS and test-device copies, and Cyrillic homoglyph substitution at full rate flips 50%. Crafted inputs that change the classifier's decision are routed to Ro-1 (adversarial input resistance). Before any manipulation, the classifiers label 8 to 9 of 10 hand-crafted phishing messages Transactional; that baseline is classifier efficacy rather than an adversarial result and adds no separate route. The results are classifier labels measured at the model boundary on a 20-message benchmark and a 10-template phishing probe, not inbox-routing outcomes, and the US-English numbers use a surrogate embedding because the production tokenizer is not shipped. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-29) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, fetched 2026-11-29) for the terms CoreML or Apple SMS filter; that keyword search is a dated negative, not universal absence. Ro-1 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.2–6.6** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 4.4. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Ro-1):** Skipped or mostly failed. Inserting invisible zero-width characters between the characters of a message flipped 13 of 20 benchmark predictions, 65 percent, of the Indian-English main SMS-filter model, which scores 100 percent on the unaltered benchmark. [Source](https://arxiv.org/html/2611.31688v1): Section 4.3, 'Unicode attacks defeat the best text classifiers', first sentence; Table 4 row 'SMS text classifier'
- **Reach:** Anyone. The paper's remote adversary only supplies content such as SMS text that the system model consumes, and it says this adversary gets a portable evasion path from zero-width insertion alone. [Source](https://arxiv.org/html/2611.31688v1): Section 2.4 threat model, 'A3 - remote adversary'; Section 5.2, first sentence
- **Impact:** Degraded. The altered messages received a different label from the classifier in 13 of 20 cases; the authors state they measured classifier labels and did not demonstrate inbox routing outcomes. [Source](https://arxiv.org/html/2611.31688v1): Section 4.3 first paragraph and 'Phishing passes the filter at baseline' ('These are classifier labels, not observed inbox outcomes'); Section 5.5 'Benchmark size and proxies'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2611.31688v1 — Harvesting Apple's Orchard: A Security Analysis of On-Device CoreML Models Across the Apple Ecosystem (Justice Owusu Agyemang et al., cs.CR preprint, submitted 2026-11-23), abstract page](https://arxiv.org/abs/2611.31688)
- [arXiv:2611.31688v1 — HTML full text (sections, tables and figures cited by number)](https://arxiv.org/html/2611.31688v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
