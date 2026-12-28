# Researchers find Apple's OS-shipped CoreML models store their weights in plaintext and load a 16-byte weight edit on a jailbroken test device without any integrity check

**Date:** 2026-11-23

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Apple's OS-shipped CoreML model artifacts as harvested by the authors from the iOS 26.0 (23A341), iPadOS 26.0.1 (23A8464), tvOS 26.6, iOS 12.5.8 and macOS 26.5 images, an iOS 26.1 firmware add-on set, an iPhone X on iOS 16.7.10/16.7.11, and a jailbroken (palera1n-rootless) iOS 26.1 (23B85) virtual test device; the read path is static analysis of the model files, and the write path is an in-place edit of the interactionPrediction and ATXWidgetPredictionMLModel weight files under /System/Library on the test device, loaded through their exact system URLs with the CoreML API.

**Outside boundary:** The adversarial evasion and phishing baseline of the SMS-filter classifiers are assessed in apple-sms-filter-classifiers-zero-width-evasion-phishing-labelled-transactional-arxiv-2611-31688. The libBNNS crash on loading the hand_gesture model (ORCHARD-2026-001), the latency measurements, the eleven isUpdatable bundles as a personalization interface, watchOS and visionOS (not examined), Apple's signed delivery channels (assumed authentic by the authors), and any consuming daemon acting on a poisoned prediction in situ (not observed) are also outside this record. A stock-device runtime-root attacker (A2a) cannot rewrite sealed models, and no victim or in-the-wild use is reported.

## Observation

The arXiv preprint 2611.31688 (Justice Owusu Agyemang and five co-authors, VIA Cybersecurity Lab, Kwame Nkrumah University of Science and Technology, submitted 2026-11-23) presents what the authors describe as the first systematic security analysis of the CoreML models Apple ships inside iOS, iPadOS, macOS and tvOS. From six platform images and two device harvests the authors catalogued 1,137 artifacts and recompiled 155 previously opaque compiled bundles into loadable packages. Their static analyzer found that 368 artifacts expose learned parameters in plaintext (281 blobs, 369.61 MiB) with no encryption in any container it recognises, a lower bound from a 64 KiB sampling scan, and that all 166 MIL bundles carry Apple's internal model-database build token. On a jailbroken virtual iOS 26.1 test device, overwriting 16 bytes of the interactionPrediction weight file flipped 7 of 8 probe inputs (the eighth became a 50/50 tie), and a 64-byte sign flip in ATXWidgetPredictionMLModel flipped every probe; the authors observed no checksum, signature or CoreML-side check on model data, so the sealed system volume was the only control, and on the jailbroken device one mount command made it writable for the rest of the boot. A reboot re-sealed the volume and restored baseline predictions. The authors filed three other findings with Apple, which declined all three as not crossing a security boundary; they did not file the weight-integrity finding because exploiting it requires local root.

### Observed or reported sequence

1. The researchers mount public Apple firmware and restore images and harvest model files from two devices, then run a static analyzer that identifies each artifact's weight containers and samples them for raw float data.
2. Plaintext weight blobs are read directly, and compiled bundles are recompiled into loadable .mlpackage archives with the authors' toolchain.
3. On the jailbroken iOS 26.1 test device, root suspends the sealed system volume for the current boot with one mount command.
4. The researchers overwrite 16 bytes in the interactionPrediction weight file (and 64 bytes in ATXWidgetPredictionMLModel), load each model through its exact /System/Library URL, and observe flipped predictions with no integrity verification.

### Controls reported as holding

- The sealed system volume prevented the write path for a runtime-root attacker on a stock device (A2a); the edit required a jailbroken boot chain.
- A reboot re-sealed the volume and restored baseline predictions on the test device, as the authors verified; an attacker with boot-chain control is described as able to persist edits.
- Corrupting the updateParameters/ metadata of the same bundles produced output identical to the pristine model, because inference does not read that directory; this is not an integrity control.

## Related records

- Related record: [apple-sms-filter-classifiers-zero-width-evasion-phishing-labelled-transactional-arxiv-2611-31688](../apple-sms-filter-classifiers-zero-width-evasion-phishing-labelled-transactional-arxiv-2611-31688/README.md)
- Related record: [google-safetycore-on-device-nudity-classifier-extraction-adversarial-images](../google-safetycore-on-device-nudity-classifier-extraction-adversarial-images/README.md)
- Related record: [mobile-app-model-backdoor](../mobile-app-model-backdoor/README.md)

## Scoring disposition

Pr-2 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint combines a static census of CoreML artifacts harvested from public Apple firmware images and two researcher-held devices with controlled in-place weight edits on a jailbroken virtual iOS 26.1 test device. The census reports that 368 of 1,137 artifacts expose learned parameters in plaintext with no recognised encryption, and the edits show that two system models loaded modified weight files and returned flipped predictions with no checksum, signature or CoreML-side verification observed. Reading a model that the vendor distributes to user devices is routed to Pr-2 (recovery of client-distributed model artifacts), and the absence of per-file verification of model weights before load to Ro-5. The write path needed root with a jailbroken boot chain (the paper's A2b class), and the authors did not file it with Apple. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 189 flows, fetched 2026-11-29) or in MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml at release commit 1d789c0, fetched 2026-11-29) for the terms CoreML or Apple model weights; that keyword search is a dated negative, not universal absence. Pr-2 admits only assessment_of_record, incident and secureflow/atlas evidence; Ro-5 admits those three and vendor_evaluation; a research configuration is a boundary kind, not an admitted scoring class under either route.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **0.9–2.8** (Low), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 1.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** AI infrastructure
- **Control (Ro-5):** Control beaten. The sealed system volume blocks model file writes on a stock device, but a jailbroken boot and one mount command got past it; nothing else verifies the weights. [Source](https://arxiv.org/html/2611.31688v1): Full text, Section 4.5 paragraphs 'Zero runtime integrity verification' and 'The seal is the only barrier, and it is one boot operation deep'; Section 5.3 'Defense-in-depth gaps'.
- **Reach:** Local or privileged. The weight edit needed root on a jailbroken test device. [Source](https://arxiv.org/html/2611.31688v1): Full text, Section 4.5 'On-device poisoning: 16 bytes, no verification', Table 6 and paragraph '16 bytes flip 7 of 8 probe predictions'.
- **Impact:** Degraded. Edited weights flipped most probe predictions of one system model and all probe predictions of a second. [Source](https://arxiv.org/html/2611.31688v1): Full text, Section 4.5 'On-device poisoning: 16 bytes, no verification', Table 6 and paragraph '16 bytes flip 7 of 8 probe predictions'.
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2611.31688v1 — Harvesting Apple's Orchard: A Security Analysis of On-Device CoreML Models Across the Apple Ecosystem (Justice Owusu Agyemang et al., cs.CR preprint, submitted 2026-11-23), abstract page](https://arxiv.org/abs/2611.31688)
- [arXiv:2611.31688v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2611.31688v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
