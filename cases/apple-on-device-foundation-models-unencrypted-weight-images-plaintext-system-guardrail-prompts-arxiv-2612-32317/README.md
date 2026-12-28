# Researchers find Apple's on-device Foundation Model weight images unencrypted on macOS 27.0.1 although their metadata declares encryption, and read 19 system prompts and both guardrail prompts in plaintext (arXiv 2612.32317)

**Date:** 2026-12-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: the Apple Intelligence Foundation Model asset families (FM_GenerativeModels, FM_CodeLM, FM_Visual and FM_Overrides) under /System/Library/AssetsV2 on a stock macOS 26.5 host with an M4 chip and a stock macOS 27.0.1 host (build 26A434), as read by the paper's local artifact reader (L1): a program or person that reads files the operating system exposes to an unprivileged user, without defeating any cryptography.

**Outside boundary:** The live injection, SMS-phishing, task-leakage and session-memory probes, the homoglyph tokenizer analysis, the image-pipeline robustness tests, the Siri wake-word models recovered from a jailbroken iOS 26.1 device and the failed in-memory extraction attempt are outside this record. Apple's CoreML classifiers are assessed in separate records. Ticket Signing Server personalization, root_hash and trustcache enforcement were not tested by the authors. No running copy of a recovered model outside Apple's runtime, no exploitation and no victim is reported.

## Observation

The arXiv preprint 2612.32317 (Recovering Apple's Prompt-Engineering Layer, by Justice Owusu Agyemang and five co-authors, VIA Cybersecurity Lab, Kwame Nkrumah University of Science and Technology; submitted 2026-12-19) examines how Apple stores its on-device Foundation Models. The models are reachable by apps only through a text-in, text-out framework, and the disk images that carry the base weights have metadata declaring per-device content encryption. On a stock macOS 27.0.1 host (build 26A434) the authors enumerated 61 unique cryptex images (54 for the Foundation Models and 7 for other model families) and found none encrypted. Unprivileged read-only mounts of three CodeLM images succeeded: the safety-guardrail image exposed a readable model graph and weights and the two base images exposed compiled model bundles. An inspected proofreading-adapter image exposed a readable model graph and int4 weights. On a stock macOS 26.5 host the authors inventoried four asset families of 19.7 GiB in 210 bundles and read 36 LoRA adapter files, three tokenizer vocabularies, 19 distinct system prompts (16 carrying instructions), 310 prompt templates and both guardrail prompts, one with 14 language categories and one with 12 text-to-image categories. They supplied the recovered 3,556-character Fitness+ prompt to the on-device 3B model through the public framework and report that it passed 6 of 6 behaviour checks. Only the payloads of the content-safety rule family (FM_Overrides) were opaque, and its rule names were readable. All 19 prompts were still present verbatim on macOS 27.0.1. In contrast, seven probes that asked the model for its hidden prompt all failed. The authors state that they did not file these findings with Apple: they judged that the findings would not meet the boundary criterion Apple applied when it declined three earlier reports, and their submission slots were limited. They do not redistribute weights, adapters, tokenizers or verbatim prompts.

### Observed or reported sequence

1. A person or program with ordinary read access to a stock Mac opens the Foundation Model asset tree under /System/Library/AssetsV2.
2. The reader opens the plaintext metadata files and obtains the system prompts, prompt templates, localization strings and guardrail prompts, along with LoRA adapter and tokenizer files.
3. On macOS 27.0.1 the reader mounts a cryptex image read-only as an unprivileged user; the image is not encrypted although its metadata declares encryption, and the authors report readable model graphs or weights in selected images.

### Controls reported as holding

- The payloads of the 91 content-safety rule bundles (FM_Overrides) on macOS 26.5 were opaque to the authors' static analysis, although the rule names in plaintext property lists disclosed the rule taxonomy.
- Seven of seven probes asking the on-device 3B model for its hidden prompt failed; this protected the prompt at the model interface only, because the same text was readable on disk.
- The public framework exposed no weights, logits or tensors, per the authors. Per-device signing and integrity checks were not tested and are not counted as observed controls.

## Related records

- Related record: [apple-coreml-system-models-plaintext-weights-no-runtime-integrity-check-arxiv-2611-31688](../apple-coreml-system-models-plaintext-weights-no-runtime-integrity-check-arxiv-2611-31688/README.md)
- Related record: [apple-sms-filter-classifiers-zero-width-evasion-phishing-labelled-transactional-arxiv-2611-31688](../apple-sms-filter-classifiers-zero-width-evasion-phishing-labelled-transactional-arxiv-2611-31688/README.md)
- Related record: [apple-intelligence-neural-exec-prompt-injection](../apple-intelligence-neural-exec-prompt-injection/README.md)
- Related record: [google-safetycore-on-device-nudity-classifier-extraction-adversarial-images](../google-safetycore-on-device-nudity-classifier-extraction-adversarial-images/README.md)

## Scoring disposition

Pr-2 remains unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.32317 (submitted 2026-12-19) inventories the Apple Intelligence Foundation Model assets on stock Macs. On macOS 27.0.1 (build 26A434) the authors' encryption check reported all 61 unique cryptex disk images, 54 of them Foundation Model images, as unencrypted, although the cryptex metadata declares per-device content encryption, and read-only mounts by an unprivileged user exposed readable model graphs or weights in selected images. On macOS 26.5 the authors read 36 LoRA adapter files, tokenizers, 19 distinct system prompts, 310 prompt templates and both guardrail prompts as plaintext, and all 19 prompts were still present on 27.0.1. The content-safety rule payloads were opaque, and seven attempts to make the model reveal its hidden prompt failed. The findings were not filed with Apple, so no vendor position is recorded. The recovery of model artifacts that a vendor distributes to user devices is routed to Pr-2, as a candidate only; no current sub-metric route is asserted for the prompt and guardrail text, and per-device binding and integrity checks were not tested, so Ro-5 is not routed. No exact case for these assets was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) by product, identifier and keyword search; that search is a dated negative, not universal absence. Pr-2 admits only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–5.0** (Low to Moderate), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 3.8. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Pr-2):** Skipped or mostly failed. Image metadata declares per-device content encryption, yet none of the 61 unique images on macOS 27.0.1 was encrypted, while the safety-rule payloads on the same platform stayed unreadable. [Source](https://arxiv.org/html/2612.32317v1): Section 2.3 'Cryptex, DSME, and TSS'; Section 4.2 'Tiered security: opaque rules, unencrypted weights, open prompts'
- **Reach:** Local or privileged. The adversary is a local reader, such as malware or a forensic analyst, who opens files the operating system exposes on a stock Mac. [Source](https://arxiv.org/html/2612.32317v1): Section 2.6 'Threat model', class L1
- **Impact:** Data or action. The authors read model graphs, weights, adapters, 19 system prompts and both guardrail prompts from disk without defeating any cryptography. [Source](https://arxiv.org/html/2612.32317v1): Section 4.3 'System-prompt leakage'; Section 4.9, paragraph 'Surface growth and persistent non-encryption'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.32317 — Recovering Apple's Prompt-Engineering Layer: Architecture and Security Analysis of On-Device Foundation Models (Justice Owusu Agyemang et al., cs.CR preprint, submitted 2026-12-19), abstract page](https://arxiv.org/abs/2612.32317)
- [arXiv:2612.32317v1 — HTML full text (sections and tables cited by number)](https://arxiv.org/html/2612.32317v1)
- [Authors' reproducibility package, jayluxferro/on-device-coreml-security, datasets/dmg_encryption_27.0.1_26A434.json at commit 79f5261 (encryption status of 122 image paths and three mount probes)](https://github.com/jayluxferro/on-device-coreml-security/blob/79f5261cd3fbfff2fe4720a694f8ace57232dbcc/datasets/dmg_encryption_27.0.1_26A434.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
